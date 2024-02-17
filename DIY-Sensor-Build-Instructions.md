# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/FullSensor.jpg" width="500">

There are 2 options for building a DIY sensor: a basic and a full sensor.<br>
<br>
A basic (ESP32 + IR sensor) sensor will work fine in practise, but you could add some extra's by using the full sensor.<br>
Additional features of the full sensor: <br>
<ul>
<li>Battery powered</li>
<li>Connection status led</li>
<li>Battery charging state LED/low battery waarning LED</li>
<Li>Full enclosure</li>
</ul>

The full sensor has 1 switch and 2 status LEDs.<br>

#### Switch
The switch switches the battery on, or off (the sensor is always on if it's powered by USB).<br>

#### Battery status indicator (left LED)
If on battery power:<br>
<b>Green</b> - Battery OK<br>
<b>Red</b> - Low battery<br>
<br>
If on USB power:<br>
<b>Off</b> - No battery connected/battery switched off<br>
<b>Blinking red</b> - Battery charging<br>
<b>Green</b> - Battery fully charged<br>
<br>
Using a 2000mAh, the low battery warning switched on after around 21 hours, with another 2.5 hours of battery life left.

#### Connection status indicator (right LED)
<b>Green</b> - Connected to at least 1 client<br>
<b>Red</b> - No connection<br>

# Basic Sensor
## BOM
<ul>
<li>1x ESP32 (make sure it's a 'normal' ESP32, not the ESP32-S2, ESP32-S3, etc)</li>
<li>1x <a href="https://github.com/CDeenen/MaterialPlane/wiki/DIY-Sensor-Build-Instructions#sourcing-parts">DFRobot SEN0158</a></li>
</ul>

## Assembly
All you have to do for the basic sensor is connect the 4 wires of the DFRobot to the ESP32:<br>
Red to 3.3V<br>
Black to GND<br>
Green to pin 22<br>
Yellow to pin 21<br>
<br>
You can then <a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#diy-sensor">install the firmware</a>, perform the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Initial-Sensor-Setup">initial sensor setup</a>, <a href="https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration">configure the module</a> and <a href="https://github.com/CDeenen/MaterialPlane/wiki/Calibration">calibrate the sensor</a>.

# Full Sensor
## BOM
<ul>
<li><a href="https://github.com/CDeenen/MaterialPlane_Hardware/tree/master/3D%20Models">3D printed parts</a></li>
<li>1x DFRobot SEN0158</li>
<li>1x TinyPICO (the original micro USB variant)</li>
<li>2x 5mm Red/Green common cathode LED</li>
<li>2x 180 ohm resistor</li>
<li>1x 12K resistor</li>
<li>1x 22K resistor</li>
<li>1x switch</li>
<li>1x Li-Po battery (max size: 35x53x11mm)</li>
<li>9x M3x8mm countersunk bolts</li>
<li>1x M5x22mm bolt</li>
<li>1x M5 nut</li>
</ul>

## Sourcing parts
<b>DFRobot SEN0158</b><br>
DFRobot: https://www.dfrobot.com/product-1088.html <br>
Robotshop: https://www.robotshop.com/en/ir-tracking-camera.html <br>
Mouser: https://eu.mouser.com/ProductDetail/DFRobot/SEN0158?qs=lqAf%2FiVYw9hCccCG%252BpzjbQ%3D%3D <br>
DigiKey: https://www.digikey.nl/product-detail/nl/dfrobot/SEN0158/1738-1250-ND/7087147 <br>
TME: https://www.tme.eu/nl/details/df-sen0158/cameramodules/dfrobot/sen0158/ <br>
Gotronic: https://www.gotronic.fr/art-camera-ir-de-positionnement-sen0158-22705.htm <br>
<br>
<b>TinyPICO</b><br>
Adafruit: https://www.adafruit.com/product/4335 <br>
Core Electronics: https://core-electronics.com.au/tinypico-esp32-development-board.html <br>
Tinytronics: https://www.tinytronics.nl/shop/en/communication/bluetooth/tinypico-esp32-pico-d4-wifi-and-bluetooth-board <br>
<br>
<b>Battery</b><br>
Must be 35x53x11mm or smaller. You can get batteries with capacities of up to 2000mAh within that size, such as:<br>
https://www.tinytronics.nl/shop/en/batteries/li-po/li-po-accu-3.7v-2000mah-jst-ph <br>
<br>
Unfortunately, the sensor isn't able to fully deplete the battery on use, because the TinyPICO has no boost circuitry, so it is considered empty when the voltage drops to around 3.7V. However, after doing an endurance test, the 2000mAh battery I used lasted for around 23:30 hours, so you could probably get away with a 1000 to 1500mAh battery even for the longest gaming sessions.<br>

<br>
<b>Switch</b><br>
Unfortunately I don't have a manufacturer or parts number for these switches, because I bought them on eBay. If you search for "spdt miniature slide switch black" on eBay, and match the picture with the one below, you should be fine.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/Switches2.jpg" width="500">

<br>
<b>Other pars</b><br>
The other parts can be generic. Here is what I used:<br>
LED: https://www.tinytronics.nl/shop/en/lighting/led/rg-led-5mm-green-en-red-diffuse-common-cathode <br>
Resistors: Normal wired 1/4W resistors, can be found at any electronic component supplier<br>




## Build Instructions
Files for 3D printing can be found <a href="https://github.com/CDeenen/MaterialPlane_Hardware/tree/master/3D%20Models">here</a>.

<b>1.</b> Clean the enclosure, and make sure all components fit. Especially the IR sensor and the TinyPICO might be a tight fit (see the images below for the proper placement and positioning). If necessary, cut away small parts of the enclosure with a sharp knife, to make room for the components. You might have to drill out the LED holes with a 5mm drill, if they do not fit.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/EmptyEnclosure.jpg" width="500">

<b>2.</b> Grab an M3 bolt, and screw it into all the holes, to form the thread. It should give some resistance (and the bolt will get hot, so you might have to let it cool down between holes), but it should be possible without too much problems.<br>
<br>
<b>3.</b> Cut the length of the cable of the IR sensor to around 5 cm, and remove the outer sleeve.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/SensorCutWires.jpg" width="500">

<b>4.</b> (Optional) Remove the LED inside the IR sensor by prying open the top, removing the circuit board, and desoldering the LED. This will reduce the power consumption by around 20 mA, increasing battery life. When done, insert the circuit board and wrap some tape around the end of the sensor to prevent the circuit board from falling out<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/RemoveLED1.jpg" width="500">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/RemoveLED2.jpg" width="500">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/RemoveLED3.jpg" width="500">

<b>5.</b> Solder the 4 wires from the IR sensor to the TinyPICO:<br>
Red to 3.3V<br>
Black to GND (next to RST)<br>
Green to pin 22<br>
Yellow to pin 21<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/SensorWiring.jpg" width="500">

<b>6.</b> Take the two LEDs and two 180 ohm resistors. Bend the 3 legs of each LED at a 90 degree angle. Cut the center pin (common cathode) pin to a length of around 5 mm, and do the same with one end of each resistor. Then solder the resistor to the center pin of the LED. Take 2 red and 2 green wires (cut them from the remaining IR sensor wire), and cut them to a length of around 8 cm. Solder the green wires to the leg of the LED that's connected to the green LED (check the datasheet), and do the same for the red wires and the red LED's leg.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/LEDWiring.jpg" width="500">

<b>7.</b> Solder the red and green wires to the TinyPICO:<br>
LED1 red wire to pin 26<br>
LED1 green wire to pin 25<br>
LED2 red wire to pin 15<br>
LED2 green wire to pin 27<br>
<b>Note:</b> In the image below I switched the red and green wires around, due to a wiring mistake. Please use the pin numbers above.<br>
<br>
<b>8.</b> Solder one leg of the 12K and 22K resistors together. Solder the other leg of the 22K resistor to GND (next to 5V), and the other leg of the 12K resistor to 5V. Cut a wire to around 4 cm (I used green in the image below), and solder that wire to the connection between the two resistors, and pin 32.<br>
<br>
<b>9.</b> Solder the positive (red) wire of the battery to BAT, and the solder a 8 cm long black wire to GND (solder it to the leg of the 22K resistor).<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/TinyPICOWiring.jpg" width="500">

<b>10.</b> Carefully glue to switch to the enclosure (see below for position). You can use superglue, or similar. Be careful to only glue the sides, you don't want any glue in the switch, or it might not work anymore.<br>

<b>11.</b> Push the two LEDs into the holes close to the switch (LED1 to the left in the image, LED2 to the right). It should be a friction fit, but if they are loose, you can glue them. Make sure to push them as far as they will go.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/LEDsNextToSwitch.jpg" width="500">

<b>12.</b> Solder the two resistors to the center lug of the switch, and solder the black wire connected to GND on the TinyPICO to the same lug. Solder the negative (black) wire of the battery to the top lug of the switch as seen in the image (wiring not shown in image below, but look at the orientation).<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/SwitchWired.jpg" width="500">

<b>13.</b> Slide the IR sensor into its cavity (from the inside) until it sticks out the front, place the TinyPICO in its spot. Clamp the TinyPICO down with the 'ControllerBracket' (don't overtighten), and loosely screw the 'SensorBracket' down. The sensor should still be able to rotate.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/Brackets.jpg" width="500">

<b>14.</b> Connect the USB cable to the TinyPICO and upload the Arduino code (<a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#diy-sensor">instructions here</a>).
<br>

<b>15.</b> Install and enable the Foundry module, and check if everything works. Make sure to set up the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Module-Settings">module settings</a> and <a href="https://github.com/CDeenen/MaterialPlane/wiki/Calibration">calibrate</a> the sensor.
<br>

<b>17.</b> Open the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Calibration">calibration menu</a>. Make sure the enclosure is laying flat, and move the IR source horizontally. Rotate the sensor inside the enclosure until the dot in the calibration screen also moves horizontally. Then screw it down properly.<br>
<br>
<b>18.</b> Insert the battery inside the enclosure, screw down the lid, and use an M5 bolt and nut to attach the mount.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/Battery.jpg" width="500">

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/Lid.jpg" width="500">

# Sensor Mount
This is a simple sensor mount, that can be screwed on a microphone stand, and holds the sensor. It consists of 2 parts, held together with an M5x22mm bolt. Can be printed with either a FDM or resin printer.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/DIY Hardware/SensorMount.jpg" width="500">

### BOM
1x Micstand Mount<br>
1x Sensor Mount<br>
1x M5x22mm bolt<br>
1x M5 nut<br>
