# Initialization

In order to receive any type of advertisement, you should initialize Appmediation Unity Plugin first. To initialize Appmediation Unity Plugin, call the method below:

    AMSDK.InitializeSDK("YOUR_APP_KEY");

  > **N.B.:** Get your app key from [**here.**](https://myappmediation.com/publisher/myapps)

  Calling initialization method as early as possible on your applications' session will help to receive ads faster.

# Auto Loading

Appmediation Unity Plugin currently supports banners, interstitials and rewarded videos for auto-loading.

    - AMSDK.AdType.Banner
    - AMSDK.AdType.Interstitial
    - AMSDK.AdType.Rewarded

If you want Appmediation Unity Plugin to handle ad requests and loadings for you, you need to set ad types to auto load. You can do it by calling method below:

    AMSDK.AdType adTypes;
    adTypes |= AdType.Banner;
    adTypes |= AdType.Interstitial;
    adTypes |= AdType.Rewarded;

    AMSDK.AutoLoad(adTypes);

# GDPR
TBA
# Integration checker
TBA

# Test Mode

If you want to test your integration with our test ads, set test mode by calling:

    AMSDK.SetTestMode(true);

# Debugging

If you are using debugger to check logs, please set logging enabled by calling:

    AMSDK.SetTestMode(true);

# User Identifier
TBA
