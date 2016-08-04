## Landscape or Portrait

The NAVER Cafe SDK supports both landscape and portrait orientation.

The following code shows an example of how to execute the NAVER Cafe SDK in landscape mode.

```objective-c
// Default value is YES.
// Landscape
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:YES];
// Portrait
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:NO];
```

