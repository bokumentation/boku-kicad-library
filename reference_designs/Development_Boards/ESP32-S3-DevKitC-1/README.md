# INFORMATION

V1120
YD-ESP32-23
2022-V1.3 

### Note:
The ‘ESP32 S3 DevKitC1 Clone’ board has a jumper called 'RGB', another called 'IN-OUT', and another called 'USB-OTG', all open. But it may be necessary to solder the jumper for the devices to work.

The 'IN-OUT' jumper, when closed, bypasses one diode, making USB VBus power coming to 5Vin. If 5Vin is also connected to external source, it can get back-fed by USB, which is usually undesirable. But USB bus is protected by another diode, it cannot get back-fed by external source. When In-Out is open, 5Vin and USB VBus are separated by diode, USB power does not come to 5Vin.
The 'USB-OTG' jumper, when closed, connects together USB VBus lines from both USB-C connectors.
Ref.: Third-party ESP32-S3 development boards 'IN-OUT' and 'USB-OTG' pads - what do they do?
The RGB LED did not work with common digitalWrite() commands. RGB LED only worked with neopixelWrite() commands.

Arduino IDE: There is a BlinkRGB under the ESP32->GPIO examples that uses the onboard RGB LED.
Ref.: https://forum.arduino.cc/t/esp32-s3-devkit-problems/1136923/4
Need add: '#define RGB_BUILTIN 48'
Avoid looking directly at the LED, place a sheet of paper or a piece of white plastic material over the LED to serve as a diffuser.

### Warning
User j2s reported that on his board the 5V pin works as another 3V3 pin, check your board before using.

Reference:
- https://github.com/rtek1000/YD-ESP32-23
