### How to make use of your Sovereign cloud

Please share the clients and tools you use with your Sovereign installation.

* [al3x's Mac and iOS setup](https://github.com/al3x/sovereign/wiki/al3x's-Mac-iPhone-client-setup)

### Mobile Push Notifications

* If your device supports ActiveSync (Exchange) you can setup your email account as a Microsoft Exchange account to receive push notifications.
* Please note that Z-Push does not currently support multiple addresses pushing (via ActiveSync) from the same server to a single device. If you attempt this you will get near-constant failed connections for the other ActiveSync accounts. Perhaps a future Z-Push update will add this feature.
* Use these settings when configuring your device:
  * Server: `mail.example.com`
  * Domain: leave blank
  * Username: `youremail.example.com`