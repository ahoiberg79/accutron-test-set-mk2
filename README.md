# Modern Digital Accutron Test Set — MKII

Cornfed Viking's digital bench test set for vintage tuning-fork watch movements. The MKII provides adjustable PHASE output, current and voltage indication, and coil resistance testing.

## Firmware

**Current recommended public version: v1.9.** [Download sketch](firmware/MKII_v1_9/MKII_v1_9.ino). The [previous unversioned sketch](MKII-arduino-code) remains available for historical reference.

Use only MKII firmware on MKII hardware. Disconnect all watches, movements and test leads before updating. Use Arduino IDE 2.x, Arduino AVR Boards, Arduino Nano, ATmega328P (or Old Bootloader), and Adafruit GFX, SH110X, ADS1X15 and BusIO libraries. Save the `.ino` in a folder matching its filename without the extension. Verify, upload, and confirm normal operation before reconnecting a movement.

## Hardware

- [Schematic](Accutron_Test_Set_1000.pdf)
- [Bill of materials](Accutron_Test_Set_1000.csv)

## Safety

Use at your own risk. Verify voltage and polarity before connecting vintage movements. Remove movement batteries and external power before coil testing. Do not assume a display warning physically disconnects the output.

## Firmware update manual

[Read the step-by-step MKII firmware update guide](documentation/Firmware_Update_Guide.md) (manual revision 1.0).
