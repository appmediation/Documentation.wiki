Basic usage is designed to get your application up and running with our rewarded videos as soon as possible without diving into many details.

> **N.B:** In order to use basic usage rewarded videos, you must have auto-loading enabled for rewarded videos. To learn how to enable auto-loading, please refer [here.](https://github.com/appmediation/Documentation/wiki/iOS-SDK-Setup#auto-loading)

### 1. Check if the rewarded video is ready and show it

    if ([AMRewarded isReady]) {
        [AMRewarded presentFromViewController:YOUR_VIEW_CONTROLLER];
    }