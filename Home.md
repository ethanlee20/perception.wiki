Welcome to the perception wiki!

Test for Arduino Nano Esp32-S3 connection
- Ensure that the USB is used
  - On mac $ system_profiler SPUSBDataType
- Search for serial port
  - on linux-like devices, search for devices using $ ls /dev/tty.*
   - ignore bluetooth and wlan-debug
- Test sketch with the default bootloader
  - The default arduino bootloader work well with the `Arduino IDE` application. A simple test is the WiFi test.

CircuitPy Installation
- Flash the CircuitPython (version 9.2.4) Bootloader [ https://circuitpython.org/board/arduino_nano_esp32s3/ ]
  - web install by clicking "Open Installer"
  - You could also use esptool (downloaded locally via pip), which is useful for any ESP microcontroller
  - Note: this overrides the default Arduino Bootloader that is C++
  - Note: donʻt have any other application open that takes control of the serial port
  - Note: use a fast data cable
  - Result: CIRCUITPY drive is visible on disk

CircuitPy on Visual Studio Code
- Use the CircuitPython v2 Extension

CircuitPython Drive Notes:
- Expects /lib to be directly under the root directory
- /lib holds the sensor libraries. Your can either
  - find the exactly adafruit sensor library on github, download and unzip the latest release, copy over the .mpy library file right under CIRCUITPY driveʻs /lib dir
    - Note: the library also notes which other libraries are dependencies, so you have to download and install them under /lib as well
  - Download the adafruit-circuitpython-bundle-9.x-mpy-20250228, which holds all libraries and dependencies. Select the libraries you want to transfer over to the CIRCUITPY drive