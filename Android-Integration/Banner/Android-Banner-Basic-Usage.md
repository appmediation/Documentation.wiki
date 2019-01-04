Basic usage is designed to get your application up and running with our banners as soon as possible without diving into many details.

> **N.B.:** In order to implement basic usage for banners, you must have auto-loading enabled for banners. To learn how to enable auto-loading, please refer [here.](https://github.com/appmediation/Documentation/wiki/Android-SDK-Setup#auto-loading)

### 1. Show banner

    AMBanner.load(activity, AMBannerSize.FULL_WIDTH, Gravity.BOTTOM); //or you could use Gravity.TOP

### 2. Hide banner

    AMBanner.hide(activity); //pass the activity in which banner is displayed
