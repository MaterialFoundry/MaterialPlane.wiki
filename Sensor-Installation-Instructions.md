This page contains instructions on how to install the firmware onto the Material Plane sensor.<br>
Depending on what hardware you have, you will need to follow a different guide:<br>
For the beta kit sensor, follow [this](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#beta-kit-sensor) guide.<br>
For the DIY sensor, follow [this](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#diy-sensor) guide.<br>
After following one of those guides, please continue to the [configuration](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#configuration) guide.<br>

# Beta Kit Sensor
<ol>
<li>Download the latest version of <a href="https://www.arduino.cc/">Arduino</a></li>
<li>Download and install the <a href="https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them">USB drivers</a></li>
<li>Add the ESP32 boards to Arduino. To do so, follow <a href="https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md">this</a> guide</li>
<li>Download the latest sensor release from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases">here</a> and extract the .zip file</li>
<li>Open Sensor.ino, go to the 'userSettings.h' tab, and make sure that at 'HW_VERSION', only 'HW_BETA' is defined (uncommented)</li>
<li>Click 'Tools', 'Board', 'ESP32 Arduino', and then select 'Node32s'</li>
<li>Again under 'Tools', click 'Port', and select the correct serial port</li>
<li>You should now be able to upload the code to the ESP32, by pressing the 'Upload' button (top-left, the arrow pointing to the right)</li>
</ol>

# DIY Sensor
<ol>
<li>Download the latest version of <a href="https://www.arduino.cc/">Arduino</a></li>
<li>Download and install the <a href="https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers">USB drivers</a>USB drivers</a></li>
<li>Add the ESP32 boards to Arduino. To do so, follow <a href="https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md">this</a> guide</li>
<li>Download the latest sensor release from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases">here</a> and extract the .zip file</li>
<li>Open Sensor.ino, go to the 'userSettings.h' tab, and make sure that at 'HW_VERSION', only 'HW_DIY_BASIC' or 'HW_DIY_FULL' is defined (uncommented), depending on what variant you've made</li>
<li>If necessary, change the pins for the I2C bus for the IR sensor, the LEDs (FULL sensor only) and USB_ACTIVE (FULL sensor only)</li>
<li>Click 'Tools', 'Board', 'ESP32 Arduino', and then select the ESP32 board that you have</li>
<li>Again under 'Tools', click 'Port', and select the correct serial port</li>
<li>You should now be able to upload the code to the ESP32, by pressing the 'Upload' button (top-left, the arrow pointing to the right)</li>
</ol>

# Configuration
After installing the firmware on the microcontroller, you have to configure it.<br>
If for some reason the sensor won't react properly, try running 'ClearEeprom.ino' that's provided in the sensor folder, and try again.
<ol>
<li>Open the 'Serial Monitor' in the top-right</li>
<li>In the 'Serial Monitor', in the bottom right, set the line-ending to 'Both NL & CR' and set the baud to '250000'</li>
<li>Send the `GET STATUS` command (type it into the textbox in the top, and press enter or press 'Send'</li>
<li>You should now see a list of settings. Make sure that 'Hardware Version' is correct</li>
<li>We now want to connect the sensor to your WiFi. You can get a list of WiFi stations it can see by sending the `SCAN WIFI` command</li>
<li>To connect to your WiFi station, send the following command: `SET WIFI SSID "[SSID NAME]" "[PASSWORD]"`. The sensor should then attempt to connect to the internet. If it's successful, it'll print the IP address of the sensor, write this down, since you'll need it to connect the sensor to Foundry</li>
<li>Send the `GET STATUS` command again and test if 'Connected' is set to 'True'. You can use this command, or `GET WIFI IP` to get your IP address, in case you need it at a later stage</li>
</ol>