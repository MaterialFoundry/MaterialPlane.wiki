# This wiki is a work in progress!

# Material Plane
Material Plane is a <a href="https://foundryvtt.com/">Foundry VTT</a> module that allows physical minis to be tracked by Foundry when using a horizontally mounted TV. This allows you to bring the joy of physical minis into Foundry.<br>
<br>
The system consists of an IR sensor, and IR enabled mini bases. These bases contain IR LEDs that are tracked by the sensor. The sensor then relays this information to foundry over WiFi, where the information is interpreted as token movement.<br>
<br>
You can use any TV, monitor or projector for this.

[![Youtube Video](https://github.com/CDeenen/MaterialPlane/blob/master/Module/img/YoutubeVid.png)](https://youtu.be/y_IouB-SDnk "FoundryVTT IR Mini Control")

# Theory of Operation
TLDR: You press a switch on the mini's base, the corresponding token moves.<br>
<br>
Minis are placed on top of 3D printed bases that contain IR LEDs. These LEDs are powered by a CR2032 battery that's located in the base, and the LED is switched on using a small switch on the side of the base. An IR sensor (DFRobot SEN0158), which is basically a stand-alone WiiMote camera, interfaces with an ESP32 microcontroller using I2C, and gives the coordinates and intensity of up to 4 IR points.<br>
To move a token, the switch on the base is pressed, turning on the LED, which is then tracked by the IR sensor. The sensor gives coordinates relative to the sensor's field of view, and are inaccurate due to perspective (the sensor won't be exactly above the TV), so the microcontroller performs a homography transform to project these points on a flat plane (it requires a calibration procedure to find the edge of the screen, by measuring 4 points). Using this calibration, you can place the sensor anywhere, and at any angle, as long as the sensor can see the whole screen.<br>
The calibrated coordinates can then be mirrored or rotated to correspond with the on-screen coordinate system. So in the end, the microcontroller sends out X and Y coordinates between 0 and 1023, relative to the screen, and an intensity value (0-255) over a websocket to Foundry.<br>
Foundry then searches for tokens that are close enough to these coordinates, selects the right token, and moves the token so it follows the physical mini.