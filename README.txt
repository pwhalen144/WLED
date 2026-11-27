Govee H706C WLED experiment: original PulseView captures
Hardware: white H706C Permanent Outdoor Lights Pro; 10 pucks connected to factory controller; LONELY BINARY 24 MS/s FX2 analyzer, signal on D0. Target controller: GLEDOPTO GL-C-015WL-D ESP32.
The previous chat hypothesized ~800 kHz, an 88-bit fixed prefix, 200 x 80-bit RGB/CW/WW slots. Independently check all findings against .sr captures; do not assume chipset identity.
Capture names describe settings: Red=all red 100%, Red_50=all red 50%, Green, Blue, WarmWhite, CoolWhite, puck1_red_others_blue=first red and remaining nine blue.
Safety: Never connect the 36V Govee power rail to a controller with 5-24V power input. Verify signal voltage peaks, ground compatibility, GPIO pinout and driver-module compatibility before energizing.
