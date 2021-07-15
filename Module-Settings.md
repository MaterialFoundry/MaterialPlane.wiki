The module settings set the behavior of Material Plane. You can reach these settings by navigating to the 'Game Settings' sidebar tab, pressing 'Configure Settings', then pressing 'Module Settings' and then scrolling to the 'Material Plane' section.<br>
<br>
In the module settings screen, you can find the following settings:
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/ModuleSettings.png" align="right" HSPACE="5" width="400">
<ul>
<li><b>Enable Module</b> - Enables the module</li>
<li><b>Movement Method</b> - You can select between three different movement methods. The first (<b>Default</b>), will behave identical to the default Foundry movement: you drag the token, and vision is only updated after releasing the token. The second method (<b>Live</b>), will update the vision while the token is being dragged. The third method (<b>Step-by-Step</b>) will divide the movement into steps of 1 gridsize, which means that the movement and vision is updated constantly</li>
<li><b>Deselect Token After Drop</b> - Automatically deselects the token once you release the switch. If all tokens are deselected, vision will be shared between all tokens, so it is probably preferable to enable this setting.</li>
<li><b>Draw Movement Marker</b> - Enabling this will draw a square on the screen where the token will end up if you release it. The square is green if the square is an allowed spot, and red if it isn't allowed (for example, when it's behind a wall).</li>
<li><b>Non-Owned Movement</b> - Allows the movement of non-owned tokens, without being able to see their vision. Useful if NPC minis are being tracked</li>
<li><b>Hide Display Elements</b> - Hides all display elements on the target client to give a clean view. Client can toggle the setting with Ctrl</li>
<li><b>Target Name</b> - Player name of the client that has the TV connected. Is set to 'Observer' by default</li>
<li><b>Sensor Module IP</b> - IP address of the sensor module. More information <a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#configuration">here</a></li>
</ul>