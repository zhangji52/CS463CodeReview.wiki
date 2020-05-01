# Welcome to the Arduino IDE SET-UP GUIDE
Download and install the latest version of the Arduino IDE
### NOTE: If installing on Linux see the official Linux install guide
* Start the IDE and navigate to File->Preferences (Windows/Linux), Arduino->Preferences (MacOS/OSX)
* Find "Additional Boards Manager URLs" dialog box and copy/paste the following url:
* https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
* Click OK and restart the IDE

### Follow Adafruit's instructions on how to:
* Install M4 board support for
  * Arduino SAMD Boards (32-bits ARM Cortex-M4+)
  * Adafruit SAMD Boards
* Install boards short instructions:
  * Open the Board Manager by navigating to Tools->Board->'Boards Manager'
  * Install Arduino SAMD Boards Support (version 1.6.11 or later), by typing Arduino SAMD in the top search bar. Click install on the entry named "Arduino SAMD Boards (32-bits ARM Cortex-M4)
  * Install Adafruit SAMD Package to add board file definitions. Type Adafruit SAMD or feather in the top search bar. Click install on the entry named "Adafruit SAMD Boards". The description of the package should mention support for feather M4 Itsy Bitsy
  * Close the board's manager and restart the IDE
  * Navigate to Tools->Board, the Adafruit Feather M4 boards should be listed, select Adafruit Feather M4 Itsy Bitsy
  * Install drivers if on Windows 7


## Select Board
### Set your Board Profile to the Adafruit ItsyBitsy M4 (SAMD51)
Select: Tools > Board > Adafruit ItsyBitsy M4 (SAMD51)
### Turn on Verbose output for Upload
* PC: File > Preferences
* Mac: Arduino > Preferences
* Show Verbose output during: [check the upload box only]
* Plug in your Feather M4 Board
### Connect a USB Micro Cable between your Feather M4 and computer USB port, then select your device via:
* PC: Select: Tools > Port > COMx
* Mac: Select: Tools > Port > Feather M4 Itsy Bitsy


## Run the Blink Sketch to confirm configuration
* Select: File > Examples > 01.Basics > Blink
* Click the check-mark icon on the top-left of the IDE window to “Verify” the code compiles correctly. This may take a little while. 
* You should get a message saying: Sketch uses 10704 bytes (x%) of program storage space. Maximum is xxxxx bytes.

## Compilation Issues
### If you get an alert that looks like
<Cannot run program "{runtime.tools.arm-none-eabi-gcc.path}\bin\arm-non-eabi-g++">
* Make sure you have installed the Arduino SAMD boards package, you need both Arduino & Adafruit SAMD board packages
### If you get an alert that looks like
<error: 'dtostrf' was not declared in this scope>
* Make sure you have included "#include <avr/dtostrf.h>" in your "libraries/MPU6050/MPU6050.cpp" file
### If you get an alert that looks like
<'BGi' was not declared in this scope>
* Make sure you include "#include "Headers.h"" in your M4_OptronSensorsFastLED6.24.19 file

## Manually bootloading
If you ever get in a 'weird' spot with the bootloader, or you have uploaded code that crashes and doesn't auto-reboot into the bootloader, click the **RST** button **twice** (like a double-click)to get back into the bootloader.
### The red LED will pulse, so you know that its in bootloader mode.
Once it is in bootloader mode, you can select the newly created COM/Serial port and re-try uploading.

You may need to go back and reselect the 'normal' USB serial port next time you want to use the normal upload.

## Linux Setup
* [Linux Setup Link](https://learn.adafruit.com/adafruit-arduino-ide-setup/linux-setup#udev-rules)
* [Resource](https://learn.adafruit.com/adafruit-feather-m4-express-atsamd51/setup)