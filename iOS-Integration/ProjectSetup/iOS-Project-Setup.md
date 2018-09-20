## 1. Add the Appmediation SDK to your project

Appmediation supports both CocoaPods and manual download to integrate our SDK:

### CocoaPods (Preferred)

CocoaPods is an easy to use dependency manager for Swift and Objective-C projects. It has over 30 thousand libraries and is used in over 1.9 million applications. See the CocoaPods Guide on [Getting Started](http://guides.cocoapods.org/using/getting-started.html) and [Using CocoaPods](http://guides.cocoapods.org/using/using-cocoapods.html) for more information.

To integrate our SDK with CocoaPods, enter the following line in your `podfile`:

    pod 'Appmediation'

and run `pod install` from the terminal and that's it!

### Manual Download

Manual Download will be available soon!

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
