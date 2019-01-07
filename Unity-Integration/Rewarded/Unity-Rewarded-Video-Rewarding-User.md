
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

>**ANDROID ONLY:** Delegate/Callbacks are not returned on Unity Thread.
