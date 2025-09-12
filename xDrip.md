[xDrip+](https://navid200.github.io/xDrip/) provides three options to connect to GDH. The first two also supports IoB values from xDrip+.

## Broadcast Service API
If you are using xDrip+ to receive glucose values, open xDrip+, go to setting and select Inter-app settings

* Enable "Broadcast Service API"

<img src='https://github.com/pachi81/GlucoDataHandler/blob/master/images/xdrip_broadcast_api.jpg' height=340>

## Webservice
Go to setting and select Inter-app settings
* Enable "Open Web Service"

## Local Broadcast
Go to setting and select Inter-app settings
* Enable "Broadcast locally"
* Enable "Compatible Broadcast"
* Check "Identify receiver" to be empty or if an entry already exists, then add `de.michelinside.glucodatahandler` (or `de.michelinside.glucodataauto` for [GlucoDataAuto](https://github.com/pachi81/GlucoDataAuto/blob/main/README.md)) separated by a space
* set \"Noise Blocking\" to \"Send even Extremely noisy signals\"
  
<img src='https://github.com/pachi81/GlucoDataHandler/blob/master/images/xDrip_InterAppSettings.png' height=340> <img src='https://github.com/pachi81/GlucoDataHandler/blob/master/images/xDrip+_noise_blocking.jpg' height=340>