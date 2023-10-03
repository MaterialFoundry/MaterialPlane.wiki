

# Connecting the Sensor to a WiFi Network
For the sensor to function, it must be connected to a WiFi network. There are 2 ways to do this:

#### Using Material Companion
1. Download and install [Material Companion](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Installation)
2. Run Material Companion and open the 'Material Plane' tab and the 'Sensor' sub-tab
3. Connect the sensor to your computer, press the 'scan' button next to 'Sensor USB Port' and select the sensor com port (should be named something like 'COM## (Sensor)`
4. In the 'Configuration' section, press the 'Read' button and wait a few seconds. If a connection to the sensor was sucessfully made, the configuration fields should now be populated. If not, double check your connection and make sure you've selected the correct COM port.
5. Click the 'Connect' button, which will open a popup window
6. In the popup window, scan for access points by pressing 'Scan', and wait a few seconds. The fields below should be populated with the access points near you
7. Select the access point you want the sensor to connect to, fill in the password and press 'Connect'
8. The sensor will restart, so wait a few seconds. After that you can close the popup window and press 'Read' again to check if the sensor has succesfully connected to the network.

#### Using a Terminal Application
1. Download and/or open a terminal application/serial monitor, for example the one build into the [Arduino](arduino.cc) app or [YAT](https://sourceforge.net/projects/y-a-terminal/)
2. Make sure you've selected the correct COM port, the baud rate is set to 115200, and the termination characters are set to NL & CR
3. By default the sensor will send data over the serial port which should be displayed once the connection has been made, if not, send `STATUS` to make sure the connection is succesfull.
4. Scan for access points by sending `SCAN WIFI`
5. Connect to an access point by sending `CONNECT WIFI "[ssid]" "[password]"`
6. The sensor will restart, after waiting a few seconds you can reopen the serial monitor (required for Arduino, might not be required for other applications)
7. Send `STATUS` and look for the 'WiFi' section, 'Connection Status' should be set to 'Connected'. If not, retry the `CONNECT WIFI` command, making sure to fill in the correct ssid and password.

# Installing the Foundry Module
The Foundry module can be installed from the Add-on Modules screen in the Foundry app:
1. Click 'Install Module'
2. Search for `Material Plane`
3. Press the 'Install' button

You then have to enable it in your game world:
1. Start or create a world
2. In the right sidebar click the 'Game Settings' button (cogs icon) and then the 'Manage Modules' button
3. Search for 'Material Plane and tick the box to the left of it
4. Press 'Save Module Settings', after which Foundry will refresh

# Basic Module Configuration
1. In the right sidebar click the 'Game Settings' button (cogs icon) and then the 'Material Plane Configuration' button, which will open a popup window
2. Make sure you're in the 'General' tab
3. Set the 'Active User', this is the user that you will login with on your display client
4. Make sure 'Device' is set to 'Material Plane Sensor'
5. Open the 'Connection' tab
6. Make sure the 'Sensor Module IP Address' is set correctly. The default value (`materialsensor.local:3000`) should work fine in most situations, otherwise you could try the actual IP address which you can find in Material Companion (by connecting the sensor through the USB port and reading the data) or from the 'Network' tab in the webserver (normally accessible from [http://materialsensor.local](http://materialsensor.local)).

If your Foundry server is secure or if it can't connect to the sensor for another reason you could try connecting through Material Companion:
1. In the 'Connection' tab in the 'Material Plane Configuration' tick 'Use Material Companion'
2. Make sure the 'Material Companion IP Address' is correct. You can find it in the 'Overview' tab of Material Companion
3. The Foundry client should automatically connect to Material Companion, which should be displayed in the 'Overview' tab in Material Companion and through a notification in Foundry.
4. If you have trouble connecting to Material Companion, try setting the 'Material Companion IP Address' to the 'Alternative Material Companion Address' shown in the 'Overview' tab in Material Companion.

# Sensor Configuration
You can perform the sensor configuration through the webserver (normally accessible from [http://materialsensor.local](http://materialsensor.local)) or from the 'Sensor' tab in the 'Material Plane Configuration' in Foundry.<br>
<br>
It is best if the sensor is mounted in (approximately) its final position above your display before continuing.

### Sensor Settings

#### Brightness settings
There are 2 brightness settings ('Brightness' and 'Minimum Brightness') and an 'Auto Exposure' button.<br>
You should try the auto exposure first:
1. Grab a base or pen and activate it (by touching the side of a base or a pressing a button on the pen), make sure it stays activated during the auto exposure process. Make sure only one base or pen is visible to the sensor. 
2. Hold the base or pen near the center of the display
3. Press the 'Auto Exposure' button
4. The sensor will increase the brightness until it detects the base or pen and the brightness is close to 255

<b>Tip</b>: You can keep the base activated without touching it: Touch the side of the base very short, wait for the red LED to switch off, touch the side of the base again. Repeat this 5 times and the red LED will start blinking. The base is now in 'always on' mode. You can switch it back by either switching the base off and on, or by doing the same procedure again.

If the auto exposure did not work:
1. Set 'Minimum Brightness' to around 100
2. Slide 'Brightness' all the way down and slowly increase it until the base or pen is detected
3. Keep increasing it until the maximum brightness is between 220 and 255
4. If the base or pen is not detected, try increasing the minimum brightness
5. If the sensor detects more points, increase the minimum brightness
6. In tricky environments (for example with a lot of stray infrared light) you might have to find a balance between the 'Brightness' and 'Minimum Brightness' slider
7. Move the base or pen across your display and make sure that the maximum brightness stays well above 'Minimum Brightness'

#### Update Rate
The update rate controls how often the sensor sends out position data. Higher update rates will improve responsiveness, but might cause problems for slower systems, because line of sight and lighting calculations will have to be made more often. This can especially become evident when multiple bases are moved at the same time.<br>
Set it as high as you system will allow.

#### Averaging
Averaging will smooth the position data of the bases. The average count equals how many readings are taken and averaged, where a higher value results in a very smooth but less responsive movement, while lower values result in more jittery but more responsive movement.<br>
Try different values to find one that fits best for you.

### Transform
The 'Transform' section of the 'Sensor' tab allows you to modify the position data.<br>

#### Mirroring & Rotation
When you move a base horizontally, but the point in the configuration screen moves the other direction, enable 'Mirror X'.<br>
When you move a base vertically, but the point moves the other direction, enable 'Mirror Y'.<br>
When you move a base horizontally, but the point moves vertically, enable 'Rotation'.<br>

#### Offset & Scaling
Offset and scaling can be used to fine tune the position data after calibration.<br>
Using the 'Offset X' and 'Offset Y' sliders you can add a horizontal of vertical offset to the position data.<br>
Using the 'Scale X' and 'Scale Y' sliders you can scale the position data, which in essence stretches the data out. 

## Sensor Orientation
You want to orient the sensor in such a way that your whole display is visible. You can do this by moving a base or pen to each corner and making sure the sensor can see detect it.<br>
Make sure 'Calibration Enabled' is switched off in the 'Calibration' section.<br>
<br>
For the best results, you want the sensor to see slightly more than the display. If, for example, the display covers only 50% of the sensing area, the effective resolution of the sensor drops by half. This means that the position data is less accurate and can reduce the smoothness of the positioning.

<b>Tip</b>: You can keep the base activated without touching it: Touch the side of the base very short, wait for the red LED to switch off, touch the side of the base again. Repeat this 5 times and the red LED will start blinking. The base is now in 'always on' mode. You can switch it back by either switching the base off and on, or by doing the same procedure again.<br>
If you do this with 4 bases and move them into each corner of your display, you can immediately check if the whole display is in view of the sensor.

# Sensor Calibration

#### Single-Point Calibration

#### Multipoint Calibration

#### Offset Calibration

# Base Setup