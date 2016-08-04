## 调整透明度

使用NAVER Cafe SDK左上方的调整透明度滑块调整透明度，可以同时使用游戏和Cafe。

|透明度|说明|
|---|---|
|Alpha值 100%|使用NAVER Cafe SDK传达触摸活动|
|Alpha值 100% 以下|通过游戏传达活动事件|

> 调整透明度功能从NAVER Cafe SDK 1.4.0以上开始支持。


是否使用调整透明度滑块，通过disableTransparentSlider: 方法设置。

```objective-c
(void)disableTransparentSlider:(BOOL)disable;
```

disable参数的值设置为`YES`，就可以使用调整透明度滑块(默认值: YES)。
以下是调整透明度滑块使用举例。

```objective-c
/*
 设置是否使用调整透明度滑块。
 */
// 使用透明度功能
[[NCSDKManager getSharedInstance] disableTransparentSlider:YES];
``

以下是不使用调整透明度滑块的举例。

```objective-c
// 不使用调整透明度功能
[[NCSDKManager getSharedInstance] disableTransparentSlider:NO];
```

![调整透明度](http://cafeptthumb1.phinf.naver.net/20160216_145/cafesdksupport_1455585439365KD6pt_PNG/open_templete_V2.1.png?type=w740)
