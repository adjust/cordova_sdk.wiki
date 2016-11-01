You can put the adjust SDK in offline mode to suspend transmission to our servers, 
while at the same time retaining tracked data to be sent later. While in offline mode, 
all information is saved in a file, so be careful not to trigger too many events while 
in offline mode.

You can activate offline mode by calling `setOfflineMode` with the parameter `true`.

```javascript
Adjust.setOfflineMode(true);
```

Conversely, you can deactivate offline mode by calling `setOfflineMode` with `false`.
Then the adjust SDK is put back in online mode and all saved information is sent to our servers 
with the correct time information.

Unlike disabling tracking, this setting is *not remembered* bettween sessions. 
This means that the SDK is in online mode whenever it is started,
even if the app was terminated in offline mode.
