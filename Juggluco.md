## Navigation Path to This Source
3-dot menu > Sources > Local applications > Juggluco

[<img src="https://github.com/pachi81/GlucoDataHandler/blob/master/images/playstore/phone_source_local.png" width="150">](https://github.com/pachi81/GlucoDataHandler/blob/master/images/playstore/phone_source_local.png)

## Connect Sensor to Juggluco
To connect your sensor to Juggluco, please check out [wiki](https://github.com/j-kaltes/Juggluco/wiki/Sensors) or [user manual](https://www.juggluco.nl/Juggluco/sensors/) of Juggluco.

[Video Tutorial](https://youtu.be/evS5rXDiciY?si=DTxlGYhYm-nNboHl) for connecting Freestyle Libre to Juggluco.

## Connect Juggluco to GDH

### To receive values from Juggluco:
* open Juggluco
* go to `Settings`
* open `Exchange data`
* enable `Glucodata broadcast`
* enable `de.michelinside.glucodatahandler` (or `de.michelinside.glucodataauto` for [GlucoDataAuto](https://github.com/pachi81/GlucoDataAuto/blob/main/README.md))

<img src='https://github.com/pachi81/GlucoDataHandler/blob/master/images/broadcast.png' width=700>

### To enable webserver in Juggluco:
To get extended information, like sensor age, missed data and IOB, you can enable webserver support in Juggluco and GDH:
* open Juggluco
* go to `Settings`
* open `Exchange data`
* open `Web server`
* Enable `Active`
* do NOT set `api_secret` and `Use SSL`!
* optional: enable `Local only`

### To receive IOB from Juggluco:
* enable [webserver in Juggluco](#to-enable-webserver-in-juggluco)
* open Juggluco
* go to `Settings`
* open `Display`
* enable `IOB`

Afterwards you can enable these settings for local source Juggluco in GDH.