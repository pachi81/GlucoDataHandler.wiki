## ⚠️ Important note regarding LibreLinkUp ⚠️
Abbott has released version 5, which uses a new, encrypted interface.

If Abbott shuts down the previous interface, communication with GDH (and other third-party apps) will likely be interrupted.

Currently, there is no technical solution to bypass this new encryption.

Even if future technical workarounds were discovered, their use may be restricted by the applicable terms of service or other legal and contractual limitations imposed by the service provider.

Questions regarding the future support of essential features like smartwatch integration can only be answered directly by Abbott support.



## Navigation Path to This Source
3-dot menu > Sources > Cloud Services > LibreLinkUp

[<img src="https://github.com/pachi81/GlucoDataHandler/blob/master/images/playstore/phone_source_cloud.png" width="150">](https://raw.githubusercontent.com/pachi81/GlucoDataHandler/master/images/playstore/phone_source_cloud.png)

## How to

The FreeStyle Libre App shares its data using LibreLinkUp:

[Video Tutorial](https://youtu.be/YRs9nY4DgnA?si=v108UhnBNfQSeK2I)

To set up LibreLink as follower, you need the account data from LibreLinkUp.
If you have not set up your LibreLinkUp account yet, follow this [instruction](https://librelinkup.com/articles/getting-started).

Here is a quick summary of the steps to do:
* open your FreeStyle Libre App and select in the menu `Share` or `Connected Apps`
* activate LibreLinkUp connection
* install LibreLinkUp from [PlayStore](https://play.google.com/store/apps/details?id=org.nativescript.LibreLinkUp)
* setup your account and wait for the invitation
* after accept the invitation you do not need the LibreLinkUp App "anymore" and it is very important to stop or uninstall the LibreLinkUp app!!!
* now you can add your LibreLinkUp account to GlucoDataHandler and activate this source

## IMPORTANT

The Abbott software causes a lot of troubles, GDH is not responsible for!

For example, if there are no values in regular interval, the Libre apps stops uploading it every minute. The only solution is to re-install the Libre app (not GDH!).

Another problem is, if you are using multiple apps to get data from the Abbott servers (like using LibreLinkUp app and GDH app), GDH sometimes receives errors like 429 (too many requests). It seems Abbott limit the requests to their servers. So it is very important to use only GDH to retrieve the data from their servers.

### Recommendation:
Use [Juggluco](../Juggluco) instead, which is more stable, have less battery usage and provide data for GDH offline!