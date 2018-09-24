# Initialization



# Auto Loading



# GDPR
You need to obtain end-users' consent from EU/EEA zone users before using our advertising services. We have developed two options you can use:
### Automatic Consent Collection
Appmediation SDK comes with this function enabled by default. With this functionality, we check the user's location and if the user is in the EU/EEA zone, we show them the consent message. If the user is outside of the EU/EEA zone, we do not bother them with GDPR consent message at all!

If you want to disable this functionality and use the manual collection, please disable it by:

    [AMSDK autoGDPRConsent:NO];

### Manual Consent Collection
If you have your own GDPR message and collect consent from your own view, please pass the collected consent value to the method below and you are all set!

    [AMSDK setUserConsent:YES];

# Integration Checker



# Test Mode

If you want to test your integration with our test ads, set test mode by calling:

    [AMSDK setTestMode:YES]; // Set before initialization

> **N.B.:** You can also enable/disable test mode from your dashboard.
    
# Debugging



# User Identifier

You can set a user identifier by calling:

    [AMSDK setUserIdentifier:@"player1234"];

> **N.B.:** Currently this feature is only used by the server to server rewarded video callbacks. You **MUST** set this value if you want to use the server to server callbacks.