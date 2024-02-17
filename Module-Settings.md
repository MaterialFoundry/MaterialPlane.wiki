# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

In the module settings, you can configure some module-specific settings. You can enter the module settings by clicking 'Configure Settings' in the 'Game Settings' sidebar tab, then click 'Module Settings' in the top right, and look for 'Material Plane'.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/ModuleSettings.jpg" align="right" height="500">

* <b>Enable Module</b>: Can be used to prevent the current client from trying to connect to the sensor
* <b>Movement Method</b>: Sets the token movement and vision method. 'Default' is the default Foundry behavior, where vision is updated after a token is dropped. 'Live' updates the vision while a token is moved (similar to the 'Token Drag Vision' setting in the core settings). 'Step-by-Step' updates the token location and vision whenever a token is dragged onto a new grid space. Information on how these movements affect performance can be found <a href="https://github.com/CDeenen/MaterialPlane/wiki/Improving-Performance#movement-method">here</a>
* <b>Deselect Token After Drop</b>: When a token is moved, Foundry will automatically select it. When you finish moving the token, it will automatically deselect it if this setting is enabled, otherwise it will stay selected
* <b>Draw Movement Marker</b>: Draws a square on the canvas while a token is being moved to indicate where the token will land when it is dropped. Valid grid spaces result in a green marker, invalid grid spaces (for example, due to wall collision) result in a red marker
* <b>Non-Owned Movement</b>: Allows Material Plane to move NPC tokens. Vision will not be shared with the players. This must be enabled if you want to use Material Plane for NPCs.
* <b>Hide Display Elements</b>: Enabling this will hide all the display elements in Foundry on the TV client. Pressing 'Ctrl' will unhide them
* <b>Pen Menu Size</b>: Sets the size of the pen menu. Unit is relative to the grid size
* <b>Target Name</b>: The name of the Foundry user that the TV client logs into. Material Plane is only active for that user
* <b>Sensor Module IP Address</b>: The IP address and port of the sensor. By default this is 'materialsensor.local:30000'. If you've changed either the sensor name or the websocket port (in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#network-tab">webserver</a>), you will need to change this accordingly ('[name].local:[websocket port]')
* <b>Use Material Server</b>: You can use <a href="https://github.com/CDeenen/MaterialServer">Material Server</a> (v1.0.3+) as a proxy in case your Foundry server is secured, or if you want to connect the sensor through USB
* <b>Material Server IP Address</b>: The IP Address and port of Material Server. By default this is 'localhost:3001', but can be configured. More info <a href="https://github.com/CDeenen/MaterialServer#connecting-to-foundry">here</a>