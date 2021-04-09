# This wiki is a work in progress!

# Material Plane
Material Plane is a <a href="https://foundryvtt.com/">Foundry VTT</a> module that allows physical minis to be tracked by Foundry when using a horizontally mounted TV. This allows you to bring the joy of physical minis into Foundry.<br>
<br>
The system consists of an IR sensor, and IR enabled mini bases. These bases contain IR LEDs that are tracked by the sensor. The sensor then relays this information to foundry over WiFi, where the information is interpreted as token movement.<br>
<br>
You can use any TV, monitor or projector for this.

[![Youtube Video](https://github.com/CDeenen/MaterialPlane/blob/master/Module/img/YoutubeVid.png)](https://youtu.be/y_IouB-SDnk "FoundryVTT IR Mini Control")

## Requirements
You need the following for this module to work:
<ul>
<li><b>Horizontally mounted TV</b></li>
<li><b>IR Sensor Module</b></li>
<li><b>Mount</b></li>
<li><b>IR Mini Bases</b></li>
</ul>
Currently you'll have to source everything yourself. I might consider selling parts or complete kits if there's enough demand (let me know if you'd be interested).

### IR Sensor Module
I recommend building the <a href="https://github.com/CDeenen/MaterialPlane/tree/master/3D%20Models#full-sensor">full sensor unit</a>. But the module will work fine with just using a generic ESP32 and DFRobot IR sensor.<br>
See the above link for a full BOM and building instructions for the full sensor unit.