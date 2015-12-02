## Table of Contents

* [Introduction](#introduction)
* [Binding Configuration](#binding-configuration)
* [Item configuration](#item-configuration)
* [Known Working Hardware](#known-working-hardware)

## Introduction

[Chamberlain MyQ](http://www.chamberlain.com/smartphone-control-products/myq-smartphone-control) system allows you to connect your garage door to the internet to be controlled from anywhere using your smartphone. Using this API, The Chamberlain MyQ Binding can get the status of your garage door opener and send commands to open or close it.


## Binding Configuration

The Chamberlain MyQ Binding only requires your Chamberlain MyQ Username and Password

Edit the file `openhab.cfg` located in `${openhab_home}/configurations/`.  Paste your username and password into your `openhab.cfg` file like so:

    ############################## myq binding ########################################
    #
    # Data refresh interval in ms (optional, defaults to 60000)
    # myq:refresh=60000

    # Show Device Data(i.e deviceID) in Log File
    # myq:logdevicedata=true

    # Chamberlain MyQ Username and Password
    # myq:username=
    # myq:password=

An optional _refresh interval_ setting may also be specified, via the `myq:refresh` parameter, and defaults to a polling rate of one call per every 60000ms (one minute).


## Item configuration

Three Item Types are supported with this binding. Contact type will display if you garage door is open or closed. String type will display the state from the MYQ API "Open|Closed|Opening|Closing|Partially Open/Closed". Switch type will will open or close the garage door when the "ON" state is set by the switch. This function is meant to mimic a push button switch.

```
Contact GarageDoor         "Garage Door [MAP(en.map):%s]" <contact>{ myq="1810905" } 
String  GarageDoorStatus   "Garage Door Status [%s]"               { myq="1810905" } 
Switch  GarageDoorOpener   "Garage Door Open"                      { myq="1810905", autoupdate="false"}
```
The DeviceID is needed to config the items and the only way to get your garage door DeviceID is to watch the openHAB log messages on startup. You should see a list of all the found DeviceID's. If you have multiple garage door openers, all of their DeviceID's should show up in the log. The DeviceID is the value needed for the item configuration.

```
2015-11-08 00:09:04.667 [INFO ] [.b.myq.internal.GarageDoorData] - Chamberlain MyQ Devices:
2015-11-08 00:09:04.669 [INFO ] [.b.myq.internal.GarageDoorData] - DeviceID: 1810905 DeviceName: CG0810243E7F DeviceType: GarageDoorOpener Doorstate : 2
```

Once you determine the garage door DeviceID you can disable the logging by changing: 
```
myq:logdevicedata=false
```

## Known Working Hardware

<table>
  <tr><td>Model: HD950WF</td><td>Chamberlain 1.25 hps Wi-Fi Garage Door Opener</td></tr>
  <tr><td>Model: WD850KEVG</td><td>Chamberlain 1 hps Garage Door Opener with MyQ Internet Gateway</td></tr>
  <tr><td>Model: WD832KEV</td><td>Chamberlain 1/2 hps MyQ Garage Door Opener</td></tr>
</table>