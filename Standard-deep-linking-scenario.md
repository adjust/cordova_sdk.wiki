# Standard deep linking scenario

Standard deep linking scenario is a platform specific feature and in order to support it, you need to add some additional 
settings to your app. If your user already has the app installed and hits the tracker URL with deep link information in it, 
your application will be opened and the content of the deep link will be sent to your app so that you can parse it and decide 
what to do next. 

**Note for iOS**: With the introduction of iOS 9, Apple has changed the way deep linking is handled in the app. 
Depending on which scenario you want to use for your app (or if you want to use them both to support a wide range of devices), 
you need to set up your app to handle one or both of the following scenarios.
