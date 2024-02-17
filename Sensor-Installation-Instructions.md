# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

This page contains instructions on how to install the firmware onto the Material Plane sensor.<br>
Depending on what hardware you have, you will need to follow a different guide:<br>
For the beta kit sensor, follow [this](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#beta-kit-sensor) guide.<br>
For the DIY sensor, follow [this](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#diy-sensor) guide.<br>
After following one of those guides, please continue to the [configuration](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#configuration) guide.<br>

# Beta Kit Sensor
<ol>
<li>Download and install version 1.8.19 of the <a href="https://www.arduino.cc/">Arduino</a> software</li>
<li>Download and install the <a href="https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them">USB drivers</a></li>
<li>Download and install the <a href="https://github.com/me-no-dev/arduino-esp32fs-plugin">ESP32 filesystem uploader</a></li>
<li>Add <b>v1.0.6</b> (v2.0.0 is currently not supported) of the ESP32 boards to Arduino. To do so, follow <a href="https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html">this</a> guide</li>
<li>Download the latest sensor release from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases">here</a> and extract the .zip file</li>
<li>Open Sensor.ino, go to the 'userSettings.h' tab, and make sure that at 'HW_VERSION', only 'HW_BETA' is defined (uncommented)</li>
<li>Click 'Tools', 'Board', 'ESP32 Arduino', and then select 'Node32s'</li>
<li>Again under 'Tools', click 'Port', and select the correct serial port</li>
<li>You should now be able to upload the code to the ESP32, by pressing the 'Upload' button (top-left, the arrow pointing to the right), wait for it to compile and finish uploading</li>
<li><b>(Firmware v2.0.2+ only)</b> Upload the webserver files by clicking the 'Tools' menu, and then clicking 'ESP32 Sketch Data Upload'. Make sure the serial monitor is not open.</li>
</ol>

# DIY Sensor
<ol>
<li>Download and install version 1.8.19 of the <a href="https://www.arduino.cc/">Arduino</a> software</li>
<li>Download and install the <a href="https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers">USB drivers</a></li>
<li>Download and install the <a href="https://github.com/me-no-dev/arduino-esp32fs-plugin">ESP32 filesystem uploader</a></li>
<li>Add <b>v1.0.6</b> (v2.0.0 is currently not supported) of the ESP32 boards to Arduino. To do so, follow <a href="https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html">this</a> guide</li>
<li>Download the latest sensor release from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases">here</a> and extract the .zip file</li>
<li>Open Sensor.ino, go to the 'userSettings.h' tab, and make sure that at 'HW_VERSION', only 'HW_DIY_BASIC' or 'HW_DIY_FULL' is defined (uncommented), depending on what variant you've made</li>
<li>If necessary, change the pins for the I2C bus for the IR sensor, the LEDs (FULL sensor only) and USB_ACTIVE (FULL sensor only)</li>
<li>Click 'Tools', 'Board', 'ESP32 Arduino', and then select the ESP32 board that you have</li>
<li>Again under 'Tools', click 'Port', and select the correct serial port</li>
<li>You should now be able to upload the code to the ESP32, by pressing the 'Upload' button (top-left, the arrow pointing to the right), wait for it to compile and finish uploading</li>
<li><b>(Firmware v2.0.2+ only)</b> Upload the webserver files by clicking the 'Tools' menu, and then clicking 'ESP32 Sketch Data Upload'. Make sure the serial monitor is not open.</li>
</ol>

# Configuration
After installing the firmware on the microcontroller, you have to configure it.<br>
If for some reason the sensor won't react properly, try running 'ClearEeprom.ino' that's provided in the sensor folder, and try again.

## Firmware v2.0.2+
<b>This way of configurating is still a bit buggy, so if you run into any issues during this process, you can use the [fallback method](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions/firmware-v201-fallback-method).</b><br>
If WiFi has not been configured yet, the sensor will create an open access point called "[name]", where name is the configured DNS name of the sensor (by default this is "materialsensor"). Connect to that access point using your computer or other device (if using a phone, you might have to disable data for the next steps to function).<br>
You can now use a browser to browse to the webserver at "http://[name].local" ("[http://materialsensor.local](http://materialsensor.local)", by default). If you don't add "http://" in front, your browser might automatically add "https://", which will not work. If you try to navigate to any other site, it should redirect you to this page. If this doesn't work, try a different browser or device, or use the [fallback method](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions/firmware-v201-fallback-method).<br>
One the webpage has fully loaded, go into the "Network" tab, and in the "Access Points" section, press the "Scan" button. This will scan for nearby access points, which should fill the selector below the button (this might take a few seconds). Select your access point, fill in the password (if any) in the "Password" field, and click "Connect".<br>
The sensor should now be connected to your access point, so you can connect your computer or other device back to that access point as well. The sensor webpage is still available on "[name].local" ("materialsensor.local", by default) for further configuration.

## Firmware v2.0.1/ Fallback Method
<ol>
<li>Open the Arduino Software</li>
<Li>Set the correct port under 'Tools'</li>
<li>Open the 'Serial Monitor' in the top-right</li>
<li>In the 'Serial Monitor', in the bottom right, set the line-ending to 'Both NL & CR' and set the baud to '250000'</li>
<li>Send the `GET STATUS` command (type it into the textbox in the top, and press enter or press 'Send'</li>
<li>You should now see a list of settings. Make sure that 'Hardware Version' is correct</li>
<li>We now want to connect the sensor to your WiFi. You can get a list of WiFi stations it can see by sending the `SCAN WIFI` command</li>
<li>To connect to your WiFi station, send the following command: `SET WIFI SSID "[SSID NAME]" "[PASSWORD]"` (do not include the square brackets). The sensor should then attempt to connect to the internet. If it's successful, it'll print the IP address of the sensor, write this down, since you'll need it to connect the sensor to Foundry</li>
<li>Send the `GET STATUS` command again and test if 'Connected' is set to 'True'. You can use this command, or `GET WIFI IP` to get your IP address, in case you need it at a later stage</li>
</ol>