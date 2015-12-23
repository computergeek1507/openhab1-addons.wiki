## Table of Contents

* [Introduction](#introduction)
* [Binding Configuration](#binding-configuration)
* [Item configuration](#item-configuration)
* [Working Hardware](#working-hardware)

## Introduction

[Wink API](http://docs.wink.apiary.io/#) allows you to control you wink devices from the internet. Using this API, The Wink Binding can get the status of your lights and send commands to turn them on or off.

## Binding Configuration

The Wink Binding only requires your Wink Username and Password. NOTE: Error check is limited at this point, so please verify your username and password are correct as the binding could lock out your account if they are incorrect.

Edit the file `openhab.cfg` located in `${openhab_home}/configurations/`.  Paste your username and password into your `openhab.cfg` file like so:

    ############################## Wink Binding ##############################
    #
    # Data refresh interval in ms (optional, defaults to 60000)
    # wink:refresh=60000

    # Timeout for HTTP requests (optional, defaults to 5000)
    # wink:timeout=5000

    # Wink Username and Password
    # wink:username=
    # wink:password=

Optional settings refresh interval, HTTP request timeout, and Application ID may also be specified. Refresh interval can be changed via the `refresh` parameter, and defaults to a polling rate of one call per every 60000ms (one minute). HTTP request timeout (`timeout`) defaults to 5000ms or 5 seconds.

## Item configuration

Light bulbs and binary switches are the only device types I have debugged. I have added support for locks but I have not debugged it because I do not own one. I have a GE Link Light Bulb and GE Tapt Smart Wall Switch that I know work and I will add more once I get my hands on more compatible devices. The Item configuration requires two parameters. The first parameter is the device name that you set up in the wink app. The second is the attribute from the API you want to control/monitor.

items example:
```
Switch  TaptPowered          "Tapt Powered"          { wink="Switch:powered"    }
Switch  TaptConnection       "Tapt Connection"       { wink="Switch:connection" }
Dimmer  GEBulbBrightness     "GE Bulb Brightness"    { wink="GE Link Bulb:brightness" }
Switch  GEBulbPowered        "GE Bulb Powered"       { wink="GE Link Bulb:powered"    }
Switch  GEBulbConnection     "GE Bulb Connection"    { wink="GE Link Bulb:connection" }
```
The Lock device attributes supported are :`connection`, `locked`, `vacation_mode`, `auto_lock_enabled`, and `beeper_enabled`. I have not tried them out so they may not work.

## Working Hardware

<table>
  <tr><td>GE Link Light Bulb</td></tr>
  <tr><td>GE Tapt Smart Wall Switch</td></tr>
</table>