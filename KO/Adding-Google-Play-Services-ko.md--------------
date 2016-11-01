Since the 1st of August of 2014, apps in the Google Play Store must use the 
[Google Advertising ID][google_ad_id] to uniquely identify each device. To allow 
the adjust SDK to use the Google Advertising ID, you must integrate the 
[Google Play Services][google_play_services].

The adjust SDK plugin adds Google Play Services by default to your app.

If you are using Proguard, add these lines to your Proguard file:

````
-keep class com.adjust.sdk.** { *; }
-keep class com.google.android.gms.common.** { *; }
-keep class com.google.android.gms.ads.identifier.** { *; }
```

If you don't want to use Google Play Services in your app, you can remove them 
by editing the `plugin.xml` file of the adjust SDK plugin. Go to the
`plugins/com.adjust.sdk` folder and open the `plugin.xml` file. As part of the
`<platform name="android">`, you can find the following line which adds the
Google Play Services dependency:

```xml
<framework src="com.google.android.gms:play-services-analytics:+" />
```

If you want to remove Google Play Services, simply remove this line, save your 
changes and rebuild your app.
