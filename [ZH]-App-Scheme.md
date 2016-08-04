## App Scheme处理

游戏中点击NAVER Cafe SDK主屏幕上的标志图像，转到App Scheme运行游戏功能。

> 移动到App Scheme标志图像可在Cafe管理菜单中登记。

点击移动App Scheme的标志图像，openURL: 运行方法，处理App Scheme，如下面的例子来设置应用程序代理。

```objective-c
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
// 在标题注册"gLinkSample://scheme_test"
    if ([@"scheme_test" isEqualToString:url.host]) {
        //移动到游戏商店
    }
}
```
