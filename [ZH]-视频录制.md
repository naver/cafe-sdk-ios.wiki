## 视频录制

通过Cafe小工具的视频录制按键，游戏过程中可以录制游戏画面。

> * 视频录制功能从NAVER Cafe SDK 1.7.0以上开始支持。  
> * 视频录制功能从 iOS 9.0以上开始支持。

[图片预定]

### 使用视频录制功能

通过useWidgetVideoRecord属性，设置是否使用视频录制功能。

```objective-c
@property (nonatomic, assign) BOOL useWidgetVideoRecord;
```

useWidgetVideoRecord属性值设置为`YES`，在Cafe小工具显示视频录制按键(默认值: NO)。

> 在iOS 9.0以下的设备，即使useWidgetVideoRecord属性值是`YES`，Cafe小工具上也不会显示视频录制按键。

```objective-c
  /**
   * 决定是否使用视频录制功能。

   */
[NCSDKManager getSharedInstance].useWidgetVideoRecord = YES;
```

### 完成录制委托

完成视频录制时，操作以ncSDKWidgetSuccessVideoRecord方法呈现。

```objective-c
(void)ncSDKWidgetSuccessVideoRecord;
```

以下是用户按下Cafe小工具的视频录制按键完成视频录制后，注册代理来呼叫ncSDKWidgetSuccessVideoRecord方法的举例。

```objective-c
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"完成视频录制");
}
```
