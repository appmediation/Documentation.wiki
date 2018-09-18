## Initialization

In order receive any type of advertisement, you should initialize Appmediation SDK first. To initialize Appmediation SDK, call the method below:

    [AMSDK initWithAppKey:YOUR_APP_KEY];

Calling initialization method as early as possible on your applications' session, will help receiving ads faster.

## Auto Loading

Appmediation SDK currently supports banners, interstitials and rewarded videos for auto-loading. 

    - AppmediationAdTypeBanner
    - AppmediationAdTypeInterstitial
    - AppmediationAdTypeRewarded

If you want Appmediation SDK to handle ad requests and loadings for you, you need to set ad types to auto load. You can do it by calling method below:

    [AMSDK autoLoad:AppmediationAdTypeRewarded];

or if you want to combine multiple formats, you can use `|` operator:

    [AMSDK autoLoad:AppmediationAdTypeRewarded | AppmediationAdTypeInterstitial];

## Integration Checker

## GDPR



## Test Mode

If you want to test your integration with our test ads, set test mode by calling:

    [AMSDK setTestMode:YES];

> **N.B.:** You can also enable/disable test mode from your dashboard.
    
## Debugging
## User Identifier