## 1. Add the Appmediation SDK to your project

Appmediation supports both CocoaPods and manual download to integrate iOS SDK. 

If you are interested in advanced configurations, please refer to [Advanced Setup.](https://github.com/appmediation/Documentation/wiki/iOS-Advanced-Setup)

<a href="http://google.com/" target="_blank">test</a>

### CocoaPods (Preferred)

Will be available soon!

### Manual Download

You can download the SDK and adapters [here.](https://storage.googleapis.com/appmediation-sdk/iOS/2.0.0/Complete/Appmediation.zip) After downloading, unzip the `Appmediation.zip` and drag-drop the folder into your project. Make sure you have **`Copy items if needed`** selected.

## 2. Prepare Your Application

### Add Linker Flag

Add the `-ObjC` linker flag to your project by going to **Target > Build Settings > Linking > Other Linker Flags**

### App Transport Security

Setup the following keys in your app's info.plist. This will allow your application to make HTTP requests to ensure that you will receive ads from all of our advertising partners.

    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
    </dict>
