Please make sure you've done the following:<br>
<ul>
<li><a href="https://github.com/CDeenen/MaterialPlane/wiki/DIY-Sensor-Module-Build-Instructions">Built a sensor unit</a></li>
<li><a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions">Installed the Arduino code</a></li>
<li><a href="https://github.com/CDeenen/MaterialPlane/wiki/DIY-Base-Build-Instructions">Made one or more IR bases</a></li>
<li>Installed the Foundry module</li>
<li><a href="https://github.com/CDeenen/MaterialPlane/wiki/Module-Settings">Set up the module settings</a></li>
<li><a href="https://github.com/CDeenen/MaterialPlane/wiki/Calibration">Set up the IR sensor settings in the calibration menu, and calibrated the sensor</a></li>
<li>Disabled SSL in Foundry. Unfortunately SSL is currently not supported (see below)</li>
</ul>

Once everything has been set up, the module is simple to use.<br>
For each mini that you want to track, you need an IR base. Simple place the mini on top, making sure that the LED is always oriented in the same way (the same way you did when calibrating, see below). Simply press the switch on the base, move the mini to its new location, and release the switch.

### SSL Support
Unfortunately, the Arduino websocket library does not support SSL at the moment, this means that if you attempt to connect from a Foundry server that uses SSL to the IR sensor, you will not be able to connect. Since most people will probably use this module in a local game, this is not an issue for most people.<br>
I will be working on a workaround.