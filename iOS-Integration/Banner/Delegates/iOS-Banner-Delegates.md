If you want more control over the banner ads, you can comfort AMBannerDelegate with your class and implement the delegate functions mentioned below;

> - - (void)AMBannerDidLoad:(AMBanner *)banner
> - - (void)AMBannerDidFailToLoad:(AMBanner *)banner withError:(NSError *)error
> - - (void)AMBannerDidShow:(AMBanner *)banner
> - - (void)AMBannerDidClick:(AMBanner *)banner`