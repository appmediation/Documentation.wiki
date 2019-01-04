If you want to get feedback on the status of the rewarded video ads, you can set up listener before requesting the ad.
### 1. Set listeners

    AMRewardedVideo.setListener(new AMRewardedListener() {
        @Override
        public void onLoaded(String currency, String amount) {
            String rewardInfo = amount + " " + currency;
            Log.d("Rewarded ad", "onLoaded: " + rewardInfo);
        }

        @Override
        public void onCompleted(String currency, String amount) {
            String rewardInfo = amount + " " + currency;
            Log.d("Rewarded ad", "onCompleted: " + rewardInfo);
        }

        @Override
        public void onFailed(AMError error) {
            Log.d("Rewarded ad", "onFailed: " + error.name());
        }

        @Override
        public void onShowed() {
            Log.d("Rewarded ad", "onShowed");
        }

        @Override
        public void onClosed() {
            Log.d("Rewarded ad", "onClosed");
        }

        @Override
        public void onClicked() {
            Log.d("Rewarded ad", "onClicked");
        }
    });
