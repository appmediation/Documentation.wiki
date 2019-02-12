# Add the Plugin
Download our Unity plugin from [here](https://storage.googleapis.com/appmediation-sdk/Unity/appmediation.unitypackage). After downloading, open your Unity project import our plugin into your project by following this path;
**Assets > Import Package > Custom Package** and find **Appmediation.unitypackage**.

You can check the **Samples** folder for example implementations.

# Prepare Your Application
If you need to use multidex, please refer the documentation [here](https://github.com/appmediation/Documentation/wiki/Unity-Android-Enable-Multidex).

# Optional Partners

In order to optimize build sizes, we decided to make some partners optional, it is best to include them if you  have significant traffic from countries below;

#### MyTarget for Russia
##### iOS
Just download the `.embeddedFramework` that includes partner library and its adapter from [here](https://storage.googleapis.com/appmediation-sdk/iOS/Optional/MyTarget/APPMMyTargetAdapter.embeddedframework.zip) and add `MyTargetSDK.framework` and `APPMMyTargetAdapter.a` (not the .embeddedFramework) to the directory `Plugins/Appmediation/iOS/Adapters`.
##### Android
Just download the zip that includes partner library from [here](https://storage.googleapis.com/appmediation-sdk/Android/MyTarget/appmediation-mytarget.zip) and add it to to the directory `Plugins/Appmediation/Android/libs`.
#### Baidu for China
##### iOS
Just download the `.embeddedFramework` that includes partner library and its adapter from [here](https://storage.googleapis.com/appmediation-sdk/iOS/Optional/MyTarget/APPMMyBaiduAdapter.embeddedframework.zip) and add `DUModuleSDK.framework` and `APPMBaiduAdapter.a` (not the .embeddedFramework) to the directory `Plugins/Appmediation/iOS/Adapters`.
##### Android
Just download the zip that includes partner library from [here](https://storage.googleapis.com/appmediation-sdk/Android/Baidu/appmediation-baidu.zip) and add it to to the directory `Plugins/Appmediation/Android/libs`.
