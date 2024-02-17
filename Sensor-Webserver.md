# This wiki is deprecated, new documentation [here](https://materialfoundry.github.io/MaterialPlane/).

The Material Plane sensor hosts its own webserver through which you can configure the sensor.

## Accessing the Webserver
The sensor webserver can be accessed through `http://[name].local` ([http://materialsensor.local](http://materialsensor.local) by default) when the sensor is either connected to the same WiFi network as your computer, or when your computer connects to the network created by the sensor (see <a href="https://github.com/CDeenen/MaterialPlane/wiki/Initial-Sensor-Setup">Initial Sensor Setup</a>). `name` refers to the sensor name, which can be configured in the [Network tab](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver/#network-tab).<br>
Alternatively, if you know the IP address of the sensor, you can access the webserver through `http://[IP]`. For example, if the IP address is 192.168.1.168, this would be [http://192.168.1.168](http://192.168.1.168).<br>
Connecting to the webserver through USB is not possible.<br>
<br>
<b>Please note:</b> Most browsers will automatically try to connect to a webserver using `https`, this will not work. Therefore you will need to add `http://` before the rest of the link.

## Usage
The webserver can be used to configure all the sensor settings, and it can be used to check the status of various things, such as the battery or the WiFi connection.<br>
<br>
There are 3 tabs:
* <b>[Status](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver/#status-tab)</b>: Gives an overview of the current status of the sensor
* <b>[Network](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver/#network-tab)</b>: Network configuration of the sensor
* <b>[IR Tracker](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Webserver/#ir-tracker-tab)</b>: IR tracking configuration

### Status Tab

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Sensor/Webserver/Status.png?raw=true" HSPACE="5" align="right" width="400">

The first tab gives some information on the status of the sensor and the battery. Under the 'Status' section, you can double check that you've configured the firmware for the correct hardware (Beta), and what version of the firmware and webserver the sensor is running.

<b>Status</b>
* <b>Hardware Version</b>: Displays the hardware version
* <b>Firmware Version</b>: Displays the current firmware version
* <b>Webserver Version</b>: Displays the current webserver version
* <b>Debug Enable</b>: Can enable debugging over the USB port, should be off during normal operation
* <b>Serial Output</b>: Enables the sensor to communicate over the USB port (more info [here](https://github.com/CDeenen/MaterialPlane/wiki/Altenative-Sensor-Connection-Methods))

<b>Battery</b>
* <b>Charging State</b>: Indicates the charging state of the battery
* <b>USB Connected</b>: Indicates whether the USB cable is connected
* <b>Voltage</b>: Gives the battery voltage
* <b>Percentage</b>: Gives the approximate battery life in percent

<b>Update</b><br>
* <b>Update</b>: Here you can perform Over The Air updates. More info [here](https://github.com/CDeenen/MaterialPlane/wiki/Sensor-Firmware-Update#over-the-air-updates).
<br>

* <b>Reset Settings to Default Values</b>: Resets all the sensor settings (including WiFi configuration) to their defaults
* <b>Restart Sensor</b>: Restarts the sensor

<BR CLEAR="right" />

### Network Tab

<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Sensor/Webserver/Network.jpg?raw=true" HSPACE="5" align="right" width="400">

The next tab is the ‘Network’ tab, which will be used to connect to your WiFi router and configure some network related settings.<br>
At the top you’ll find some Status information. Connecting to a WiFi network is discussed in the <a href="https://github.com/CDeenen/MaterialPlane/wiki/Initial-Sensor-Setup">Initial Sensor Setup</a>.<br>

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
<img src="https://github.com/CDeenen/MaterialPlane/blob/master/Img/Sensor/Webserver/IRtracker.jpg?raw=true" HSPACE="5" align="right" width="400">

In the IR tracker tab, you can configure the settings of the IR tracking sensor. Everything in this tab is also accessible from the module configuration, more information [here](https://github.com/CDeenen/MaterialPlane/wiki/Module-Configuration#sensor).