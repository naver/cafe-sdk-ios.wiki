## 縦・横表示

NAVER Cafe SDKは、縦表示と横表示の両方に対応します。

NAVER Cafe SDKを横表示で実行する例を示します。

```objective-c
// 基本値はYES
// 横表示
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:YES];
// 縦表示
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:NO];
```

