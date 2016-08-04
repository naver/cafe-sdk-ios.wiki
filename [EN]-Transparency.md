## Adjust Transparency

Provides the transparency slider in the upper left corner of the NAVER Cafe SDK screen; this functionality enables users to use game and NAVER Cafe at the same time.

|Transparency|Description|
|---|---|
|Alpha value of 100%|Passing a touch event to the NAVER Cafe SDK|
|Alpha value of less than 100%|Passing a touch event to game|

> This functionality has been supported since 1.4.0 of the NAVER Cafe SDK.

Use the disableTransparentSlider: method to specify whether this functionality is enabled.

```objective-c
(void)disableTransparentSlider:(BOOL)disable;
```

If the disable parameter is set to YES, the transparency slider will be enabled (default: YES). 

The following code shows an example of how to make the transparency slider enabled.

```objective-c
/*
 Determine whether the transparency slider is enabled.
 */
// Transparency enabled
[[NCSDKManager getSharedInstance] disableTransparentSlider:YES];
``

The following code shows an example of how to make the transparency slider disabled.

```objective-c
// Transparency disabled
[[NCSDKManager getSharedInstance] disableTransparentSlider:NO];
```

![Adjust Transparency](http://cafeptthumb1.phinf.naver.net/20160216_145/cafesdksupport_1455585439365KD6pt_PNG/open_templete_V2.1.png?type=w740)
