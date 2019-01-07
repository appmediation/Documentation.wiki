
> Please refer to **InterstitialSampleScript.cs** in our Unity plugin for complete implementation.

## 1 . Set the delegates
After getting the AMInterstitial instance, add the delegates with the code below:

    // Assuming your AMInterstitial instance is named "interstitial"
    interstitial.OnAdDidLoad += this.HandleOnAdDidLoad;
    interstitial.OnAdDidFailToLoad += this.HandleOnAdDidFailToLoad;
    interstitial.OnAdDidShow += this.HandleOnAdDidShow;
    interstitial.OnAdDidClose += this.HandleOnAdDidClose;
    interstitial.OnAdDidClick += this.HandleOnAdDidClick;

## 2 . Implement the delegate methods
After setting the delegates, add the delegates methods as shown in example below:

    private void HandleOnAdDidLoad(object sender, EventArgs args)
    {
      this.statusLabel.text = "Interstitial loaded.";
    }

    private void HandleOnAdDidFailToLoad(object sender, AMFailedToLoadEventArgs args)
    {
      this.statusLabel.text = "Interstitial failed to load.";
    }

    private void HandleOnAdDidClick(object sender, EventArgs args)
    {
      this.statusLabel.text = "Interstitial clicked.";
    }

    private void HandleOnAdDidShow(object sender, EventArgs args)
    {
      this.statusLabel.text = "Interstitial shown.";
    }

    private void HandleOnAdDidClose(object sender, EventArgs args)
    {
      this.statusLabel.text = "Interstitial closed.";
    }

>**ANDROID ONLY:** Delegate/Callbacks are not returned on Unity Thread.
