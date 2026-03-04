If the app provides a statusbar notification showing the value, GDH may can read the value from the notification.

### Configuration:
* open GlucoDataHandler
* open 3 dot menu and select "Sources"
* open "Notification Reader (Beta)"
* open "Read glucose value"
* select the "Application" showing the glucose value in the statusbar notification
* go back and enable notification reader
* grant permission to GlucoDataHandler to read notifications
* optional: if you have a notification showing IOB and/or COB value, you can also select this application in "Read IOB/COB value"


In case of problems or the notification reader does not work as expected, please contact me: [GlucoDataHandler@michel-inside.de](mailto:GlucoDataHandler@michel-inside.de)

## Medtronic notification
For Medtronic notifications a workaround is needed (until the next version):
 
* open "Read glucose value"
* select Regex-Filter
* replace current value with this one:

```
(?:^|\s)(\d*\.?\d+)(?=\s|\p{S}|$) (mg|mmol)
```

* go back
* open "Read IOB/COB value"
* select Regex-Filter
* replace current value with this one:

```
(\d*\.?\d+)\s?[a-fh-z]\b
```
