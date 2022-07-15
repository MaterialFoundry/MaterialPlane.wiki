The configuration for Material Plane is done through the configuration menu. This menu can be accessed in the 'Game Settings' sidebar tab.<br>
The first thing you should do, is set 'Device' to 'Touch Screen' in the 'General' tab. This will configure the configuration menu to only display settings relevant to touch screens.<br>
<br>
There are various tabs, depending on the device (DIY sensor, Beta sensor or touch screen), some tabs might not be shown:
* <b>[General](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#general-settings):</b> General settings for the module<br>
* <b>[Connection](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#connection):</b> (Beta & DIY sensor only) Settings for connecting to the sensor<br>
* <b>[Sensor](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#sensor):</b> (Beta & DIY sensor only) Sensor settings<br>
* <b>[Base Setup](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#base-setup):</b> (Beta sensor only) Base configuration, for linking bases to tokens or actors<br>
* <b>[Remote Control](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#remote-control):</b> (Beta sensor only) Remote control configuration, for allowing macro's to be triggered using a normal remote control<br>
* <b>[Downloads](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#downloads):</b> (Beta & DIY sensor only) To download sensor and base firmware updates, or to download Material Server<br>
* <b>[Touch](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#touch):</b> (Touch screen only) Touch screen configuration<br>

## General Settings
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/General.png?raw=true" align="right" width="500">

The general settings cover settings that are relevant for all Material Plane users. It configures how the module behaves.<br>
In these settings, terms like 'dropping the mini' are used. What's meant with this, is that when movement is no longer detected or a base is released, the token stops being controlled/active.

* <b>Target User:</b> Here you configure which user has the TV connected to it. This user will be used by all the players and will handle all the interactions with the touch screen. Changing this setting will refresh the browser after closing the configuration menu
* <b>Device:</b> Configure what device is used to track minis. Select either 'Material Plane Sensor' if you're using the DIY or Beta sensor, or 'Touch Screen' if you're using an IR Touch Frame or other Touch screen device. Changing this setting will refresh the browser after closing the configuration menu
* <b>Movement Method:</b> With this setting you can configure how movement and vision is updated. There are 3 settings:
  * <b>Default:</b> This is similar to the default Foundry behavior. Moving a mini will move the corresponding token, but vision is only updated after the token is dropped. This option is the least performance intensive
  * <b>Step-By-Step:</b> When a mini is moved to the next grid space, the corresponding token's position and is immediately updated to that position. This means that the token will move in steps, where each new grid space forms a step
  * <b>Live:</b> When is mini is moved, the corresponding token's vision is updated live. This is the most resource intensive option, but is much more fluid and realistic than the others
* <b>Deselect Token After Drop:</b> When a mini is moved, its corresponding token is automatically selected. With this option disabled, the token will stay selected until deselected through other means. This means that multiple tokens can be selected, so their vision is shared. With this option enabled, the token will be deselected once the mini is dropped. This means that when moving a mini, only the vision of that token is displayed
* <b>Draw Movement Marker:</b> Enabling this will draw a green or red square on the grid space where the token would land if it is dropped. A green square means that the token is allowed to be moved there, while a red square means it isn't allowed to, probably due to a wall collision
* <b>Non-Owned Movement:</b> With this setting disabled, only tokens that are owned by the target user can be controlled. With this setting enabled, all tokens can be controlled. This can be useful if NPC minis are used, and are being tracked with Material Plane. Non-owned tokens are allowed to pass through walls, but their vision is not shared with 'Target User'
* <b>Token Collision Prevention:</b> (Experimental) When enabled, Material Plane will try to prevent token collisions. If one token ends up in an occupied grid space, an invisible straight line between the starting and ending position of the movement is drawn. Instead of moving onto the occupied space, the token will be placed on the nearest allowable space along the line
* <b>Hide Display Elements:</b> Hides all the display (UI) elements for the target player (if the target player is not a GM). This will give a cleaner look, and the elements are mostly unused anyway when using Material Plane. The elements can be toggled on or of using the 'Ctrl' button on the keyboard. Changing this setting will refresh the browser after closing the configuration menu
* <b>Pen Menu Size:</b> (Beta sensor only) Sets the size of the [pen menu](https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#pen-menu). Unit is relative to the grid size
* <b>Block Interactions:</b> Blocks all canvas interactions if the configuration menu is open. This means that tokens cannot be moved if this setting is enabled. This can be useful during configuration, so you don't accidentally move tokens. This setting resets to enabled after a refresh

<BR CLEAR="right" />

## Connection
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Connection.png?raw=true" align="right" width="500">
<b>DIY and Beta sensor only.</b><br>
The connection tab covers settings for configuring Material Plane to connect to the sensor.<br>
If any of these settings are changed, the browser will refresh after closing the configuration.<br>
<br>

* <b>Connect to the Sensor</b>: Can be used to prevent the current client from trying to connect to the sensor
* <b>Sensor Module IP Address</b>: The IP address and port of the sensor. By default this is 'materialsensor.local:30000'. If you've changed either the sensor name or the websocket port (in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver">webserver</a>), you will need to change this accordingly ('[name].local:[websocket port]')
* <b>Use Material Server</b>: You can use <a href="https://github.com/CDeenen/MaterialServer">Material Server</a> as a proxy in case your Foundry server is secured, or if you want to connect the sensor through USB
* <b>Material Server IP Address</b>: The IP Address and port of Material Server. By default this is 'localhost:3001', but can be configured in Material Server

More info on using Material Server with Material Plane can be found <a href="https://github.com/CDeenen/MaterialServer/wiki/Material-Plane">here</a>.

<BR CLEAR="right" />

## Sensor
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Sensor.png?raw=true" align="right" width="500">

The sensor tab is used to configure the sensor. These settings can also be configured through the [sensor webserver](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver).<br>
This tab is divided into 2 sections: The configuration section on the left, and the data display section on the right.

### Data Display
The data display section displays data of any detected bases (or other IR sources).<br>
<br>
The rectangle at the top is a real-time representation of what the sensor sees (after calibration), where each detected IR point is displayed as a colored dot with a number next to it. The first detected IR point is always 0, and from there it counts up.<br>
<br>
Below the rectangle is a table containing data for the first 4 IR points.<br>
Some background information on how the sensor works is required to understand some of these fields:

_The sensor works like a camera, so when an IR light source is in its vision, one or more camera pixels detect it. If all of the pixels that detect the light are close enough to each other, it will consider this collection of pixels to be a single IR point. If there is a big enough space between multiple collections of pixels, it will consider each collection to be a unique IR point._

* <b>X:</b> X-coordinate of the point (after calibration)
* <b>Y:</b> Y-coordinate of the point (after calibration)
* <b>Average Brightness:</b> (Beta sensor only) The average brightness of all pixels of the IR point
* <b>Maximum Brightness:</b> The brightness of the brightest pixel of the IR point
* <b>Area:</b> (Beta sensor only) The area of the IR point. Higher means that more pixels have detected the IR light

Below that, the detected base ID and command are displayed (Beta sensor only).

<BR CLEAR="right" />

## Base Setup
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Base.png?raw=true" align="right" width="500">


<BR CLEAR="right" />

## Remote Control
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Remote.png?raw=true" align="right" width="500">

<BR CLEAR="right" />

## Downloads
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Downloads.png?raw=true" align="right" width="500">

<BR CLEAR="right" />

## Touch
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Configuration/Touch.png?raw=true" align="right" width="500">

The touch settings cover settings that configure how touches are handled.<br>

* <b>Tap Mode:</b> You can tap the screen in order to interact with some canvas elements, such as opening doors. Here you can configure how taps are detected. More info on tapping <a href="https://github.com/CDeenen/MaterialPlane/wiki/Touch-Screen-Guide#tapping">here</a>
* <b>Token Drop Timeout:</b> Every time that a token is moved, a timer starts (or is reset). Once that timer has reached this value in milliseconds, it will drop the token. So if configured to 500ms and a mini hasn't been moved for 500ms, that mini will be dropped
* <b>Tap Timeout:</b> Sets the timeout to detect a tap, move info <a href="https://github.com/CDeenen/MaterialPlane/wiki/Touch-Screen-Guide#tapping">here</a>

<BR CLEAR="right" />