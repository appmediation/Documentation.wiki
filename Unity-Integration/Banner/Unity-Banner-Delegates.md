
> Please refer to **BannerSampleScript.cs** in our Unity plugin for complete implementation.

## 1 . Set the delegates
After creating AMBanner instance, add the delegates with the code below:

    // Assuming your AMBanner instance is named "banner"
    banner.OnAdDidLoad += this.HandleOnAdDidLoad;
    banner.OnAdDidFailToLoad += this.HandleOnAdDidFailToLoad;
    banner.OnAdDidShow += this.HandleOnAdDidShow;
    banner.OnAdDidClick += this.HandleOnAdDidClick;

## 2 . Implement the delegate methods
After setting the delegates, add the delegates methods as shown in example below:

    private void HandleOnAdDidLoad(object sender, EventArgs args)
    {
      this.statusLabel.text = "Banner loaded.";
    }

    private void HandleOnAdDidFailToLoad(object sender, AMFailedToLoadEventArgs args)
    {
      this.statusLabel.text = "Banner failed to load.";
    }

    private void HandleOnAdDidClick(object sender, EventArgs args)
    {
      this.statusLabel.text = "Banner clicked.";
    }

    private void HandleOnAdDidShow(object sender, EventArgs args)
    {
      this.statusLabel.text = "Banner shown.";
    }

    >**ANDROID ONLY:** Delegate/Callbacks are not returned on Unity Thread.
