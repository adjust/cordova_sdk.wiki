# Event buffering

If your app makes heavy use of event tracking, you might want to delay some HTTP requests in order to send them in one batch 
every minute. You can enable event buffering with your `AdjustConfig` instance by calling `setEventBufferingEnabled` method:

```js
var adjustConfig = new AdjustConfig(appToken, environment);

adjustConfig.setEventBufferingEnabled(true);

Adjust.create(adjustConfig);
```
