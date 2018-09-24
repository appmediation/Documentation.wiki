If you want to get feedback on the status of the rewarded videos, implement the **_AMRewardedDelegate_** in your class.
### 1. Set delegate
In order to get status updates, you should set your class as a delegate of AMRewarded.

    [AMRewarded setDelegate:YOUR_CLASS];

### 2. Adopt the delegate
To access and implement AMRewardedDelegate methods, you must adopt the delegate.

    @interface YOUR_CLASS ()<AMRewardedDelegate>
    ...
    @end

### 3. Implement delegate methods

    - (void)AMRewardedDidLoad:(AMRewarded *)rewarded;

    - (void)AMRewardedDidFailToLoad:(AMRewarded *)rewarded withError:(NSError *)error;

    - (void)AMRewardedDidShow:(AMRewarded *)rewarded;

    - (void)AMRewardedDidClick:(AMRewarded *)rewarded;

    - (void)AMRewardedDidClose:(AMRewarded *)rewarded;

    - (void)AMRewardedDidComplete:(AMRewarded *)rewarded withReward:(NSString *)name andAmount:(NSString *)amount