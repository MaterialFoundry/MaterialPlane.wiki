# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

This guide will cover all the essentials for getting Material Plane up and running.<br>
When first setting up, you should generally move through these steps in order.<br>

* [Connecting the Sensor to a WiFi Network](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#connecting-the-sensor-to-a-wifi-network)
* [Installing the Foundry Module](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#installing-the-foundry-module)
* [Basic Module Configuration](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#basic-module-configuration)
*  [Sensor Configuration](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#sensor-configuration)
*  [Sensor Calibration](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#sensor-calibration)
*  [Using Bases](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#using-bases)
*  [Using the Pen](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#using-the-pen)
* [Base Setup](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#base-setup)
* [Updating Hardware](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start-Guide#updating-hardware)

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

<b>Tip</b>: You can keep the base activated without touching it: Touch the right side of the base very short, wait for the red LED to switch off, touch the side of the base again. Repeat this 5 times and the red LED will start blinking. The base is now in 'always on' mode. You can switch it back by either switching the base off and on, or by doing the same procedure again.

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

<b>Tip</b>: You can keep the base activated without touching it: Touch the right side of the base very short, wait for the red LED to switch off, touch the side of the base again. Repeat this 5 times and the red LED will start blinking. The base is now in 'always on' mode. You can switch it back by either switching the base off and on, or by doing the same procedure again.<br>
If you do this with 4 bases and move them into each corner of your display, you can immediately check if the whole display is in view of the sensor.

# Sensor Calibration
To function properly, the sensor needs to know the position of your display. To do this, a calibration procedure is required where you tell the sensor where the 4 corners of your display are.<br>
<br>
Calibration is performed in the 'Sensor' tab of the 'Material Plane Configuration' screen.<br>
Under the 'Calibration' section you can find 2 checkboxes. These checkboxes allow you to enable or disable the calibration and calibration offset. Switching them off will result in the sensor outputting raw position data, switching them on will result in the sensor outputting calibrated data (assuming you've performed the calibration procedure).<br>
<br>
Below that there's a 'Calibrate' button that will start the calibration procedure.<br>
<b>Note</b>: Calibration must be performed using bases, you cannot calibrate with a pen. It is essential that the orientation of the base stays constant during the calibration procedure (for example, the LED should always stay in the top-right).<br>
There are 3 calibration options:

#### Single-Point Calibration
Using single-point calibration you calibrate each corner one at a time.

1. Make sure Foundry is running full-screen (F11).
2. Select 'Single-Point Calibration'.
3. After pressing the 'Calibrate' button, a popup window will appear with a table for the 4 corners of your display.
4. Activate a base (by pressing one of its sides) and move it to one of the corners of your display, the coordinates should show up for point 0. Make sure the center of the base aligns with the corner of your display. Release the base and wait a few seconds or press the 'Next' button to move to the next point.
5. Repeat this process for all 4 corners, you can do the corners in any order.
6. After the 4th corner the calibration procedure is completed.
7. Exit the 'Material Plane Configuration' screen and try to move a token. If the procedure went correctly the token will stay directly underneath the base. Move it across the entire display to make sure the calibration is correct everywhere.
8. If the token does not stay directly underneath the base you can either retry the calibration or make adjustments in the 'Transform' section in the 'Sensor' tab.

#### Multipoint Calibration
Using multipoint calibration you calibrate all four corners of your display at the same time. To do this you must use 4 bases and have them activated at the same time. The easiest way to do this is to put the bases in 'always-on' mode: Touch the right side of the base very short, wait for the red LED to switch off, touch the side of the base again. Repeat this 5 times and the red LED will start blinking.

1. Make sure Foundry is running full-screen (F11).
2. Select 'Multipoint Calibration'.
3. After pressing the 'Calibrate' button, a popup window will appear with a table for the 4 corners of your display.
4. Move 4 bases into each corner of your display, making sure the center of the bases aligns with the corners of your display. The coordinates of the bases should show up in the table.
5. When you're happy, press 'Calibrate', and the calibration procedure is done.
7. Exit the 'Material Plane Configuration' screen and try to move a token. If the procedure went correctly the token will stay directly underneath the base. Move it across the entire display to make sure the calibration is correct everywhere.
8. If the token does not stay directly underneath the base you can either retry the calibration or make adjustments in the 'Transform' section in the 'Sensor' tab.

#### Offset Calibration
With the previous calibration methods you had to align the center of the base exactly with the corners of your display. Using offset calibration you can choose different points to calibrate to.<br>
For example, if your display has a raised bezel, you could move a base into the corner against the bezel to form an easy to locate and accurate calibration point. You could also embed 4 infrared LEDs close to the corners of your display and use those as your calibration points, which would mean that you can calibrate very fast and accurate.<br>

1. Calibrate using 'Single-Point' or 'Multipoint' calibration, but instead of placing bases in the corners of your display, you use your self-defined calibration points.
2. Select 'Offset' calibration, and follow the exact procedure for 'Single-Point' calibration. This time you do need to place the bases in the corners of your display.

Once you have performed these steps, whenever you need to recalibrate you only need to perform step 1 using your self-defined calibration points.

# Using Bases
#### Switching a Base On or Off
You can switch bases on using the slide switch at the top. Sliding it to the right (towards the LED) switches it on, indicated by 4 flashes of the red LED. Sliding it to the left (away from the LED) switches it off, indicated by 2 flashes of the red LED.

#### Base Activation
A base is activated by touching the right of left side of the base, which will switch on the red LED and it will start emitting data to the sensor. You can adjust the sensitivity using Material Companion, as is explained [here](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane).<br>
If you notice that the base stays activated, try lowering the sensitivity.

#### Mounting Minis
By gluing a magnet to the underside of a mini you can easily attach it to a base. Take care to glue the magnet using the correct polarity. Easiest way is to place the magnet on the base, applying a drop of superglue to the center of the magnet, and placing the mini on top. Take care to not use too much glue or you might glue the magnet to the base.<br>
You can also choose to just place a mini on top of the base without any magnets, but it will be less stable.<br>
<br>
When mounting minis, make sure that the LED is not obscured the the base or any other part (such as weapons, shields, etc) of the mini, because there needs to be line of sight between the LED and sensor.

#### Orientation and Holding of Bases
During the calibration procedure you had to keep the orientation of the base constant, for example by keeping the LED in the top-right. When using the base you have to stick to this orientation, so rotating the base is not possible. You can, of course, rotate the mini on top of the base.<br>
<br>
When moving bases, you should try to keep them as horizontal as possible. Make sure your finger or any other object does not obscure the LED because there needs to be line of sight between the LED and sensor.

#### Token Detection
There are 2 ways Material Plane can detect which token has to be moved when a base is moved:<br>
<br>
The main method is to use the id of the base, which can be linked to a specific token or actor. This means that whenever a specific base is moved, it will only move the linked token or actor (see [Base Setup](https://github.com/MaterialFoundry/MaterialPlane/wiki/Production-Hardware-Quick-Start#base-setup) for more info on how to configure that).<br>
<br>
A secondary, fallback method is to use the location of the base. Whenever a base is moved, Material Plane checks if there are any tokens close enough. If there are, it will pick the nearest (that is allowed to be moved) and move that token. The disadvantage of this method is that if any interruption occurs, the token might be dropped. It can also result in the wrong token being moved if multiple tokens are close to each other.<br>
<br>
Whenever more than one base is moved at a time, the fallback method is always used.

# Using the Pen
The pen can perform many functions, such as opening doors, moving the canvas, placing templates, and more.

#### Pen Activation
The pen is activated whenever one of its buttons are pressed, and it will stay activated for a set amount of time. By default this is 10 seconds, but this can be configured using Material Companion as explained [here](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane).

#### Holding the Pen
To use the pen, the side with the LEDs must be facing up, towards the sensor. For the A, C and D buttons, only the front LED needs to be exposed. When pressing the B button both the front and rear LED need to be exposed.<br>
<br>
In general, it's best to hold the pen like a normal writing pen: the thumb and index finger hold the pen close to the buttons, with the rear of the pen resing on the part of the hand connecting the thumb and index finger.

#### Pen Menu
By pressing the C button the pen menu will open. Here, you can select the function of the pen. You select the function using either the C or D button. You can move the menu around by pressing and holding the center (Material Foundry logo) using the C or D button.<br>
<br>
You can enable an info display by pressing the 'i' button in the pen menu. This info display displays the current function and the function of each button.

#### B Button
The B button is special, because it enables both the front and rear LEDs. This means that the orientation of the pen can be determined.<br>
This is used for rotating things. For example, when using the 'Token' function, you can press B and rotate the pen to rotate a token.

# Base Setup
Each beta base sends out a unique ID when it is active. This ID allows Foundry to know exactly which base was moved, and can therefore be used to link a base to a token or actor. This can be configured in the 'Base Setup' tab in the 'Material Plane Configuration'.<br>
<br>
At the top, you'll find the data of the most recent base and selected token. Activating a different base, or selecting a different token will update this data.<br>
At the bottom, you can linking tokens or actors to a base.<br>
<br>
You can link a base to a specific token on a specific scene, or to a specific actor (which will be active for all scenes).<br>
By pressing the '+' button, you can add a new rule. Each rule has the following settings:

* <b>Base Id</b>: The Id of the base that you want to link<br>
* <b>Token Name</b>: The name of the token that you want to link (only required if 'Link Actor' is not enabled)<br>
* <b>Token Scene</b>: The scene that you want this link to be active in (only required if 'Link Actor' is not enabled)<br>
* <b>Actor Name</b>: The name of the actor that you want to link (only required if 'Link Actor' is enabled)<br>
* <b>Link (Actor)</b>: Enabling this will link the actor, instead of the token. This makes the rule active for all scenes<br>
* <b>ID</b>: Pressing this button will take the most recently detected base Id, and fill this in<br>
* <b>Data</b>: Pressing this button will take the token data of the most recent selected token, and fill this in<br>
* <b>Delete</b>: Delete the rule<br>

Basic linking will follow these steps:
1. Activate the desired base
2. Select the desired token
3. Press the '+' button to add a new rule
4. Press the 'ID' and 'Data' buttons to fill in the base id and token data
5. (Optional) enable 'Link Actor'

You can also manually enter all the data.

# Updating Hardware

### Sensor
The sensor firmware and webserver can be updated using Material Companion or using the webserver.

#### Material Companion
Please follow [this](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane) guide.

#### Webserver
1. Get the latest firmware (Sensor_Production_Firmware.bin) or webserver (Webserver.bin) release from (here)[https://github.com/MaterialFoundry/MaterialPlane_Sensor/releases]
2. Navigate to the webserver (normally accessible from [http://materialsensor.local](http://materialsensor.local))
3. Near the bottom, press 'Update', which will load a new page
4. Select whether you want to update the firmware or webserver
5. Press the 'Browse' button to browse to the firmware or drag the file into the white box
6. Wait for the update to complete

### Base & Pen
The base and pen can be updated using Material Companion. Please follow [this](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane) guide.