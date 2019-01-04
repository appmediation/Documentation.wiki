
### 1. Preload banner without showing it right away
> **N.B:** If you want to manually control when the banner is loaded and showed, do NOT enable auto-loading for the banner format.

    AMBanner.load(activity, AMBannerSize.FULL_WIDTH, Gravity.BOTTOM); 

Or add the banner to your custom view
If default Top and Bottom positions are not fitting the view hierarchy of your app, you can give it a custom positioning. You can add any view container to your layout(view container should extend `ViewGroup`) and give it a unique ID. Then you can use the method below to display Appmediation banner in that view:

    AMBanner.loadInView(activity, AMBannerSize.STANDARD, R.id.container);

### 2. Show banner

    AMBanner.show(activity);

### 3. Auto-refresh

By default, banners are refreshing every 20 seconds. But if you would like to disable auto-refresh, you can turn it off by using:

    AMBanner.setAutoRefresh(false);

### 4. Banner size

Appmediation banners support three banner sizes:

`AMBannerSize.STANDARD` - 320x50dp 
`AMBannerSize.LARGE` - 728x90dp 
`AMBannerSize.FULL_WIDTH` - height is 50dp for phones and 90dp for tablets, width is as big as it can be 

