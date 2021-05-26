Currently new hardware for Material Plane is being developed. The plan is to release this as pre-built kits, possibly using Kickstarter.<br>
This page will give a quick overview of the current state.

# Current State as of May 2021
I have gone through multiple prototypes, getting closer to a final version.<br>
<br>
You can find a quick demonstration of the current hardware [here](https://www.youtube.com/watch?v=K3RhkTjiXv4).

## The new hardware
The new hardware has some clear advantages over the old (currently available) hardware.

### Sensor Module
The new sensor module uses a better tracking sensor. It has a higher resolution, it has much more configuration options to filter out noise and find the perfect brightness setting, it can track up to 16 points instead of 4 (although your computer will probably not be able to handle moving that many tokens at the same time).<br>
Using a remote control sensor, together with the new bases the sensor module can identify the base (each base has its own identification number), allowing you to link a base to a specific actor/token. This makes the system more reliable, since it no longer relies on the detected position to figure out which token is closest to the base.<br>
Using this identification, the new sensor module can also identify special tools, such as a (not yet developed) pen that could be used to interact with Foundry, for example to select things, open doors, draw on the canvas, etc. It will basically turn your TV into a digital whiteboard. This could technically be done with the old hardware, but it wouldn't be as seamless, since it'd require you to manually toggle 'pen mode' on or off through a mouse click or keyboard shortcut.<br>
<br>
<b>Current revision</b><br>
![PCBs](https://raw.githubusercontent.com/CDeenen/MaterialPlane/master/Module/img/SensorBaseAndDock.jpg)

### IR Bases
The new bases use an accelerometer to enable the base, instead of a button. So it detects acceleration, either in the form of movement or by angling the base (measuring gravitational acceleration). This makes it much easier to move the base when its surrounded by other minis, and allows you to pick up a base by grabbing the mini (if you've glued them together, or if you use magnets to hold them together) which automatically activates the base.<br>
The new bases are powered using rechargeable batteries, so you don't need to have a stack of batteries at hand (on the other hand, this means that you have to remember to recharge the bases before the gaming session). They can be charged on a charging dock (see below).<br>
The bases have magnets in them in order to mount minis. If you glue a small magnet to the bottom of a mini it's strong enough to pick up the base by grabbing the mini. There's additional magnets in the bottom to hold the base onto the charging dock.<br>
<br>
<b>Current IR bases</b><br>
![bases](https://raw.githubusercontent.com/CDeenen/MaterialPlane/master/Module/img/Base.jpg)

### Charging Dock
I'm also working on a charging dock. Currently it can charge 4 bases at the same time, powered through a usb-c port. Additionally, it will be able to program the bases so the firmware can be updated.<br>
The bases will connect to the dock through spring terminals, and will be held down using magnets.<br>
<br>

## The Module and Current Hardware
Due to my focus on developing new hardware, I have unfortunately neglected support for the old hardware and the module itself.<br>
Since I'm getting closer to releasing the new hardware, I've spent more time improving the module, and I'll be releasing a new version soon. I will also implement all (applicable) improvements of the new sensor module firmware in the old hardware. Not only is this necessary in order for the old hardware to be compatible with the new module release, but there's also a lot of improvements, especially with regards to setting up the system and handling the token movement that can easily be applied to the old hardware, greatly improving the user experience.<br>
I expect that I'll be able to release new version of the module and the Arduino firmware in a few weeks.
