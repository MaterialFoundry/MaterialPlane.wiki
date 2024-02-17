# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/CalibrationMenu.png" align="right" HSPACE="5" width="350">
Before the module can be used, it has to be calibrated. The calibration values are stored, so a recalibration is only necessary when either the sensor, or the TV has been moved.<br>
<br>
You can access the calibration menu from the game settings on the right of the GM's screen, or the TV client's screen (as set up in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Module-Settings">module settings</a>. There should be a new button.<br>

<br>
The calibration menu has 3 sections: Coordinates, Settings, and Calibration.

## Coordinates
This section gives an overview of what the sensor can see (in the calibrated state).<br>
At the top, you can see a box in which all sensed IR bases are displayed as a dot, and below that you can see a table with shows the coordinates and brightness of 4 IR dots that are currently tracked.<br>
Both are updated in real-time, and can therefore be used to position the sensor relative to the TV.<br>
The maximum value in both the X and Y directions is 4096. The brightness can be max 255.<br>

## Settings
Here you can change the settings of the sensor: <br>

### Exposure
The exposure sets the sensitivity of the sensor. There are two settings that influence this:
<ul>
<li><b>Frame Period</b> - The time between each measurement. Lower values increase responsiveness, but reduces the maximum exposure time. Additionally, a low frame period could result in performance issues on slower machines if too many bases are moved at the same time.</li>
<li><b>Gain</b> - Gain amplifies the sensitivity. Higher values increase the brightness, but also the noise.</li>
</ul>

### Noise Filter
The noise filter will filter out lower brightness IR spots. Any IR spot with brightness below 'Minimum Brightness' will be ignored.

### Transform
<ul>
<li><b>Mirror X</b> - Mirrors the X direction</li>
<li><b>Mirror Y</b> - Mirrors the Y direction</li>
<li><b>Rotation</b> - Rotate the coordinates (interchanges X and Y)</li>
</ul>

The above settings are saved on the IR sensor, and will only be need to set once.<br>
<br>
Use the data in the 'Coordinates' section above to determine how you should set these settings. When you move the IR base right, the dot in the square should also move right (otherwise click 'Mirror X'), when you move the IR base up, the dot should also move up (otherwise click 'Mirror Y'), and when you move up, but the dot moves left or right, click 'rotate' (you might have to redo the mirror settings). Enabling or disabling the calibration or offset might mirror the response, so change accordingly.<br>

## Calibration
You use this section to actually calibrate the sensor.<br>
There are two tickboxes:<br>
<ul>
<li><b>Calibration Enabled</b> - Shows if calibration is enabled, and enables or disables it by clicking the box</li>
<li><b>Offset Enabled</b> - Shows if offset calibration is enabled, and enables or disables it by clicking the box</li>
</ul>

On the bottom you can find the calibration method. You can select between 'Single Point', 'Multipoint' and 'Offset' calibration:

### Single Point Calibration
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/CalibrationProcess.png" align="right" HSPACE="5" width="500">
Using 'Single Point Calibration', you calibrate all four corners of the TV, on point at a time. Before starting the calibration, make sure the Foundry screen is positioned the way you want to use it, so make it full screen, for example. When starting the calibration, the screen is darkened, and at all corners of the screen red dots appear with arrows pointing at them. In the center, a dialog is shown.<br>
By moving a base around (with the IR led on), one of the points in the dialog will be updated with the measured location. Place the base in one of the corners (the center of the base should align with the corner), press the button shortly, after seeing the values in the dialog change, release the button and either wait 5 seconds (the dialog will show a countdown), or press 'next'. Repeat this for all corners (you can do this in any order).

### Multipoint Calibration (not working atm)
With multipoint calibration, you don't have to calibrate all four points every time you move either the sensor or the TV. In order to use this method, you'll need 4 permanently mounted IR LED's near each corner of the TV (doesn't have to be exactly on each corner, but fairly close). You will need to do an offset calibration the very first time you use this (make sure you've switched the 4 LEDs off), and once you're done that, the sensor will know the position of the screen, compared to the 4 LEDs, so it only needs the 4 LEDs to do a full calibration. You simply switch the LEDs on, press 'calibrate', and you're done.

### Offset Calibration (not working atm)
When using multipoint calibration, the sensor needs to know de distance between the 4 calibration points and the corners of your screen. For this, you need to perform an offset calibration. The procedure is exactly the same as single-point calibration. This offset calibration only needs to be performed if the location of the 4 permanent LEDs changes. 
</ul>

<b>Note: </b>When calibrating, you need to have the IR bases oriented in the same way for all calibration points, and for the use afterwards. Using the bases downloaded from this page, you'll probably want the switch on the right, so the LED will be in the top right. You have to keep this orientation always, so do not rotate the base, or the sensor's measurement will be off!<br>
Furthermore, you want the center of the IR base to correspond exactly with the corner of the screen.