
> Please refer to **RewardedVideoSampleScript.cs** in our Unity plugin for complete implementation.

## 1 . Set the delegate
After getting the AMRewarded instance, in order to be notified with the completion delegate add the code below:

    // Assuming your AMRewarded instance is named "rewarded"
    rewarded.OnAdDidCompleteWithReward += this.HandleOnAdDidCompleteWithReward;

## 2 . Implement the delegate methods
After setting the delegates, add the delegates methods as shown in example below:

    private void HandleOnAdDidCompleteWithReward(object sender, AMRewardEventArgs args)
    {
      this.statusLabel.text = "Rewarded completed. " +  args.Amount + " " + args.Currency + " received";
    }

>**ANDROID ONLY:** Callbacks are not returned on Unity thread, so if you need to interact with API functions that requires Unity thread to work, you will need to handle it different, otherwise your app might fail to call that API functions. You can check example implementation in our **RewardedSampleScript.cs**. Please check the **UnityThread** class in our plugin for more details.
