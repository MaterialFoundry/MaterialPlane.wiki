# This is still a work in progress!

# Introduction
This guide will go through all the required steps for setting up and using the beta Material Plane hardware. 

# Contents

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
<br>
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

## Charging the Pen
The pen has a charging location on the right side of the dock. You'll notice that there is a slight extrusion with 3 spring terminals, that mate with contacts on the bottom of the pen (the side without screws). To charge the pen, place it so the contacts align. If done properly, the pen should be centered on the right side of the base, with 2 push buttons visible on the top of the base (the bottom has a push button and slide switch). Magnets should hold the pen in place.<br>
<b>There is a possibility to connect the pen wrong, doing this might damage the pen, the dock, or both. The correct placement should be obvious, but please pay attention.</b><br>
<br>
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

# Firmware Update
The bases, pen and sensor all use firmware that might need to be updated. Please follow the instruction below to do this.

## Initial Setup
Before you can update the firmware, you'll need to properly set up your computer:
1. Download 