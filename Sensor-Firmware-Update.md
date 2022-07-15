You can update the sensor over the air (from the webserver) or by connecting it to your computer through the USB port.

### Over the Air Updates
For OTA updates, you need to make sure that the current firmware version is 2.1.5 or newer, and the webserver version is 1.0.3 or newer.<br>
Additionally, this only works if your hardware is default (only relevant for the DIY hardware, where you might have connected things differently).<br>
You can follow this procedure to either update the firmware or the webserver.

1. Download the latest release from the Downloads tab in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#downloads">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a>. When updating the firmware, make sure you download the one that corresponds with your hardware version (Beta, DIY basic or DIY full). The webserver is identical for all variants
2. Make sure the sensor is on, and navigate to its webserver (<a href="http://materialsensor.local/">http://materialsensor.local/</a> by default)
3. In the 'Update' section in the 'Status' tab, press 'Browse'
4. Select the firmware or webserver file you've downloaded in step 1
5. Press 'Update'
6. The firmware or webserver will now update. Please wait for this to finish, this might take up to 30 seconds. The sensor will automatically reconnect once it's done

If for some reason something goes wrong, and the sensor becomes unresponsive, you can try uploading the firmware and/or webserver files from USB (see below).

### USB Updates
1. Download the latest release from the Downloads tab in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a> (Sensor.zip under 'Assets')
2. Extract the .zip file and open Sensor.ino in the Arduino software
3. In the Arduino software, click 'Tools' -> 'Board: ...' -> 'ESP32 Arduino' -> 'ESP32 Dev Module'
4. Make sure the seensor is not connected and click 'Tools' and see which ports are available under 'Port' (if any)
5. Connect the sensor and click 'Tools' -> 'Port: xxx' and select the port that has just appeared
6. Go into the 'userSettings.h' tab, and make sure that under 'HW_VERSION', `#define HW_BETA` is uncommented (remove '//', '#define' should be dark green)
9. Click 'Upload' (arrow pointing to the right in the top-left of the Arduino software)
10. The firmware will now compile and be uploaded. Please note that the compilation might take a while. If all went well, near the bottom it should say `Done uploading.`
11. Click 'Tools -> 'ESP32 Sketch Data Upload', which will upload the webserver files. If all went well, near the bottom it should say `SPIFFS Image Uploaded`
">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a>. When updating the firmware, make sure you download the one that corresponds with your hardware version (Beta, DIY basic or DIY full). The webserver is identical for all variants
2. Make sure the sensor is on, and navigate to its webserver (<a href="http://materialsensor.local/">http://materialsensor.local/</a> by default)
3. In the 'Update' section in the 'Status' tab, press 'Browse'
4. Select the firmware or webserver file you've downloaded in step 1
5. Press 'Update'
6. The firmware or webserver will now update. Please wait for this to finish, this might take up to 30 seconds. The sensor will automatically reconnect once it's done

If for some reason something goes wrong, and the sensor becomes unresponsive, you can try uploading the firmware and/or webserver files from USB (see below).

### USB Updates
1. Download the latest 'source' release from the Downloads tab in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a> (Sensor.zip under 'Assets')
2. Extract the .zip file and open Sensor.ino in the Arduino software
3. In the Arduino software, click 'Tools' -> 'Board: ...' -> 'ESP32 Arduino' -> 'ESP32 Dev Module'
4. Make sure the seensor is not connected and click 'Tools' and see which ports are available under 'Port' (if any)
5. Connect the sensor and click 'Tools' -> 'Port: xxx' and select the port that has just appeared
6. Go into the 'userSettings.h' tab, and make sure that under 'HW_VERSION', the correct hardware version is uncommented (remove '//', '#define' should be dark green)
9. Click 'Upload' (arrow pointing to the right in the top-left of the Arduino software)
10. The firmware will now compile and be uploaded. Please note that the compilation might take a while. If all went well, near the bottom it should say `Done uploading.`
11. Click 'Tools -> 'ESP32 Sketch Data Upload', which will upload the webserver files. If all went well, near the bottom it should say `SPIFFS Image Uploaded`
">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a>. When updating the firmware, make sure you download the one that corresponds with your hardware version (Beta, DIY basic or DIY full). The webserver is identical for all variants
2. Make sure the sensor is on, and navigate to its webserver (<a href="http://materialsensor.local/">http://materialsensor.local/</a> by default)
3. In the 'Update' section in the 'Status' tab, press 'Browse'
4. Select the firmware or webserver file you've downloaded in step 1
5. Press 'Update'
6. The firmware or webserver will now update. Please wait for this to finish, this might take up to 30 seconds. The sensor will automatically reconnect once it's done

If for some reason something goes wrong, and the sensor becomes unresponsive, you can try uploading the firmware and/or webserver files from USB (see below).

### USB Updates
1. Download the latest release from the Downloads tab in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">configuration menu</a> or from <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">GitHub</a> (Sensor.zip under 'Assets')
2. Extract the .zip file and open Sensor.ino in the Arduino software
3. In the Arduino software, click 'Tools' -> 'Board: ...' -> 'ESP32 Arduino' -> 'ESP32 Dev Module'
4. Make sure the seensor is not connected and click 'Tools' and see which ports are available under 'Port' (if any)
5. Connect the sensor and click 'Tools' -> 'Port: xxx' and select the port that has just appeared
6. Go into the 'userSettings.h' tab, and make sure that under 'HW_VERSION', `#define HW_BETA` is uncommented (remove '//', '#define' should be dark green)
9. Click 'Upload' (arrow pointing to the right in the top-left of the Arduino software)
10. The firmware will now compile and be uploaded. Please note that the compilation might take a while. If all went well, near the bottom it should say `Done uploading.`
11. Click 'Tools -> 'ESP32 Sketch Data Upload', which will upload the webserver files. If all went well, near the bottom it should say `SPIFFS Image Uploaded`
