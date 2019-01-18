
> Please refer to **BannerSampleScript.cs** in our Unity plugin for complete implementation.

## 1. Create a banner instance
You can create a banner instance by calling:

    private AMBanner banner = new AMBanner(AMBanner.Position.BOTTOM);

## 2. Load the banner
Load the banner by calling:

    banner.LoadAd(); 
    // This will also show the banner, Show() method below is for hidden banners

## 3. Hide the banner
You can hide the banner by calling:

    banner.Hide();

## 4. Show the banner
You can show the banner you hide before by calling:

    banner.Show();

## 5. Destroy the banner
You **must** destroy (or Hide) the banner when you are changing scene;

    banner.Destroy();

> Destroyed banner cannot be loaded again, you must initialize it first.