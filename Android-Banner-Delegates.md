If you want to get feedback on the status of the banner ads, you can set up listener before requesting the ad.
### 1. Set listeners

    AMBanner.setListener(new AMBannerListener() {
        @Override
        public void onLoaded() {
            Log.d("Banner ad", "onLoaded");
        }

        @Override
        public void onFailed(AMError error) {
            Log.d("Banner ad", "onFailed: " + error.name());
        }

        @Override
        public void onShowed() {
            Log.d("Banner ad", "onShowed");
        }

        @Override
        public void onClicked() {
            Log.d("Banner ad", "onClicked");
        }
    });
