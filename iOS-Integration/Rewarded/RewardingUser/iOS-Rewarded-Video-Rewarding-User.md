### Client Side (SDK Callback)
When the video is completed, you will be notified by delegate below to reward the user:

    - (void)AMRewardedDidComplete:(AMRewarded *)rewarded withReward:(NSString *)name andAmount:(NSString *)amount {
        // Reward the user here
    }

> **N.B.:** In order to receive the reward callback, you must [set rewarded video delegate](https://github.com/appmediation/Documentation/wiki/iOS-Rewarded-Video-Delegates) for your class.

### Server Side (S2S Callback)
We also support server-side reward callbacks to securely pass the reward data. Server-to-server callbacks are sent to your server when a user has watched an ad. You can use these callbacks to reward players with virtual goods and to detect & prevent cheating.

To use S2S Callback feature, you must [set user ID](https://github.com/appmediation/Documentation/wiki/iOS-SDK-Setup#user-identifier) in your application.

By default, this feature is not enabled. You can enable it by following the steps [here.](https://support.appmediation.com/portal/kb/articles/rewarded-video-s2s-callback?_ga=2.216858847.856733593.1537165556-1838625308.1531915354)