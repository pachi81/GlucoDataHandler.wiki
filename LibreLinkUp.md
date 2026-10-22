## ⚠️ Important note regarding LibreLinkUp ⚠️
Abbott has released version 5, which uses a new, encrypted interface.

If Abbott shuts down the previous interface, communication with GDH (and other third-party apps) will likely be interrupted.

Currently, there is no technical solution to bypass this new encryption.

Even if future technical workarounds were discovered, their use may be restricted by the applicable terms of service or other legal and contractual limitations imposed by the service provider.

Questions regarding the future support of essential features like smartwatch integration can only be answered directly by Abbott support.

#### Status
<a id="librelinkup-state"></a>
> [!NOTE]
> 🟢 **Current Status:** Everything is up and running. The legacy interface remains active.
> 
> 🔍 **Troubleshooting:** If you experience any issues, please refer to the [Troubleshooting](#troubleshooting) section further down on this page.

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

## Troubleshooting

The Abbott software can cause various issues that are beyond GDH's control.

### GDH receives new values only every 10–15 minutes

If no glucose values are received for an extended period, the Libre app may stop uploading data every minute. As a result, GDH will receive new values only every 10–15 minutes.

The only known solution is to reinstall the Libre app (not GDH!).

### Login errors (Error 429 or Error 2)

If multiple apps access the Abbott servers at the same time (for example, the LibreLinkUp app and GDH), Abbott may reject requests.

This can result in:
- **Error 429** ("Too Many Requests")
- **Error 2** (authentication failed, even though the username and password are correct)

Abbott appears to limit requests or invalidate login attempts when multiple applications use the same account simultaneously.

To avoid these issues, it is strongly recommended to use only GDH to access the Abbott servers. Avoid running the LibreLinkUp app or other third-party apps that use the same account at the same time.

### Recommendation:
Use [Juggluco](../Juggluco) instead, which is more stable, have less battery usage and provide data for GDH offline!