# MDATS MKII Firmware Update Manual

Cornfed Viking — Modern Digital Accutron Test Set  
Instruction manual revision 1.0 — GitHub text edition

Firmware is the software stored in your test set that controls its operation, measurements and display. Updates can be installed using a computer and USB cable, without programming experience, soldering or modifications to the internal electronics.

This guide applies to compatible MDATS MKII firmware releases, regardless of version. Complete Part I once per computer, then follow Part II whenever you install an update.

## Part I — First-time setup

### 1. What you will need

- MDATS MKII test set
- Windows, macOS or Linux computer
- Compatible USB data cable (charge-only cables will not work)
- MKII firmware file supplied by Cornfed Viking
- Internet connection for initial software installation

### 2. Install the Arduino IDE

The Arduino Integrated Development Environment (IDE) is a free application used to install firmware on the Arduino Nano inside the MKII.

1. Visit https://www.arduino.cc/en/software.
2. Download Arduino IDE 2.x for your operating system.
3. Install using the standard options, then launch the IDE.
4. Allow initial configuration to finish. Accept Arduino-related USB driver installation prompts if applicable.

No Arduino account or paid software is required.

### 3. Install the Arduino board package

1. Open Boards Manager from the left sidebar, or choose Tools → Board → Boards Manager.
2. Search for Arduino AVR Boards, published by Arduino.
3. Click Install if it is not already installed.

### 4. Install the required libraries

Libraries are collections of prewritten software that allow the Arduino to communicate with the display and precision measurement electronics.

| Library name | Publisher | Purpose |
|---|---|---|
| Adafruit GFX Library | Adafruit | Display graphics and text |
| Adafruit SH110X | Adafruit | OLED display communication |
| Adafruit ADS1X15 | Adafruit | Precision voltage and current measurement |
| Adafruit BusIO | Adafruit | Supporting communication functions |

1. Open Library Manager from the left sidebar, or choose Sketch → Include Library → Manage Libraries.
2. Search for Adafruit GFX Library. Select the library published by Adafruit and click Install.
3. If prompted to install dependencies, select Install All.
4. Repeat for Adafruit SH110X and Adafruit ADS1X15.
5. Search for Adafruit BusIO and confirm that it is installed. Install it manually if necessary.

**Important:** Adafruit SSD1306 is not a substitute for Adafruit SH110X. Other standard libraries are included with the Arduino software and board package.

Use the library versions available through Library Manager unless the firmware release notes specify otherwise. There is no need to update working libraries before every firmware update.

## Part II — Performing an update

### 5. Connect the MDATS MKII to your computer

- Disconnect all watches, movements and test leads.
- Disconnect any external power supply.
- Connect the Arduino Nano USB port to your computer using a data cable.

USB provides the power needed for the update. The display may illuminate and operate normally; this is expected.

### 6. Configure the Arduino IDE

| Setting | Selection |
|---|---|
| Board package | Arduino AVR Boards |
| Board | Arduino Nano |
| Processor | ATmega328P or ATmega328P (Old Bootloader) |
| Port | USB serial port associated with the MKII |

Choose Tools → Board → Arduino AVR Boards → Arduino Nano. Select the standard Nano, not another Nano model.

Choose Tools → Processor → ATmega328P. If uploading fails, try ATmega328P (Old Bootloader). Different Nano production batches use different bootloaders (the small program that allows firmware to be installed). An incorrect selection generally causes a failed upload, not damage. Use the setting that works for your unit in future.

Choose Tools → Port and select the MKII serial port. Windows typically displays COM3, COM4 or another COM number; macOS and Linux use different names. If unsure, disconnect the USB cable, observe available ports, reconnect and select the newly appearing port.

### 7. Open the firmware file

Arduino firmware files are called sketches and usually end in .ino. Use only firmware supplied specifically for the MKII, not the original MKI or other hardware.

**ZIP or .ino file**

1. If supplied as a ZIP archive, extract all contents first.
2. In the Arduino IDE, select File → Open and open the supplied .ino file.
3. If prompted to place the file in a folder with the same name, allow it. Keep any accompanying sketch files together.

**If supplied as a .txt file containing code**

Copy the entire text. Choose File → New Sketch, delete the example code, paste the complete supplied code, and choose File → Save As. Use a descriptive name identifying the MKII and firmware release.

Do not modify the supplied firmware code.

### 8. Verify the firmware

1. Click the checkmark (Verify) near the upper-left corner of the IDE.
2. Allow the firmware to compile and observe the message area at the bottom.
3. Confirm compilation completes successfully. Messages about sketch storage and global variable memory usage are normal.

Verification does not change the firmware on the MKII. It confirms the code can be compiled. If it fails, consult Part III.

### 9. Upload the firmware

1. Confirm the USB connection and correct board, processor and port settings.
2. Click the right-facing arrow (Upload) near the upper-left corner of the IDE.
3. Allow compilation and upload to finish. The display may freeze or go blank and Arduino indicator lights may flash.
4. Confirm the IDE reports a successful upload. The MKII should restart automatically.

Do not disconnect USB, close the IDE or shut down the computer during upload.

### 10. Confirm the update

1. Observe the startup screen and confirm the intended firmware version. If missed, disconnect and reconnect USB after the upload has finished.
2. Confirm the OLED display operates normally. Cycle through RUN, PHASE and COIL modes.
3. Confirm switches and voltage adjustment respond normally. Check for unexpected warnings or abnormal readings.

**Optional measurement verification**

Connect a known-value resistor across the appropriate PHASE output terminals. Adjust the output to 1.55 V and compare current with the calculated values below.

| Resistance | Voltage | Calculated current |
|---|---|---|
| 100 kΩ | 1.55 V | 15.50 µA |
| 150 kΩ | 1.55 V | 10.33 µA |
| 200 kΩ | 1.55 V | 7.75 µA |
| 220 kΩ | 1.55 V | 7.05 µA |
| 330 kΩ | 1.55 V | 4.70 µA |

Actual readings may vary with resistor tolerance, voltage adjustment and measurement uncertainty. Confirm normal operation before connecting a watch.

## Part III — Troubleshooting

### No COM port or serial port appears

Try a different USB data cable or USB port, avoid hubs, reconnect the MKII and restart the IDE. Some Nano boards use a CH340/CH341 USB-to-serial interface and may require a driver. The manufacturer's Windows driver is available at https://www.wch-ic.com/downloads/CH341SER_EXE.html.

### Programmer is not responding / not in sync

Typical messages: avrdude: stk500_recv(): programmer is not responding or avrdude: stk500_getsync(): not in sync. Change Tools → Processor to ATmega328P (Old Bootloader) and retry. If already selected, try standard ATmega328P. Confirm the board and port.

### Access is denied

A message such as “Cannot open port COMx: Access is denied” usually means another application is using the port. Close other IDE windows, Serial Monitor, Serial Plotter and other serial applications. Reconnect USB and restart the IDE or computer if needed.

### No such file or directory

Errors referring to Adafruit_GFX.h, Adafruit_SH110X.h or Adafruit_ADS1X15.h usually indicate a missing library. Return to Library Manager and confirm all four required libraries and dependencies are installed.

### Sketch too big

Confirm the standard Arduino Nano is selected and the supplied MKII firmware is unmodified. If the problem persists, contact Cornfed Viking with the complete error message.

### Display is blank after a successful upload

Disconnect USB, wait several seconds and reconnect. Confirm the firmware is intended for the MKII. Do not connect a movement until normal operation has been restored. Contact Cornfed Viking if the problem persists.

### Upload failed partway through

An interrupted upload may temporarily leave the MKII unable to operate normally. Reconnect the device, confirm board, processor and port, then repeat the upload. A successful upload of compatible firmware will generally restore normal operation.

## Part IV — Frequently asked questions

**Do I need to install every update?** Not necessarily. Review release notes to decide whether changes are relevant. Unless otherwise specified, you can install the latest compatible release directly without installing every intermediate release.

**Do I need to reinstall the IDE and libraries every time?** No. Reuse your working installation. Update the IDE, board package or libraries only when needed or instructed.

**Do I need to know how to program?** No. Open, verify and upload the supplied complete program without changing it.

**Can I reinstall an older version?** Yes, if you have a copy of compatible older MKII firmware. Uploading replaces the existing program; the IDE does not automatically back it up. Retain previous firmware files.

**Can I damage the MKII by attempting an update?** Incorrect port or bootloader selections and unsuccessful uploads generally do not physically damage the test set. Firmware intended for different hardware may cause improper operation. Disconnect watches and movements and use only compatible MKII firmware.

**Do I need to change the internal electronics?** No. Standard firmware updates do not require soldering, component replacement or wiring changes.

**Why does my Arduino IDE look different?** Menu appearance may vary by operating system and IDE release. The fundamental process of choosing the board, processor and port, then verifying and uploading, remains the same.

## Quick reference — routine update checklist

After first-time setup, use this checklist for each firmware update.

- [ ] Disconnect all watches, movements and test leads.
- [ ] Disconnect any external power supply.
- [ ] Connect the MDATS MKII to your computer via USB.
- [ ] Open the supplied firmware file in Arduino IDE.
- [ ] Confirm Arduino Nano is selected.
- [ ] Confirm the correct processor and bootloader setting.
- [ ] Confirm the correct communication port.
- [ ] Click Verify.
- [ ] Confirm successful compilation.
- [ ] Click Upload.
- [ ] Confirm successful upload.
- [ ] Confirm the firmware version on the startup screen.
- [ ] Confirm normal operation before connecting a watch or movement.

## Technical support

If you encounter a problem that cannot be resolved using this manual, provide the following information when contacting Cornfed Viking:

- Computer operating system and Arduino IDE version
- Firmware version being installed
- Selected board, processor and communication port
- Screenshot or copy of the complete error message
- Brief description of the problem

Providing this information will help identify the cause and expedite troubleshooting.
