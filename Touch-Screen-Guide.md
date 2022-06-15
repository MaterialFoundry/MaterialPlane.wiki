<b>This guide is a work in progress</b><br>
<br>

<b>Touch screen support is still experimental. There might be issues with either the module, or due to hardware limitations. Right now I cannot recommend that anyone buys a touch capable screen or IR touch frame for Material Plane.</b><br>

# Requirements
* A screen with capacitive touch capabilities or a normal TV with IR touch frame
* IR touch frame: it needs to be calibrated properly. Follow the instructions of the manufacturer
* Compatible minis: See below

## Compatible Minis
### IR Touch Frames
Touch frames work by sending a beam of IR light across the surface of the TV. If this light is interrupted, the location is calculated and is sent to the module. There are 2 challenges related to this:
* The IR beam is located slightly above the surface of the TV (probably a few millimeters)
* Small objects might not be detected
This means that the touch frame might have trouble detecting certain minis. If the base of the mini is thin, it's possible that the IR beam is at the height of the legs of that mini, which might be undetectable.<br>
The easiest way to solve this, would be to increase the height of the base, by, for example, glueing some object to the bottom of the base.

### Capacitive Screen
In simple terms, a capacitive screen works by sensing a change in capacitance caused by touch. For this to function for minis (or other objects), the mini must be conductive, or at least, there must be a conductive path from your finger to the touch screen. Below are 2 methods to achieve this.<br>
<br>
<b>Copper Tape</b><br>
Buy copper (or other conductive) tape, cut of a piece (try around 3 or 4 cm), and place it on the bottom of the base in such a way that a part of the tape extends past the base. Fold the extending part up (towards the top of the mini). Optionally, you can fold the extending part of the tape double, so it sticks to itself, and not to the mini (or to your finger). When you want to move the mini, you will have to continuously touch the copper tape.<br>
<br>
<b>Conductive Paint</b><br>
I can't promise that this will work, but you can buy (transparent) conductive paint. Spray this across the whole mini, including the bottom of the base. You might need multiple coats to achieve a low enough resistance.

# Limitations
There are some limitations related to using a touch screen:

## IR Touch Frame
* During movement, the mini must always stay in contact (or very close to) the TV, otherwise the touch frame cannot detect it.<br>
* There is a limited amount of touch points, usually 10. This means that you are not able to place more than that number of minis on the TV. For big parties or big battles, this might mean that you can only place minis for the PCs, and not for NPCs.<br>
* Touch points are not completely independent. This means that if you move a mini at one point, it might interfere with the detected location of another mini (this is mostly solved through software).<br>
* Because of the way the touch frame works, one mini can cast a 'shade' over other minis, meaning that the minis in the shade cannot be detected. It is currently not clear how big of an issue this is, and will probably only be relevant if there are a lot of minis close to each other.<br>

## Capacitive Screen
* During movement, the mini must always stay in contact the TV, otherwise the screen cannot detect it.<br>
* There is a limited amount of touch points, usually 10. This does not limit the amount of minis you can have on the TV, but it does limit the amount of minis you can move at the same time. Since it's not common to move that many minis at the same time, this probably isn't a big problem.

# Module Configuration
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Module/Config_General_Touch.jpg?raw=true" align="right" width="500">
The configuration for Material Plane is done through the configuration menu. This menu can be accessed in the 'Game Settings' sidebar tab.<br>
The first thing you should do, is set 'Device' to 'Touch Screen'. This will configure the configuration menu to only display settings relevant to touch screens.<br>
<br>
There are 2 tabs:
* <b>General:</b> General settings for the module<br>
* <b>Touch:</b> Settings related to the touch screen<br>
<BR CLEAR="right" />