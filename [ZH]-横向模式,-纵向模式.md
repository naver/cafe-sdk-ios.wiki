## 横向模式, 纵向模式

NAVER Cafe SDK支持横向模式和纵向模式。
以下是运行NAVER Cafe SDK横向模式的举例。


```objective-c
// 默认值YES
// 横向模式
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:YES];
// 纵向模式
[[NCSDKManager getSharedInstance] setOrientationIsLandscape:NO];
```

