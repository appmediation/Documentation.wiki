If default Top and Bottom positions are not fitting the view hierarchy of your app, you can give it a custom positioning like in the example below:

> **N.B:** If you want to use advanced usage, do NOT enable auto-loading for that format.

### 1. Add the banner to your custom view

You can add any view container to your layout(view container should extend `ViewGroup`) and give it a unique ID. Then you can use the method below to display Appmediation banner in that view:

    AMBanner.showInView(Activity, viewId);

### 2. Auto-refresh

    By default, banners are refreshing every 20 seconds. But if you would like to disable auto-refresh, you can turn it off by using [auto-load](https://github.com/appmediation/Documentation/wiki/Android-SDK-Setup#auto-loading) feature.

### 3. Banner height

Appmediation banners support two height options:

| Device | Banner height |
| - | - |
| smartphone | 50dp |
| tablets | 90dp |
