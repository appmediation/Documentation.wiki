# Initialization

In order to receive any type of advertisement, you should initialize Appmediation SDK first. To initialize Appmediation SDK, call the method below:

    AMSDK.init(this, "YOUR_APP_KEY");

# Auto Loading

TBA

# GDPR

You need to obtain end-users' consent from EU/EEA zone users before using our advertising services. We have developed two options you can use:

### Automatic Consent Collection

Appmediation SDK comes with this function enabled by default. With this functionality, we check the user's location and if the user is in the EU/EEA zone, we show them the consent message. If the user is outside of the EU/EEA zone, we do not bother them with GDPR consent message at all!

If you want to disable this functionality and use the manual collection, please disable it by:

    AMSDK.showConsentAutomatically(false);

### Manual Consent Collection

#### Consent Window

Each time when you are required to collect end-user data consent, you can call consent window. You can display Appmediation consent window any time you would like. You can also check if the Appmediation SDK has a response saved from the user by wasConsentSet(). You can find an example snippet below:

    if (!AMSDK.wasConsentSet(activity)) {
        AMSDK.showGDPRNotice(activity, new GdprDialogListener() {
            @Override
            public void onOptionSelected(boolean gdprConsent) {
                // User has selected an option to agree or to disagree
            }

            @Override
            public void onCancelled() {
                // Window was cancelled
            }
        });
    }
 
> **N.B:** You can also use this method without setting any listeners; `AMSDK.showGdprNotice(activity, null)`

> **N.B:** You don't have to use `AMSDK.setGdprConsent()` in onOptionSelected, it will be called automatically.

#### Consent Function

If you have your own GDPR message and collect consent from your own view, please pass the collected consent value to the method below and you are all set!

    AMSDK.setGdprConsent(activity, userConsent);

Possible values for userConsent are as listed below;

    - AMSDK.GdprConsent.AGREE
    - AMSDK.GdprConsent.DISAGREE
    - AMSDK.GdprConsent.NOT_REQUIRED
    - AMSDK.GdprConsent.UNKNOWN

# Integration Checker

TBA

# Test Mode

If you want to test your integration with our test ads, set test mode by calling:

    AMSDK.setTestMode(true); // Set before initialization

> **N.B.:** You can also enable/disable test mode from your dashboard.
    
# Debugging

TBA

# User Identifier

You can set a user identifier by calling:

    AMSDK.setUserIdentifier("player1234");

 > **N.B:** Currently this feature is only used by server to server rewarded video callbacks. You **MUST** set this value if you want to use server to server callbacks.