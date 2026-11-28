# H706C replay diagnostics

The **Govee H706C RGBWW** type uses the classic ESP32 RMT driver, with the same header symbols as the working 0x80 replay. It encodes live WLED pixel values and sends a zeroed color payload when off. On the GL-C-015WL-D 10-puck test section, configure one output on GPIO16 with start 0, length 10, and skip 0. The type keeps the same ID as the earlier Experimental build. Configurations saved with either of the retired diagnostic types load as Govee H706C RGBWW.

The earlier replay choices sent the same 16,088-bit fixed red frame. The 88-bit header is followed by 200 ten-byte slots and no footer. The first ten slots carry red `E7DA` and four zero words. The other 190 slots are zero. Those diagnostics used the captured red level regardless of brightness or current-limiter settings. Turning WLED off stopped replay and could leave a puck holding its last color.

## Waveform evidence

| Source | Opening byte | High pulse widths for the first eight bits, 24 MHz samples |
| --- | --- | --- |
| Factory red capture | `D0` | 18, 17, 7, 17, 7, 7, 7, 7 |
| Experimental WLED at 50% | `A8` | 17, 8, 18, 7, 18, 8, 6, 7 |
| Experimental WLED at 100% | `A8` | 17, 7, 16, 7, 17, 6, 7 |
| New capture with 0x80 diagnostic selected | `D0` | 18, 17, 7, 18, 7, 7, 7, 7 |
| New capture with Factory D0 selected | `A8` | 18, 7, 17, 8, 17, 7, 8, 7 |
| Working newer H706C reported on Discourse | `80` | Raw waveform unavailable |

All seven local factory files and both original WLED files agree on the next ten header bytes. The new capture from the 0x80 diagnostic matches the factory red bytes across the whole frame, and the user confirmed all ten pucks lit. The new Factory D0 capture differs from factory red only in the first byte. The origin of the discrepancy between the software opening and the captured signal remains unresolved. The captured bit cell is normally 30 samples (1.25 µs), with long and short highs well separated. A global bit shift would change the rest of the header. The earlier experimental firmware stored `D0` and expanded bytes MSB-first. The point at which the recorded output became `A8` remains unresolved. Replay feeds captured symbol indices directly to the RMT bank writer, bypassing that byte expansion.

The earlier experimental timing used 300 ns and 725 ns highs with a 1.25 µs period and a 3.4 ms hardware reset setting. Both original WLED captures showed roughly 3.6 ms between frames. The working 0x80 replay capture showed roughly 5.8 ms idle. The forum contributor reported 300 ns and 900 ns factory highs, a 1.25 µs period, and about 20 ms between frames. Both diagnostic replays retained local capture timing. The `80` choice changed only the falling edges needed to clear bits 1 and 3 of the first byte, counting from zero at the MSB. The forum profile was reported here. [Discourse #122](https://wled.discourse.group/t/wled-and-govee-prism-sm16825/15428/122) · [Discourse #126](https://wled.discourse.group/t/wled-and-govee-prism-sm16825/15428/126)

The red capture ends during a 5.524 ms low interval, so the default reset rounds that visible interval up to 5,525 µs. The longest uninterrupted idle visible in the supplied factory files is about 18.8 ms. No factory file includes two adjacent complete frames. With **Advanced Settings → Customize bus → Reset (µs)**, Govee H706C RGBWW can be set as high as 20,000 µs. The RMT preamble uses eight or sixteen idle-low words so each duration fits its 15-bit hardware field and the first payload symbol stays aligned. The effective inter-frame gap can be longer because WLED schedules refreshes.

## Checks and hardware test

Run the capture comparison and the host-side bank writer tests before the firmware build.

```sh
python3 tools/h706c_replay.py /path/to/Govee_H706C_Red.sr
g++ -std=c++17 -Wall -Wextra -Werror tools/test_h706c_replay.cpp -o /tmp/test-h706c-replay
/tmp/test-h706c-replay
```

The Python check verifies all bits and cumulative edge positions against the original capture, allowing the two intended falling-edge changes only in the `80` variant. The C++ check exercises the firmware's reset and refill helpers with both openings, eight bank sizes, and reset lengths on both sides of the eight-word limit. It verifies the bit sequence, the idle duration, and the end marker.

The capture comparison and replay fixtures remain useful as automated transport tests. Software checks alone do not establish the live-mode waveform on the pin or puck compatibility. The live-mode helper is also tested with factory red, arbitrary channel values through slot 200, zero padding, and the all-black Off payload.

For live control, select **Govee H706C RGBWW**, leave the reset setting at its 5,525 µs default, and choose a Solid effect. Try red, green, blue, a brightness change, and Off in sequence. If any behavior fails, capture the last complete frame before and the first complete frame after the change. The live mode uses approximately 16 KB of ESP32 internal RAM per output for the symbol buffer, plus the normal color buffer.
