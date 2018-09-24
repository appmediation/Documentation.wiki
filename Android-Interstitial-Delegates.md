If you want to get feedback on the status of the interstitial ads, you can set up listener before requesting the ad.
### 1. Set listeners
In order to get status updates, you should set your class as a delegate of AMInterstitial.

    AMInterstitial.setListener(new AMListener() {
        @Override
        public void onLoaded() {
            Log.d("Interstitial ad", "onLoaded");
        }

        @Override
        public void onFailed(AMError error) {
            Log.d("Interstitial ad", "onFailed: " + error.name());
        }

        @Override
        public void onShowed() {
            Log.d("Interstitial ad", "onShowed");
        }

        @Override
        public void onClosed() {
            Log.d("Interstitial ad", "onClosed");
        }

        @Override
        public void onClicked() {
            Log.d("Interstitial ad", "onClicked");
        }
    });
