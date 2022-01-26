# This is still a work in progress!

# Introduction
This is a guide for setting up and using the Material Plane beta hardware.<br>
<br>
If you notice any mistakes, find dead or incorrect hyperlinks, miss information, or have other comments about this guide, please let me know!

## Getting Started
While I suggest you read this whole guide, if you want to get started quickly, follow these steps:

1. <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-hardware">Charge the hardware</a>
2. <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#updating-the-firmware">Update the firmware</a> (if necessary)
3. Perform the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">initial sensor setup</a>
4. Figure out the optimal <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-positioning">sensor positioning</a>, and mount the sensor
5. <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#optimal-sensor-configuration">Configure the sensor for optimal results</a>
6. <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#installation">Install the Foundry module</a>
7. <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-calibration">Calibrate the sensor</a>
8. Learn how to use the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-bases">bases</a> and <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-the-pen">pen</a>

# Contents

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Hardware Overview</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Base</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Pen</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Sensor</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Dock</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Dock Expansions</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#hardware-overview">Sensor Mount</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-hardware">Charging the Hardware</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#powering-the-dock">Powering the Dock</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-bases">Charging bases</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-pen">Charging the Pen</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-sensor">Charging the Sensor</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#updating-the-firmware">Updating the Firmware</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-setup">Initial Setup</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#updating-the-base-or-pen-firmware">Updating the Base or Pen Firmware</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#updating-the-sensor-firmware">Updating the Sensor Firmware</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-configuration">Sensor Configuration</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">Initial Sensor Setup</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup-fallback-method">Initial Sensor Setup Fallback Method</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-webserver">Sensor Webserver</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#status-tab">Status Tab</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#network-tab">Network Tab</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-tracker-tab">IR Tracker Tab</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-positioning">Sensor Positioning</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#optimal-sensor-configuration">Optimal Sensor Configuration</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-calibration">Sensor Calibration</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#single-point-calibration">Single Point Calibration</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#multi-point-calibration">Multi Point Calibration</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#offset-calibration">Offset Calibration</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#post-calibration-configuration">Post-Calibration Configuration</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#foundry-module">Foundry Module</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#installation">Installation</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">Module Settings</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-configuration-screen">Sensor Configuration Screen</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-base-setup">IR Base Setup</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#usage">Usage</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-bases">Using Bases</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#mounting-minis">Mounting Minis</a>
>>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#moving-minis">Moving Minis</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#linking-bases-to-tokens-or-actors">Linking Bases to Tokens or Actors</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-the-pen">Using the Pen</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#alternative-connection-methods">Alternative Connection Methods</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#connecting-through-material-server">Connecting Through Material Server</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#connecting-through-usb">Connecting Through USB</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#misc">Misc</a>
>* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-a-lens">Using a Lens</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#troubleshooting-guide">Troubleshooting Guide</a>

* <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#faq">FAQ</a>

# Hardware Overview
This section gives an overview of the hardware in the Material Plane beta kit.

## Base
If a mini is placed on a base, the base allows that mini to be tracked. This works because there is an IR LED in the base, which lights up when the base is tilted. This IR light is then picked up by the sensor, who sends the coordinates to Foundry.<br>
The top of the base has 2 LEDs, a red indicator LED and an IR LED. Only the IR LED is used for the tracking, the indicator LED is only there to tell the user that the base is active. The IR LED is visible in the image below, however, in real life it is not visible.<br>
The side near the LEDs has the power switch. With the LED side facing up, and the switch side facing you, the base powers on by sliding the switch to the left.<br>
On the bottom of the base are 3 contacts. 2 of these are used for charging the base, while the third is used for programming the firmware. They interface with spring terminals on the dock.
<BR CLEAR="right" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_Top.jpg" align="left" height="350">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_Front.jpg" align="center" height="350">
<BR CLEAR="right" />

## Pen

<BR CLEAR="right" />

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Pen.jpg" align="left" HSPACE="5" width="300">
The pen is a multi-purpose tool, that allows the user to interact with Foundry without using a keyboard and mouse. Similar to the bases, the location of the pen is picked up by the sensor, because the pen has an IR LED. Pen rotation can also be detected through the use of a secondary LED. The exact functions of each of the 3 buttons will be discussed <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-the-pen">later</a>.<br>
During normal operation, the side with the bolts should be held up, where the side with the sharpened tip is the front. On the top side (with the bolts), there are 2 IR LEDs, one on either end of the pen, and a red indicator LED. The indicator LED is only there to indicate that the pen is active.<br>
On the left (bolt side up) there are 2 push buttons, and on the right there is 1 push button and the power switch. The pen is switched on when the power switch is switched towards the front of the pen.<br>
On the bottom of the pen are 3 contacts. 2 of these are used for charging the pen, while the third is used for programming the firmware. They interface with spring terminals on the dock.<br>

<BR CLEAR="left" />

## Sensor

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Sensor%20Mounted.jpg" align="left" HSPACE="5" width="500">

The sensor detects the location of bases and the pen, does some calculations to ensure the coordinates are correct, and sends that data to Foundry.<br>
The components that do the actual sensor are located behind a black piece of acrylic ('front glass') that is transparent to IR light.<br>
The left side (if the front glass is pointing towards you) has a power switch, USB-C port for charging, programming and communication, and 2 LEDs that can either be red or green.<br>
The sensor is on if the power switch is moved towards the back (away from the USB-C port), or if the sensor is connected through USB.<br>
The left LED is a <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-sensor">battery charge indicator</a>, while the right LED indicates that a <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">connection is established to a client</a>.

<BR CLEAR="left" />

## Dock

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Dock_Top.jpg" align="left" HSPACE="5" width="500">

The dock is used to charge and program the bases and pen. The dock can hold and charge 4 bases, through the spring terminals located in each charging slot. On the right side there's an extrusion that connects to the pen. Each charging slot and the pen slot has an indicator LED that indicates the charging state of the base. More info on that in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-hardware">charging section</a>.<br>
The left of the dock has a USB-C connector for power and programming.<br>
There are 4 contacts, in pairs of 2, that are used to connect dock expansions.

<BR CLEAR="left" />

## Dock Expansions

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Dock_Expansions.jpg" align="left" HSPACE="5" width="500">

Dock expansions stack on top of the dock, and can be used to charge more bases, or charge the sensor. More info on that in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#charging-the-hardware">charging section</a>.

<BR CLEAR="left" />

## Sensor Mount

The sensor mount is used to mount the sensor to a microphone stand, the ceiling, or another surface.<br>
The sensor sticks to the mount using magnets, allowing the user to easily remove the sensor for charging or programming.<br>
The mount has 2 rotation options, that can be loosened or tightened using screws. Please take care when tightening these screws. The small screw can easily strip, while the bigger screw can cause the body to crack. I have been able to screw them tight enough that they don't allow movement, but please increase the tension in small increments.<br>
The mount can be threaded onto a microphone stand with 3/8" 16tpi BSW thread, or a 4mm wide screw can be used for mounting on a ceiling or other surface.<br>
For a more permanent mount, you can screw a M3x6mm screw through the sensor mount into the sensor.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Sensor%20Mount.jpg" align="left" HSPACE="5" width="1000">

<BR CLEAR="left" />

# Charging the Hardware
You will need to charge at least the bases and sensor, and potentially also the pen. If you have the sensor charging dock expansion, you can charge everything from the dock, otherwise you'll need to charge the sensor separately.<br>
Whenever directions are mentioned in relation to the dock (top, right, etc), it is assumed that the USB port on the dock is located on the left, and you're looking down onto the top of the dock.

## Powering the Dock
The dock is powered through a USB-C connection. Power can be delivered through the cable from any USB port, whether this is on a USB charging adapter, a computer, or USB hub.<br>
The dock requires 5V (which is de default for USB), and can charge at any current rating, however, charging may be slower. Below are some recommended minimum current ratings, depending on your setup:<br>
* Up to 4 bases + pen: 500mA+
* Up to 4 bases + pen + sensor: 1500mA+
* 4 to 8 bases + pen: 750mA+
* 4 to 8 bases + pen + sensor: 1750mA+

Using a power supply that has a current rating higher than that is fine, it will not hurt the hardware.

## Charging Bases

The dock is able to charge up to 4 bases simultaneously. Each charging point has 2 or 3 spring terminals that mate with 3 connections at the bottom of the base, the outer 2 contacts are used for charging, while the center contact is used for programming (only available on the top-left charging port).<br>
To charge a base, place the base down into one of the charging slots, with the LEDs on the base facing to the top. This way, the spring terminals on the dock align with the connections on the bottom of the base. You'll notice that the base is magnetically attracted to the dock, keeping the base in place, even when you hold the dock upside-down. Accidentally placing the base in a wrong orientation will not damage the hardware.<br>

<BR CLEAR="left" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_Charging.jpg" align="left" height="300">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_ChargeContacts.jpg" height="300">
<BR CLEAR="left" />

Each charging slot has its own indicator LED, which can be viewed from the top or side of the dock, and will display 3 colors:

* Orange: No base connected
* Red: Base is charging
* Green: Base is fully charged

Bases can be either on or off while charging.<br>
Charging a base from fully empty to full takes 60 to 90 minutes. You can safely leave the bases in the charger, even if they are fully charged.<br>
If you remove a fully charged base from the dock and immediately place it back, you'll notice that the indicator LED will at first turn red. This is normal, because the charging electronics first needs to recheck the battery before it can determine that the battery is fully charged. This shouldn't take more than a few seconds.<br>
There is no way to know the battery level of the bases (except when full), therefore, it is recommended to recharge them before each gaming session.<br>
<br>
If you have a base charging dock expansion, you can expand the number of bases that you can charge by 4. You can stack multiple base charging dock expansions to further increase the charging capacity.<br>
Each expansion has 4 spring terminals in groups of 2 at the bottom, while the dock (and other expansions) has corresponding contacts at the top. To connect the expansion, place it on top of the dock in such a way that the spring terminals align with the contacts. There are 2 orientations that will work (rotated by 180 degrees), the other orientations will not damage the hardware, but will not allow the expansion to function. If the pins align, and you've powered the dock, you'll notice that the LEDs on the expansion will light up. If they don't, please try wiggling around the expansion, as the pins might be slightly misaligned.<br>
Charging the bases in the expansion is the same as on the dock.

<BR CLEAR="left" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_Charge_Exp.jpg" align="left" height="250">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Base_Charge_Exp2.jpg" height="250">
<BR CLEAR="left" />

## Charging the Pen
The pen has a charging location on the right side of the dock. You'll notice that there is a slight extrusion with 3 spring terminals, that mate with contacts on the bottom of the pen (the side without screws). To charge the pen, place it so the contacts align. If done properly, the pen should be centered on the right side of the base, with 2 push buttons visible on the top of the base (the bottom has a push button and slide switch). Magnets should hold the pen in place.<br>
<b>There is a possibility to connect the pen wrong, doing this might damage the pen, the dock, or both. The correct placement should be obvious, but please pay attention.</b><br>

<BR CLEAR="left" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Pen_Charging.jpg" align="left" height="350">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Pen_ChargePort.jpg" height="350">
<BR CLEAR="left" />

Similar to the base charging slots, there is an indicator LED, which can be viewed from the top of the dock, and will display 3 colors:

* Orange: No base connected
* Red: Base is charging
* Green: Base is fully charged

The pen can be either on or off while charging.<br>
Charging a pen from fully empty to full takes 90 to 120 minutes. You can safely leave the pen in the charger, even if it is fully charged.<br>
If you remove a fully charged pen from the dock and immediately place it back, you'll notice that the indicator LED will at first turn red. This is normal, because the charging electronics first needs to recheck the battery before it can determine that the battery is fully charged. This shouldn't take more than a few seconds.<br>
There is no way to know the battery level of the pen (except when full), therefore, it is recommended to recharge it before each gaming session.<br>

## Charging the Sensor
You can charge the sensor either through the USB-C port on the sensor, or through a sensor charging dock expansion.<br>
To charge the sensor through the USB port, you need to supply 5V (default USB voltage). The maximum charging current is 1000mA, so using a current rating lower than that will decrease the charging time, but will not damage the hardware. Using a current rating higher than 1000mA will also not damage the hardware, but it will still only charge at 1000mA.<br>
Connecting the sensor through USB will switch on the sensor. To the right of the USB port, there are 2 LEDs, the left one is the battery charge indicator that has the following states:

* Blinking/Fading Red (USB connected): Sensor is charging
* Green (USB connected): Sensor is fully charged
* Red (USB not connected): Battery level is lower than 25%
* Green (USB not connected): Battery level is higher than 25%

To charge the sensor through the dock expansion, you must place the expansion on top of either the dock itself, or a base charging dock expansion.
The expansion has 4 spring terminals in groups of 2 at the bottom, while the dock (and other expansions) has corresponding contacts at the top. To connect the expansion, place it on top of the dock in such a way that the spring terminals align with the contacts. There are 2 orientations that will work (rotated by 180 degrees), the other orientations will not damage the hardware, but will not allow the expansion to function.<br>
The top of the sensor charging dock expansion has 2 spring terminals that mate with 2 contacts on the bottom of the sensor. To charge the sensor, place it on top of the expansion so that the pins align. If it is placed correctly, the sensor will be centered on the expansion. Magnets hold the sensor in place.<br>
<b>There is a small possibility to connect the sensor wrong, doing this might damage the sensor, the dock, or both. The correct placement should be obvious, but please pay attention.</b><br>

Due to a mistake in the hardware, on the dock expansion the sensor will not display its charging state when the sensor is switched off. Leaving the sensor on while charge will not damage it, so if you want charging feedback, you'll have to leave the sensor on. It will still charge the sensor (assuming all the pins are properly lined up).

<BR CLEAR="left" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Sensor%2BExp.jpg" align="left" height="250">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Sensor%2BExp2.jpg" height="250">
<BR CLEAR="left" />

# Updating the Firmware
The bases, pen and sensor all use firmware that might need to be updated. Please follow the instruction below to do this.

## Initial Setup
Before you can update the firmware, you'll need to properly set up your computer. You have to do this once:
1. Download the latest version of <a href="https://www.arduino.cc/">Arduino</a>
2. Download and install the <a href="https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them">USB drivers</a>
3. Open the Arduino software, go into 'File' -> 'Preferences' and click the icon to the right of 'Additional Boards Manager URLs'
4. Add the following 2 lines (need to be on their own line): `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json` and `http://drazzy.com/package_drazzy.com_index.json`
5. Exit out of the preferences, and click 'Tools'-> 'Board: ...' -> 'Boards Manager...'
6. At the top, search for `esp32`, then click the version pulldown to the left of 'Install' and select `1.0.6`, then press 'Install'. Versions later than 1.0.6 are currently not supported
7. In the same Boards Manager, search for `megaTinyCore` and press 'Install'
8. Install the <a href="https://github.com/me-no-dev/arduino-esp32fs-plugin#installation">ESP32 filesystem uploader</a>

## Updating the Base or Pen Firmware
You can update the base or pen firmware through the dock. For the bases, you have to use the top-left charging location (if the USB connector is to the left, it's the charging location with 3 spring terminals), for the pen, you connect it as if you'd charge the pen.<br>
You cannot have a base in the base update location, and the pen connected at the same time while updating the firmware.<br>
The base or pen that you want to update needs to be switched on. For the base, with the LED side facing up, and the slide switch facing you, move the slider to the left. For the pen, with the bolt side facing up, and the slide switch facing you, move the slider to the right.

1. Download the latest release (Base.zip or Pen.zip under 'Assets') for the <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=base&expanded=true">base</a> or <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=pen&expanded=true">pen</a>
2. Extract the .zip file and open Base.ino or Pen.ino in the Arduino software
3. In the Arduino software, click 'Tools' -> 'Board: ...' -> 'megaTinyCore' -> 'ATtiny3226/3216/1626...'
4. Click 'Tools' -> 'Chip or Board: ...' -> 'ATtiny416'
5. Click 'Tools' -> 'Clock ...' -> '5MHz internal'
6. Make sure the dock is not connected and click 'Tools' and see which ports are available under 'Port' (if any)
7. Connect the dock and click 'Tools' -> 'Port: xxx' and select the port that has just appeared
8. Click 'Tools' -> 'Programmer' -> 'SerialUPDI with 4.7k resistor or diode (230400 baud)'
9. Make sure the pen or base is switched on and you don't have both a base on the top-left charging location and a pen connected to its charging spot
10. Click 'Upload' (arrow pointing to the right in the top-left of the Arduino software)
11. The firmware will now compile and be uploaded. If all went well, near the bottom it should say `Done uploading.`

If a COM port isn't detected when connecting the dock, make sure your cable or USB port isn't faulty. Please try another cable or USB port.<br>
You could also try reinstalling the <a href="https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#drivers-if-you-need-them">USB drivers</a>.<br>
<br>
If you get the error `pymcuprog.pymcuprog_errors.PymcuprogError: UPDI initialisation failed`, this usually means that the dock couldn't connect properly to the base or pen. Please check/try the following:

* When updating a base, make sure it's in the top-left position
* When updating a base, make sure the pen is not connected to the dock
* When updating the pen, make sure there is no base in the top-left position
* Make sure the base/pen is switched on
* Try removing and then placing the base/dock on the dock again
* Try pressing down on the base or holding the pen to the dock by hand

## Updating the Sensor Firmware
You can update the sensor by connecting it to your computer through the USB-C port.

1. Download the latest release (Sensor.zip under 'Assets') for the <a href="https://github.com/CDeenen/MaterialPlane_Hardware/releases?q=sensor&expanded=true">sensor</a>
2. Extract the .zip file and open Sensor.ino in the Arduino software
3. In the Arduino software, click 'Tools' -> 'Board: ...' -> 'ESP32 Arduino' -> 'ESP32 Dev Module'
4. Make sure the seensor is not connected and click 'Tools' and see which ports are available under 'Port' (if any)
5. Connect the sensor and click 'Tools' -> 'Port: xxx' and select the port that has just appeared
6. Go into the 'userSettings.h' tab, and make sure that under 'HW_VERSION', `#define HW_BETA` is uncommented (remove '//', '#define' should be dark green)
9. Click 'Upload' (arrow pointing to the right in the top-left of the Arduino software)
10. The firmware will now compile and be uploaded. Please note that the compilation might take a while. If all went well, near the bottom it should say `Done uploading.`
11. Click 'Tools -> 'ESP32 Sketch Data Upload', which will upload the webserver files. If all went well, near the bottom it should say `SPIFFS Image Uploaded`

# Sensor Configuration

## Initial Sensor Setup
For this guide, I will assume that you use the sensor in a standard configuration. This means that it is connected to your local WiFi network, your Foundry server is run locally and unsecured (no SSL), and the sensor connects to Foundry directly (without Material Server, and over WiFi). Guides for setup variations will follow at a later time.<br>
If you run into any issues during this process, please refer to the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Installation-Instructions#firmware-v201-fallback-method">fallback method</a>.<br>
<br>
1. When the sensor is switched on, and it is not able to connect to any WiFi network (as will be the case when the sensor is new), the sensor will create its own WiFi network. This will be an open network called 'Material Sensor' 
2. Connect to this network (you might lose your connection to the internet)
3. Using an internet browser, browse to http://materialsensor.local/. Make sure it starts with 'http' and not with 'https'
4. You will be greeted by a screen with the text 'Establishing websocket connection with the sensor.' Please wait a few seconds

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Init-EstablishWS.png" HSPACE="5" align="center" height="350">
<BR CLEAR="left" />

5. Once the websocket connection is established, the main screen will open

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-Status.jpg" HSPACE="5" align="center" height="400">
<BR CLEAR="left" />

6. Click the 'Network' tab, and under 'Access Points', click 'Scan'
7. Wait a few seconds while the sensor scans for nearby WiFi networks. Once it's done, the detected access points will be displayed

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Init-ConnAP.png" HSPACE="5" align="center" width="350">
<BR CLEAR="left" />

8. Click on your network, fill in the password and press 'connect'. The sensor will now attempt to connect to your network
9. If all went well, after a few seconds the 'Network Status' fields should update with the SSID of your network, and the IP address of the sensor

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Init-NStatus.png" HSPACE="5" align="center" width="350">
<BR CLEAR="left" />

### Initial Sensor Setup Fallback Method
1. Open the Arduino Software
2. Set the correct port under 'Tools'
3. Open the 'Serial Monitor' in the top-right
4. In the 'Serial Monitor', in the bottom right, set the line-ending to 'Both NL & CR' and set the baud to '250000'
5. We want to connect the sensor to your WiFi. You can get a list of WiFi stations it can see by sending the `SCAN WIFI` command
6. To connect to your WiFi station, send the following command: `SET WIFI SSID "[ssid name]" "[password]"`. The 'ssid name' and 'password' fields are case sensitive. The sensor should then attempt to connect to the internet. If it's successful, it'll print 'WiFi connected with IP address: ...'
7. Send the `GET STATUS` command again and test if 'Connected' is set to 'True'

## Sensor Webserver
The sensor webserver can be accessed through http://materialsensor.local/ when the sensor is either connected to the same WiFi network as your computer, or when your computer connects to the network created by the sensor (see <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">Initial Sensor Setup</a>)<br>
The webserver can be used to configure all the sensor settings, and it can be used to check the status of various things, such as the battery or the WiFi connection. There are 3 tabs: 'Status', 'Network' and 'IR Tracker'.

### Status Tab

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-Status.jpg" HSPACE="5" align="right" width="400">

The first tab gives some information on the status of the sensor and the battery. Under the 'Status' section, you can double check that you've configured the firmware for the correct hardware (Beta), and what version of the firmware and webserver the sensor is running.

<b>Status</b>
* <b>Hardware Version</b>: Displays the hardware version as configured during a firmware upload (should be 'Beta)
* <b>Firmware Version</b>: Displays the current firmware version
* <b>Webserver Version</b>: Displays the current webserver version
* <b>Debug Enable</b>: Can enable debugging over the USB port, should be off during normal operation
* <b>Serial Output</b>: Enables the sensor to communicate over the USB port (instructions will follow later)

<b>Battery</b>
* <b>Charging State</b>: Indicates the charging state of the battery
* <b>USB Connected</b>: Indicates whether the USB cable is connected
* <b>Voltage</b>: Gives the battery voltage
* <b>Percentage</b>: Gives the approximate battery life in percent
<br>

* <b>Reset Settings to Default Values</b>: Resets all the sensor settings (including WiFi configuration) to their defaults
* <b>Restart Sensor</b>: Restarts the sensor

<BR CLEAR="right" />

### Network Tab

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-Network.jpg" HSPACE="5" align="right" width="400">

The next tab is the ‘Network’ tab, which will be used to connect to your WiFi router and configure some network related settings.<br>
At the top you’ll find some Status information. Connecting to a WiFi network is discussed in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">Initial Sensor Setup</a>.<br>

<b>Network Status</b>
* <b>Connection status</b>: This can be either 'Connected' or 'Disconnected', and indicates whether or not the sensor is connected to a WiFi network
* <b>SSID</b>: Gives the SSID (name of the network) that you've configured the sensor to connect to
* <b>IP Address</b>: Displays the IP address of the sensor
* <b>Name</b>: Displays and sets the name of the sensor, see below

#### Name
If you want, you can customize the name of the sensor. Changing this will do 2 things:
1. To connect to the webserver, you will have to connect to http://[name].local/
2. In the Foundry module settings, you will have to change the 'Sensor Module IP Address' to [name].local:30000

When you have 2 or more sensors on the same network, you will have to assign each a unique name, otherwise, you can leave it default.

<b>Access Points</b>
* <b>Scan for access points</b>: Scan for local WiFi access points (networks). Will be displayed in the field below
* <b>[list of access points]</b>: Displays a list of all nearby access points after scanning for them. Includes the SSID, signal strength and encryption type
* <b>Password</b>: Fill in the password of the access point (if any)
* <b>Connect</b>: Connect to the selected access point

<b>Websocket</b>
* <b>Mode</b>: Displays the websocket mode. Either 'Server' or 'Client'. Only 'Server' is currently supported
* <b>Port</b>: Displays and configures the websocket port. Should only be changed if you know what you're doing. Changing it will require you to change the 'Sensor Module IP Address' in the module settings
* <b>Connected Clients</b>: Displays how many clients are connected to the websocket server and their IP addresses

<BR CLEAR="right" />

### IR Tracker Tab

In the IR tracker tab, you can configure the settings of the IR tracking sensor. This screen is also accessible from within Foundry, by pressing the 'Sensor Configuration' button in the 'Game Settings' sidebar tab.<br>
This section only describes this tab, not how to <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-calibration">calibrate the sensor</a> or how to <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#optimal-sensor-configuration">configure the sensor</a> for the best results.<br>
The screen is divided into multiple drop-down sections. With the exception of the 'Coordinates' section, an explanation of every setting can be found when clicking the relevant section name.

#### Coordinates

The coordinates section displays a rectangle that shows what the sensor sees. So you now move a base in front of the sensor, you’ll see a red point appear, and in the table below if some information about the detected point. If you’re not seeing anything, try restarting the sensor, or go into ‘Exposure’ and press ‘Auto Expose’. Make sure that the base is in line of sight of the sensor.

<BR CLEAR="left" />
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-IRtracker.jpg" align="left" width="400">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-Coordinates.jpg" align="center" width="400">
<BR CLEAR="left" />

## Sensor Positioning
The <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-mount">hardware overview</a> section described the sensor mount, and that it can be mounted using a microphone stand, or to the ceiling.<br>
There are a few consideration that you have to make when decided where exactly the sensor is positioned above the TV.<br>
<br>
In this section, I will discuss moving the sensor or base in certain directions. These directions are from the point of view of someone sitting on the side of the table that gives a 'correct' view of the TV (so not upside down, or from the side). Moving forward means moving away from the user, towards what would normally be the top bezel of the TV. The bases have their LEDs on the side of the top bezel.<br>

**[this section will get images for clarification]**

### Distance
To get the most accurate positioning, you want to mount the sensor as close to the TV as possible. The sensor has a detection area, and any part of that area that is not used, is a loss in accuracy due to a reduced effective sensing resolution. You also don't want the sensor at the exact distance that the TV covers the whole sensing area, because any slight variation when you place the sensor in its mount, or any bump to the TV could result in misalignment.<br>
I'd try to leave around 5cm/2" around each side of the TV. If you're using separate LEDs for <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#multi-point-calibration">multi point calibration</a>, leave that amount of distance around those LEDs.<br>
This, of course, assumes that you have any control over the distance. If you mount the sensor to the ceiling, this will be more difficult. I'd suggest giving it a try at that distance, if you feel like the sensor needs to be closer, you can either make your own longer mount, or buy a microphone ceiling mount.<br>
If the sensor is not able to sense the whole TV, and you cannot raise the sensor any further, you could <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#using-a-lens">install</a> a lens in the sensor to widen the field of view.<br>
<br>
Please note that a longer distance between TV and sensor will not only result in a loss of resolution, but can also make it more difficult for the sensor the detect the LEDs. The first signs that this might be the case, is that the sensor can no longer determine the ID of the base or pen (you can check this in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-tracker-tab">IR tracker tab</a> or <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-configuration">sensor configuration screen</a>).<br>
It is useful to first mount the sensor non-permanently, so you can play around with different positions and orientations.

### Sensor Angle
For the sensor to detect bases or the pen, it needs line of sight to the IR led on the base/pen, and the IR LED needs to be bright enough. 
There are 4 things that can prevent this line of sight or reduce the apparent brightness of the IR LED:

1. <b>The mini</b>: Depending on the shape of the mini, parts of the mini could result in a loss of line of sight when held at certain angles. This could be shields, weapons, wings, etc. This can be reduced by properly <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#mounting-minis">mounting the mini</a>, or by moving the sensor forward or to the right (note that the IR LED that's used for tracking is on the top right side of the base).
2. <b>A hand</b>: When you pick up a mini, your hand might break the line of sight. This needs to be taken into account when <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#moving-minis">moving the mini</a>, since the base needs to be tilted to enable it, this is issue automatically reduced, and can be further reduced by moving the sensor forward.
3. <b>Base/Pen angle</b>: While the IR LEDs used in the base and pen have a wide emission angle, at some point the apparent brightness (from the sensor's point of view) is reduced too much, which will prevent the sensor from properly detecting the base or pen. For this reason, it is important that the base is not tilted too much, as discussed in the section on <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#moving-minis">moving minis</a>. For best performance, you'd want to move the sensor backwards (and to the left).
4. <b>Position of the base</b>: The effect of the position of the base on the TV is related to all of the above points. For bases closer to the top bezel of the TV, a hand or the mini might obstruct the line of sight easier, while the angle of the base will produce a better apparent brightness than a mini near the bottom bezel.

As can be seen in the list, points 1 and 2 favor a sensor more forward, while point 3 favors a more backward sensor location. In my experience, a sensor approximately above the top bezel is a good trade-off.

### Sensor Orientation
There are 2 acceptable sensor orientations. Either closer to the top bezel of the TV, or closer to the right bezel of the TV. This is because the IR LED is on the top right side of the base. The main factor determining which orientation is best for you, is how your players and the GM will be sitting around the TV.<br>
Because of the way you have to <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#moving-minis">move minis</a>, there are positions on the table from which it is more difficult, because in those positions, you ideally want to angle the mini away from you for improved detection. I suggest that the GM sits on that side of the table.<br>
For a setup where the sensor is located closer to the top bezel, the top bezel side of the TV is the most difficult to work with. In that case, the GM should probably sit on that side.<br>
For many groups, this would not work, because they want the players along the long sides of the TV to give them easier access to the whole TV. What you can do, is mount the sensor closer to the right side of the TV, and then have the GM sit on that side.<br>

## Optimal Sensor Configuration

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Webserver-Coordinates.jpg" align="right" width="400">

To find the optimal sensor configuration, you'll want to have the sensor mounted in or near its final mounting position.<br>
This configuration is performed either from the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-tracker-tab">IR tracker tab</a> or the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-configuration-screen">sensor configuration screen</a>).<br>
<br>
You will want the 'Coordinates' section open, so you can see if any bases are detected and what their apparent brightness is. The box at the top shows you the detection area, where any detected IR spot will be displayed as a red dot. The table under that gives information on the first 4 IR spots, while the bottom table gives the ID and command that the base is sending.<br>
<br>
The first thing you want to do is to place a mini near the center of your TV, in such a way that it stays active (place something under it to keep it at an angle). You can then press the 'Auto Exposure' button, and the sensor will try to find reasonable settings so the base is visible. If this doesn't work, in the 'Exposure' section, set 'Frame Period' to 50ms, 'Gain' to 1, and increase the exposure until you start to see a dot in the 'Coordinates' section. If 'Exposure' is set to the max, and you don't see anything, slowly increase the 'Gain'. If multiple spots appear (possibly random noise), take a note of the maximum brightness (in the 'Coordinates' section), then go into the 'Noise Filter' section and set 'Minimum Brightness' to a value slightly higher than the maximum brightness (this filters out any IR spots with brightness lower than 'Minimum Brightness'). If this doesn't work, repeat the procedure with a different base, or try restarting the sensor.<br>
<br>
Now that we have the sensor detecting the base in the center, we want to add a second base in the corner of the TV that's furthest away from the sensor (probably the bottom left or right), also making sure that the base stays active. If the second base is not detected, increase 'Exposure' or 'Gain' ('Exposure' first, then 'Gain') until it is. If it can't detect the second base, decrease 'Minimum Brightness' under 'Noise Filter'.<br>
We now want to configure the sensor so it can detect both bases optimally, which means increasing 'Exposure' and 'Gain' so the maximum brightness of both points is close to 255 (setting it too high might prevent the sensor from detecting the base, though). This probably means that the base in the center is close to 255, while the base in the corner is a lot lower.<br>
To prevent noise from being detected (from either other IR sources, or reflections of the sun or light bulbs), you can increase 'Minimum Brightness' under 'Noise Filter'. It needs to be lower than the dimmest point it has to detect, which is probably the base in the corner.<br>
<br>
Now play around with a base a bit. Move it around as if you were to move a mini, and observe whether it is detected correctly. If not, play around with the settings until you get the results you want. Don't worry yet if the sensor seems to respond slow, we'll address that next.<br>
<br>
Hopefully the sensor is able to correctly detect bases now. We now want to address the update frequency of the sensor.<br>
There are 2 settings that influence this, 'Frame Period' and 'Average Count'. 

* <b>Frame Period</b>: The frame period is the update period of the sensor (in ms). A higher setting results in a slower update frequency (frequency in Hz = 1000/[Frame Period]). The frame period needs to be higher than 'Exposure' + 2.7, besides that, it has no influence on detection accuracy or brightness.<br>
* <b>Average Count</b>: The average count is the number of readings the sensor makes and averages, before sending it to Foundry. So if it is set at 5, it will measure the IR points 5 times, take the average value, and then send it. This results in a higher accuracy, but reduces the update frequency (which is 1000/([Average Count]*[Frame Period])).

Having a high update frequency will reduce any lag between base movement and token movement, but can be quite a burden on your computer. Try setting it as high as possible first (so set the frame period and average count low), and see how it performs, especially in a scene with many walls or lights. If you notice performance issues, try increasing the average count first. For more info on improving the performance, check <a href="https://github.com/CDeenen/MaterialPlane/wiki/Improving-Performance">this</a> page.

<BR CLEAR="right" />

## Sensor Calibration
The sensing area of the sensor is bigger than your TV, and your TV is probably not perfectly aligned to the sensor (causing perspective, where the far side of the TV appears smaller than the near side). To fix this, the sensor needs to know the location of a detected base relative to the TV. This is done through something called a <a href="https://en.wikipedia.org/wiki/Homography">homography transform</a>, for which the sensor needs to know where the 4 corners of your TV are. To do this, you need to perform a calibration procedure. This procedure is necessary whenever you move either the sensor, or the TV.<br>
<br>
There are 3 calibration methods:
* <b>Single-point calibration</b>: You calibrate each corner of your TV one at a time
* <b>Multi-point calibration</b>: You calibrate all corners at the same time
* <b>Offset calibration</b>: Configures an offset to allow the calibration points to be somewhere else than the corner of your TV

The easiest method is 'single-point calibration'. With this method you use 1 base to calibrate one corner at a time. 'Multi-point calibration' is a more advanced method that can be used to calibrate the entire TV in one go. It can be used with extra IR LEDs that are mounted near the TV, or by using 4 bases. In either case there are 4 individual IR points that the sensor can detect to perform the calibration. If 'offset calibration' is not used, these 4 points need to be on the corners of the TV (the centers of the bases should align with the corners). This is usually not ideal, so with 'offset calibration' you can configure an offset between the IR points and the corner of the TV. This allows you to mount 4 LEDs in arbitrary places, or it allows you to use the bezel of your TV to accurately align 4 bases.

Calibration has to be done from the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-configuration-screen">sensor configuration screen</a> in Foundry, which can be accessed from the 'Game Settings' sidebar tab in Foundry, from both the GM or TV client.

### Single-Point Calibration

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/CalibrationProcess.jpg" align="right" width="300">

To perform single-point calibration, go into the 'Calibration' section in the calibration screen.<br>
Make sure 'Calibration Offset' is disabled, set 'Calibration Method' to 'Single Point', and press 'Calibrate'.<br>
If the TV client is connected, an overlay will be displayed, with 4 arrows pointing to each corner. A calibration popup will show for both the GM and TV client.<br>
To perform the calibration, move a base to a corner of the TV, making sure that the table in the calibration popup is updated. Position the base so that the center of the base is on the corner of the TV, then either place the base down so the IR LED switches off, or place a finger on top of the IR LED (the right one on the base) so the sensor can no longer see it. You should see that below the table, a 5 second countdown will start. After this countdown, the sensor will lock in that calibration point. Before the countdown is finished, you can move the base, and reset the countdown. You can also press 'Next' if you don't want to wait for the countdown.<br>
After the point is locked down, you can move to the next corner. You can do the corners in any order. After all 4 corners have been lock in, the calibration is done. The popup will automatically close after 5 seconds, or you can close in manually.<br>
At any time before the last point has been locked in, you can exit the screen to cancel the calibration.

<BR CLEAR="right" />

### Multi-Point Calibration
Multi-point calibration allows you to quickly calibrate all corners of the TV. You will need either 4 bases or 4 IR LEDs mounted near the corners of the TV. If you want to use bases, I suggest turning them upside down and then switching them on, which puts them in 'constant on' mode (the red LED will start blinking). In this mode they will constantly emit IR light so you can position them. Don't forget to switch them off again when you're done, because this will drain their batteries fast.<br>
With the 4 IR sources on, go into the 'Sensor Configuration'. First, make sure 'Calibration Enabled' is unticked, and check the 'Coordinates' section to make sure all 4 IR points are sensed by the sensor. Then, you can set the 'Calibration Method' to 'Multi-Point' and press 'Calibrate'.<br>
If all went well, the coordinates of the 4 IR points should be visible in the table, then press 'Calibrate' and you're done.

### Offset Calibration
Offset calibration can be used to configure an offset between the corners of your TV and the calibration points. First calibrate the TV using either single-point calibration or multi-point calibration. For this procedure you can choose your own calibration points. For example, you could use the bezel of the TV, which will give you very accurate calibration points.<br>
After that, set the 'Calibration Method' to 'Offset' and press 'Calibrate'. Now follow the steps for the single-point calibration procedure. During the offset calibration, you have to align the center of the base exactly with the corners of the TV.<br>
Once that has been configured, you can easily recalibrate your sensor using your new calibration points. 

### Post-Calibration Configuration
With the sensor calibrated, take a look at the 'Coordinates' section, and while moving a base around, observe if the red dot moves towards the edge of the box when you move the base to a corner. If you notice that the red dot doesn't move in the same direction as the base, head over to the 'Transform' section and enable mirroring or rotation ('Rotate' switches X and Y around).<br>
<br>
At this point, you can close the calibration screen, and try to move a token around. When you move a base around, you should see a red dot appear in Foundry, move that dot onto a token to 'grab' it. Check if the relative location of the token stays constant when you move the base around. If the distance between token and base increases or decreases a lot, you might want to consider recalibrating. If the relative distance stays constant, or only changes slightly, you can go back into the calibration screen and change the X and Y Offset, to make sure the token is exactly underneath the base.

# Foundry Module
To use Material Plane, you will need to install and configure the module.

## Installation
There are 3 ways to install Material Plane. I suggest you use the first method. The second method doesn't really offer any advantages. The third method is mainly useful if you want to install an older version.

* <b>Add-on Modules menu</b>: Return to the Foundry setup page, go into the 'Add-on Modules' menu, click 'Install Module', search for 'Material Plane' and the top-right, and press 'Install'
* <b>Add-on Modules menu - manifest</b>: Return to the Foundry setup page, go into the 'Add-on Modules' menu, click 'Install Module', at the bottom, in the 'Manifest URL' field, fill in `https://raw.githubusercontent.com/CDeenen/MaterialPlane_Foundry/master/module.json`, and press 'Install'
* <b>Manual</b>: Grab the latest release from <a href="https://github.com/CDeenen/MaterialPlane_Foundry/releases">here</a>, unzip 'MaterialPlane.zip', and move it into your Foundry modules folder

After installing the module, you need to enable it. Launch your world, in the 'Game Settings' sidebar tab, click 'Manage Modules', and enable 'Material Plane'.

## Module Settings
In the module settings, you can configure some module-specific settings. You can enter the module settings by clicking 'Configure Settings' in the 'Game Settings' sidebar tab, then click 'Module Settings' in the top right, and look for 'Material Plane'.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/ModuleSettings.jpg" align="right" height="500">

* <b>Download Utility</b>: Opens the Download Utility where you can check for updates for the sensor, bases, pen and module and download them
* <b>Movement Method</b>: Sets the token movement and vision method. 'Default' is the default Foundry behavior, where vision is updated after a token is dropped. 'Live' updates the vision while a token is moved (similar to the 'Token Drag Vision' setting in the core settings). 'Step-by-Step' updates the token location and vision whenever a token is dragged onto a new grid space. Information on how these movements affect performance can be found <a href="https://github.com/CDeenen/MaterialPlane/wiki/Improving-Performance#movement-method">here</a>
* <b>Deselect Token After Drop</b>: When a token is moved, Foundry will automatically select it. When you finish moving the token, it will automatically deselect it if this setting is enabled, otherwise it will stay selected
* <b>Draw Movement Marker</b>: Draws a square on the canvas while a token is being moved to indicate where the token will land when it is dropped. Valid grid spaces result in a green marker, invalid grid spaces (for example, due to wall collision) result in a red marker
* <b>Non-Owned Movement</b>: Allows Material Plane to move NPC tokens. Vision will not be shared with the players. This must be enabled if you want to use Material Plane for NPCs.
* <b>Hide Display Elements</b>: Enabling this will hide all the display elements in Foundry on the TV client. Pressing 'Ctrl' will unhide them
* <b>Pen Menu Size</b>: Sets the size of the pen menu. Unit is relative to the grid size
* <b>Target Name</b>: The name of the Foundry user that the TV client logs into. Material Plane is only active for that user
* <b>Connect to the Sensor</b>: Can be used to prevent the current client from trying to connect to the sensor
* <b>Sensor Module IP Address</b>: The IP address and port of the sensor. By default this is 'materialsensor.local:30000'. If you've changed either the sensor name or the websocket port (in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#network-tab">webserver</a>), you will need to change this accordingly ('[name].local:[websocket port]')
* <b>Use Material Server</b>: You can use <a href="https://github.com/CDeenen/MaterialServer">Material Server</a> (v1.0.3+) as a proxy in case your Foundry server is secured, or if you want to connect the sensor through USB
* <b>Material Server IP Address</b>: The IP Address and port of Material Server. By default this is 'localhost:3001', but can be configured. More info <a href="https://github.com/CDeenen/MaterialServer#connecting-to-foundry">here</a>

<BR CLEAR="right" />

## Sensor Configuration Screen
The sensor configuration screen is identical to the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-tracker-tab">IR Tracker Tab</a> on the webserver, except that the sensor configuration also has a button to perform a <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#sensor-calibration">calibration procedure</a>.<br>
<br>
You can access the screen from the 'Game Settings' sidebar tab.

## IR Base Setup
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/BaseSetup.png" align="right" width="500">
Each beta base sends out a unique ID when it is active. This ID allows Foundry to know exactly which base was moved, and can therefore be used to link a base to a token or actor. This can be configured in the IR base setup screen that can be found in the 'Game Settings' sidebar tab in Foundry.<br>
In the top right, you'll find the data of the most recent base and selected token. Activating a different base, or selecting a different token will update this data.<br>
At the bottom, you can perform the linking.<br>
You can link a base to a specific token on a specific scene, or to a specific actor (which will be active for all scenes).<br>
By pressing the '+' button, you can add a new rule. Each rule has the following settings:

* <b>Base Id</b>: The Id of the base that you want to link<br>
* <b>Token Name</b>: The name of the token that you want to link (only required if 'Link Actor' is not enabled)<br>
* <b>Token Scene</b>: The scene that you want this link to be active in (only required if 'Link Actor' is not enabled)<br>
* <b>Actor Name</b>: The name of the actor that you want to link (only required if 'Link Actor' is enabled)<br>
* <b>Link Actor</b>: Enabling this will link the actor, instead of the token. This makes the rule active for all scenes<br>
* <b>Id</b>: Pressing this button will take the most recently detected base Id, and fill this in<br>
* <b>Data</b>: Pressing this button will take the token data of the most recent selected token, and fill this in<br>
* <b>Delete</b>: Delete the rule<br>

Basic linking will follow these steps:
1. Activate the desired base
2. Select the desired token
3. Press the '+' button to add a new rule
4. Press the 'Id" and 'Data' button to fill in the base Id and token data
5. (Optional) enable 'Link Actor'

You can also manually enter all the data.
<BR CLEAR="right" />

## IR Remote Setup
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/RemoteSetup.png" align="right" width="500">
The Material Plane sensor is able to read IR codes sent by remote controls. In the 'IR Remote Setup' you can configure these codes to trigger macros. You could gather some old unused remotes and give them to your player so they have a way to interact with Foundry. For example, you could press the up button on a remote to trigger a macro that pans the canvas up, or you could use the 1 button to trigger an attack macro.<br>
<br>
IR remote controls use various protocols to communicate with their target devices. The sensor is able to read the following protocols:
* NEC
* Samsung
* LG
* LG32
Many other manufacturers also use these same protocols, so there is a good chance that your remote controls work.<br>
Please note that you are not able to send multiple IR codes at the same time, and you are not able to move bases or use the pen at the same time as a remote control.<br>
<br>
You can configure this in the IR remote setup screen that can be found in the 'Game Settings' sidebar tab in Foundry.<br>
In the top right, you'll find the data of the most recently sent IR code. Sending a new code will update this data.<br>
At the bottom, you can configure the codes.<br>
By pressing the '+' button, you can add a new rule. Each rule has the following settings:

* <b>Name</b>: Name or description of the rule<br>
* <b>Protocol</b>: The IR protocol of the code<br>
* <b>Code</b>: The IR code<br>
* <b>Macro</b>: The macro to execute<br>
* <b>Argument</b>: You can fill in arguments that work with [the Furnace](https://github.com/League-of-Foundry-Developers/fvtt-module-furnace) or [Advanced Macros](https://github.com/League-of-Foundry-Developers/fvtt-advanced-macros). Read the documentation on those modules for more information on how to use macro arguments<br>
* <b>Delay</b>: Remote controls can often send out codes in quick succession. You probably don't want the macro to trigger every time, so you can configure a delay. This delay is the minimum time (in ms) that has to pass between each macro execution. So if it's set to 1000ms, the macro will trigger at most once per second<br>
* <b>Copy</b>: Pressing this button will take the most recent protocol and code data, and fill this in<br>
* <b>Delete</b>: Delete the rule<br>

<BR CLEAR="right" />

# Usage


## Using Bases

### Mounting Minis
You probably are going to use the bases with minis on top. This section will discuss some mounting methods, and guidelines on how to align a mini on top of a base.

#### Mounting Methods
You have multiple options for mounting minis to a base. Since the base has a 10x10mm square magnet embedded in its top, you can use a magnet to hold the mini in place, but there are other options.

<b>Gluing a magnet to the bottom of the mini</b><br>
This is the preferred option. You can easily take the mini off the base, while the magnet is strong enough to hold everything together during play. You can use either a square (10x10x1mm or similar) or a circular magnet (10mmx1 dia or similar). The advantage of a square magnet is that you can be sure that the mini is correctly aligned, since rotation of the mini on the base is hindered (it can still rotate, but only onto 4 directions). Circular magnets allow more rotational freedom, but this can cause the mini or base to unintentionally rotate.<br>
When mounting a mini using magnets, first place the magnet on the base, then figure out how to align the mini, then place a drop of glue (super glue tends to work great) on top of the magnet, and hold down the mini until the glue is dry.<br>
<br>
<b>Gluing a ferromagnetic piece of metal to the bottom of the mini</b><br> 
This is similar to using magnets, but the force between the piece of metal and the magnet is a lot lower. It can be cheaper than magnets, some coins, like a €0.05 coin, work.<br>
For best results, follow the mounting steps in the previous paragraph<br>
<br>
<b>Use double sided tape to hold the mini in place</b><br>
Using double sided tape can hold the mini down. Depending on how strong the tape is, this is either permanent or semi-permanent. Using weaker tape will allow you to easily switch minis without having to glue anything to the mini, at a risk that the base detaches and falls.<br>
<br>
<b>Gluing the mini directly to the base</b><br>
This is a permanent solution that is generally not advisable. If you ever want to use a different mini, it will be hard to remove without destroying either the base or the mini, and you will not be able to charge the base when you use dock expansions.<br>
It is the most secure bond, but it is unnecessarily secure.<br>
<br>
<b>Place the mini on the base without any glue</b><br>
You don't have to use magnets, glue or tape. If you want, you can just place the mini on top of the base. However, moving minis around is going to be more difficult. You'll have to move them by grabbing the base, instead of the mini. This means that if there isn't a lot of space (for example, when the mini is surrounded by other minis), you'll have a hard time grabbing that mini without disturbing the others. There's also a greater chance that you obscure the IR LED with your hand (see the section on <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#moving-minis">moving minis</a>) or with the mini (see the next section).

#### Placement Guidelines
When mounting a mini, you have to remember 1 important thing: there needs to be line-of-sight between the IR LED and the sensor. There are multiple ways in which the placement of the mini can affect this. Take a look at the image below.<br>
<br>
The fighter on the left has a big axe that extends quite far. If positioned as shown in the top, the axe head will easily obscure the IR LED when held at certain angles. In this case, rotating the mini is all that is needed to prevent this.<br>
The monster in the middle has an oversized base. If aligned to the center of the base, the IR LED is completely covered by the mini's base. Move the mini a bit back to prevent this.<br>
The archer on the right has a square base, which partially covers the IR LED. Depending on the size of the mini's base, you can either move the mini back, or rotate it.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/BaseMount.jpg" align="left">
<BR CLEAR="left" />

### Moving Minis
To move tokens in Foundry, the base needs to be active. Activating the base is as simple as tilting it slightly. Similar to the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#placement-guidelines">mini placement guidelines</a>, the most important thing to remember is that there needs to be line-of-sight between the IR LED and the sensor.<br>

#### Base Angle
The base will activate a an angle of a few degrees in any direction (this angle can be configured in the firmware). When it is active, this is indicated by the red LED. While moving, you will have to keep the base at an angle bigger than this, but not too big. If the angle is too big, the sensor will have difficulty detecting the base, due to the emission angle of the IR LED.<br>
In general, the ideal angle is somewhere between 5 and 35 degrees. Don't worry too much about these numbers, play around with it, and you'll soon enough get a feel for the correct angle.<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/BaseMvmtAngle.jpg" align="left">
<BR CLEAR="left" />
Left: Base not angled, so it's not active. Center: Base angled far enough so the base is active, but not too far. Right: Base angled too far, making it difficult for the sensor to detect the IR LED.

#### Obscuring the IR LED
Depending on how you hold or angle the mini, it is possible to obscure the IR LED, see the image below.<br>
In the top-left situation, the hand completely blocks the line-of-sight between IR LED and sensor, so the sensor cannot detect movement. Note that this is a great way to place a base on the table, or remove a base from the table, without moving the token in Foundry. The bottom-left shows how you can move the mini by holding the base, without obscuring the LED.<br>
In the top-middle situation, the hand is angled too far forward, breaking line-of-sight. This is easily fixed by angling the hand backwards, as shown in the bottom-center image.<br>
In the top-right situation, the mini is angled to the side, in such a way that part of the mini (in this case the bow) partially obscures the IR LED. Angling sideways in this direction is often not a great idea, angling sideways in the other direction, as shown in the bottom-right image is fine.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/BaseMvmtObsc.jpg" align="left">
<BR CLEAR="left" />

#### Moving Unlinked Tokens
Unless set up otherwise (see below), a base is not linked to a token or actor. This means that it can be used to move any (player) token.<br>
When you move an unlined base around, a red dot appears on the screen directly under the base, this dot acts as a sort of cursor. If you move this cursor close to a token, that token will be selected, and you can then move that token. That token will keep moving along with that base until you drop it (place the base down, deactivating it).

#### Moving Linked Tokens
A base can be linked to a token or an actor. A linked base ensures that only a specific token or actor can be controlled with that base. When a token is linked, this is only the case on a specific scene (on other scenes it acts as an unlinked base). If, instead, an actor is linked, it applies on all scenes. Activating a linked base will select the linked token, and move it under the base if there is no wall blocking it.<br>
Linking a base will prevent you from accidentally grabbing the wrong token, and if you accidentally drop a token during movement, a linked token will automatically continue movement once the sensor detects the base again.<br>
While not required, it is advisable to do this for all player tokens.<br>
Bases can be linked to tokens and actors in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#ir-base-setup">IR Base Setup</a>.

#### Moving Multiple Tokens
The sensor is capable of detecting up to 16 bases at the same time, this means that, theoretically, it is possible to move 16 minis at the same time. This will, however, cause performance issues, because Foundry will have to update the lighting many minis.<br>
Due to the way the hardware functions, when you have enabled multiple bases, the sensor is no longer able to properly identify the ID of any of them. This means that when you are moving multiple minis, the base will act as an unlinked base.<br>
If possible, you should avoid moving multiple minis at the same time. If you do, try to keep the number of minis to a minimum. If you are noticing a performance loss, you could take a look at <a href="https://github.com/CDeenen/MaterialPlane/wiki/Improving-Performance">this</a> page.

#### Relevant Module Settings
The following <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">module settings</a> are relevant to token movement:

* <b>Movement Method</b>: Sets the token movement and vision method. 'Default' is the default Foundry behavior, where vision is updated after a token is dropped. 'Live' updates the vision while a token is moved (similar to the 'Token Drag Vision' setting in the core settings). 'Step-by-Step' updates the token location and vision whenever a token is dragged onto a new grid space. Information on how these movements affect performance can be found <a href="https://github.com/CDeenen/MaterialPlane/wiki/Improving-Performance#movement-method">here</a>
* <b>Deselect Token After Drop</b>: When a token is moved, Foundry will automatically select it. When you finish moving the token, it will automatically deselect it if this setting is enabled, otherwise it will stay selected
* <b>Draw Movement Marker</b>: Draws a square on the canvas while a token is being moved to indicate where the token will land when it is dropped. Valid grid spaces result in a green marker, invalid grid spaces (for example, due to wall collision) result in a red marker
* <b>Non-Owned Movement</b>: Allows Material Plane to move NPC tokens. Vision will not be shared with the players. This must be enabled if you want to use Material Plane for NPCs.

## Using the Pen
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/PenSwitches.jpg" align="right" height="500">

The pen is a multi-purpose tool, that can be used similar to a mouse.<br>
The top side of the pen can be identified by the screws and LED holes, as shown in the image, where the front of the pen is the side with sharpened tip (top in the image). When the pen is switched on (by sliding the power switch towards the front), and held top side up, the pen is active. In this state, its front IR LED is on, drawing a cursor in Foundry. You can easily deactivate the pen (putting it in stand-by mode) by placing it top side down. You can identify an active pen by the red indicator LED.<br>
The pen has 3 push switches, labeled front-right, front-left and center-left. These switches have context specific functions, as discussed below.<br>
<br>
In this section, right-clicking refers to pressing the front-right switch, left-clicking refers to pressing the front-left switch, and center-clicking refers to pressing the center-left switch.<br>
<br>
<b>Please note that you cannot move a base, and use the pen at the same time. Having the pen active, while moving bases can give undesired results. Always deactivate the pen when not in use.</b>
<BR CLEAR="right" />

### Holding the Pen
When using the pen, you need to make sure you hold it correctly. Similar to the bases, you need to ensure line-of-sight between the IR LEDs and the sensor. Only when the center-left switch is pressed, will the rear IR LED be active, so during normal use, you can cover that LED.<br>
You can hold the pen either by placing your hand over the pen (left image) or similar to a normal pen (center image). I personally prefer the former, because it allows you to keep the pen close to the TV, without angling the pen too much (as shown in the right image). Angling the pen too much will prevent the sensor from sensing the IR LED properly.<br>
Holding it similar to a normal pen does make it easier to press the center-left switch, without having to reposition the pen, see below.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Pen_Holding.jpg" align="left" height="350">
<BR CLEAR="left" />

When pressing the center-left switch, both IR LEDs will be enabled. This allows the sensor to detect the rotation of the pen. Because both IR LEDs need to be detected by the sensor, you need to make sure that you do not cover the IR LEDs with your hand, see the image below.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/Pen_CenterSw.jpg" align="left" height="350">
<BR CLEAR="left" />

### Pen Menu

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/PenMenu.png" align="right" height="350">

Using the pen menu, you can set the function of the pen. You can open or close the menu by pressing both the front right and left switches at the same time. The menu will be placed centered on the pen's cursor. You can move the menu around by placing the cursor in the center of the menu, and dragging it by holding the front-right switch.<br>
<br>
The pen mode can be selected by right-clicking one of the sections that surround the center icon. When you do that, the mode's icon will be displayed next to the pen's cursor, so you know what mode the pen is in, even when you close the menu.<br>
<br>
The pen has the following modes:

* <b>General Control</b>: Performs functions similar to the mouse. Can be used for example to open/close doors, navigate menus, and click control buttons
* <b>Token Control</b>: Move tokens
* <b>Measurement Tool</b>: Perform measurements
* <b>Targeting</b>: Target/untarget Tokens
* <b>Drawing Control</b>: Place drawings, move drawings around, and delete drawings
* <b>Template Control</b>: Place templates, move templates around, and delete templates

Both the drawing and template modes will expand the menu with a second ring of controls. These are mostly self explanatory (see the images below).<br>
A note on the color selection in the drawing mode: All the colors in the top-left quadrant are to set the infill color, while the colors in the bottom-left quadrant set the stroke color. A small bucket (infill) or brush (stroke) icon indicate the currently selected colors.

<BR CLEAR="right" />

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/PenMenu_Drawing.png" align="left" height="350">
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Beta%20Hardware/Guide/PenMenu_Template.png" align="center" height="350">

<BR CLEAR="left" />

### Switch Functions
The table below gives an overview of what the various switches do in each mode:

| Mode             | Sub-Mode                        | Front-Right Switch               | Front-Left Switch   | Center-Left Switch     |
| ---------------- | ------------------------------- | -------------------------------- | ------------------- | ---------------------- |
| General Control  | -                               | Simulates left-mouse click       | -                   | -                      |
| Token Control    | -                               | Select & move token              | Deselect token      | Select, move & rotate token |
| Measurement Tool | -                               | Draw new measurement segment     | Undo last segment   | -                      |
| Targeting        | -                               | (Un)target token                 | -                   | -                      |
| Drawing Control  | Select/Edit                     | Select drawing                   | Move drawing        | Move & rotate drawing  |
|                  | Draw Rectangle/Circle/Freehand  | Place drawing                    | Move drawing        | Move & rotate drawing  |
|                  | Draw Polygon                    | Place new segment                | Stop drawing        | Move & rotate drawing  |
|                  | Delete                          | Delete Drawing                   | -                   | -                      |
| Template Control | Select/Edit                     | Change template size/orientation | Move template       | Move & rotate template |
|                  | Place Template                  | Place template                   | Move template       | Move & rotate template |
|                  | Delete                          | Delete Template                  | -                   | -                      |

When interacting with drawings or templates, you must position the cursor on or near the origin point of the drawing/template.<br>
After selecting a drawing, you can change the infill or stroke color by right-clicking a new color in the menu.

# Alternative Connection Methods

## Connecting Through Material Server
<b>The current release of Material Server is not functional with Material Plane. Contact me for a pre-release version.</b><br>
<br>
<b>Please note that Material Server will get an update with GUI soon, which will make setup easier</b><br>
<br>
Most users will not need to use Material Server, however, using Material Server can be useful in the following situations:

* <b>Your Foundry server is secure (uses SSL)</b>: For security reasons, a secure Foundry server will not allow you to connect to the sensor. Material Server can act as a proxy, bypassing this restriction
* <b>You want to connect to the sensor through USB</b>: If, for whatever reason, you can't or don't want to connect to the sensor through WiFi, you can use Material Server to connect to the sensor through USB

You will have to run Material Server on each computer that runs a Foundry instance that connects to the sensor. This is the GM and target (TV) instance. Note that the GM does not have to connect to the sensor for Material Plane to function, but if it does, it will allow the GM to configure the sensor.<br>
If you use Material Server, and both the GM and target (TV) client are running on the same computer, you cannot have both the GM and target client connecting to the sensor. You have to disable 'Enable Module' in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">module settings</a>.<br>
<br>
You can get Material Server from the <a href="https://github.com/CDeenen/MaterialServer/releases/latest">Material Server Github repository</a>.<br>
Documentation on how to install and run it can be found in the <a href="https://github.com/CDeenen/MaterialServer/blob/master/README.md">readme</a>.

### WiFi Connection
Configuring Material Plane to use Material Server is quite easy. You have to go into the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">module settings</a> and check the 'Use Material Server' checkbox. In 99% of cases, you will not have to change the 'Material Server IP Address'. Make sure 'Sensor Module IP Address' is set correctly. All other settings can be left unchanged.<br>
<br>
When Material Plane successfully connects to Material Server, a notification will appear in Foundry: `Material Plane: Connected to Material Server: [address]:[port]`<br>
If the connection to the sensor is successful, another notification will appear: `Material Plane: Connected to Material Sensor through Material Server: [address]:[port]`<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/MS_Conn_Notification.jpg" align="left" >
<BR CLEAR="left" />

Similarly, in the Material Server window, `Foundry VTT - MP connected` will be printed if the module successfully connected to Material Server. Material Server will then start a websocket client to connect to the sensor: `Starting Material Plane websocket client on [address]:[port]`, and if that connection is successful, it will print `Material Plane Sensor: Websocket connected`.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/MS_Conn.jpg" align="left" >
<BR CLEAR="left" />

### USB Connection
It is possible to connect to the sensor through the USB port, bypassing WiFi.<br>
You have to go into the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">module settings</a> and check the 'Use Material Server' checkbox. In 99% of cases, you will not have to change the 'Material Server IP Address'. All other settings can be left unchanged.<br>
<br>
When starting Material Server, you will have to pass the COM port as an argument. Finding the correct COM port is possible, for example, using the Arduino application. Start the application with the USB cable disconnected, press 'Tools' and take note of what ports are currently available (if any). Then connect the USB cable, press 'Tools' again, and see which port just appeared. Take note of it (for example: COM15).<br>
The argument you need to pass to Material Server will be the COM port, so `COM##`, where ## is the number.<br>
Instructions on how to pass an argument, take a look at <a href="https://github.com/CDeenen/MaterialServer/blob/master/README.md#changing-the-port-and-enabling-debugging">these</a> instructions.<br>
<br>
For example, on Windows, you could open the command prompt, drag 'MaterialServer-win.exe' onto the command prompt, type a 'space' and then type the argument: `[path-to-material-server]\MaterialServer-win.exe COM15`. After pressing 'enter', Material Server will start.<br>

When Material Plane successfully connects to Material Server, a notification will appear in Foundry: `Material Plane: Connected to Material Server: [address]:[port]`<br>
If the connection to the sensor is successful, another notification will appear: `Material Plane: Connected to Material Sensor through Material Server: COM##`<br>

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/MS_Conn_USB_Notification.jpg" align="left" >
<BR CLEAR="left" />

In the command prompt/Material Server window you'll notice that it prints the line `Enabling serial communication on COM port ##`. If the connection is successful, it will print `Material Sensor serial port open`, and if Material Server is successfully connected to Foundry, it will print `Foundry VTT - MP connected`.

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/MS_Conn_USB.jpg" align="left" >
<BR CLEAR="left" />

## Using the Sensor as WiFi Access Point
<b>While this is technically possible, at this point in time I cannot promise that performance will be good.</b>

When the sensor is not connected to any access point, of when you have <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#network-tab">configured</a> it to do so, the sensor will start its own access point. The main purpose for this is to make the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#initial-sensor-setup">initial setup</a> easier, however, you could make use of this as a normal WiFi access point (without internet).<br>
Multiple computers could connect to that access point, and a Foundry server can be run from one of those computers and the other computers can then connect to it.<br>
<br>
If you do this, you will have to set the 'Sensor Module IP Address' in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Beta-Hardware-Guide#module-settings">module settings</a> to `192.168.4.1:3000`.

# Misc

## Using a Lens

# Troubleshooting Guide

# FAQ