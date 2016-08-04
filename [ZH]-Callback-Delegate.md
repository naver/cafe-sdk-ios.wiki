## 委托回调

设置委托回调，处理NAVER Cafe SDK发生的事件。

> 委托回调从NAVER Cafe SDK 1.4.0以上开始支持。

### 1. 注册委托回调

将处理委托回调的视图控制器，登记到NCSDKManager类。

```objective-c
@interface ViewController () <NCSDKManagerDelegate>
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
```

### 2. 执行委托回调

NAVER Cafe SDK发生事件时，通过委托回调传呼方法如下。

```objective-c
#pragma mark – NCSDKManagerDelegate
// 运行NAVER Cafe SDK
- (void)ncSDKViewDidLoad {
    NSLog(@"运行NAVER Cafe SDK");
}
// 结束NAVER Cafe SDK
- (void)ncSDKViewDidUnLoad {
    NSLog(@"结束NAVER Cafe SDK");
}
// 注册Cafe
- (void)ncSDKJoinedCafeMember {
    NSLog(@"完成注册Cafe");
}
// 上传帖子
- (void)ncSDKPostedArticleAtMenu:(NSInteger)menuId
                attachImageCount:(NSInteger)imageCount
                attachVideoCount:(NSInteger)videoCount {
    NSLog(@"完成写作, 论坛账号[%@]", @(menuId));
}
// 上传回帖
- (void)ncSDKPostedCommentAtArticle:(NSInteger)articleId {
    NSLog(@"完成回帖, 帖子账号[%@]", @(articleId));
}
// 截图
- (void)ncSDKRequestScreenShot {
    NSLog(@"截图");      
}
// 完成投票
- (void)ncSDKDidVoteAtArticle:(NSInteger)articleId {
    NSLog(@"完成投票, 帖子账号[%@]", @(articleId));
}

// 触摸Cafe小工具屏幕截图按键
- (void)ncSDKWidgetPostArticleWithImage {
    NSLog(@"Cafe小工具截图");
}
// 完成录制
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"Cafe小工具完成视频录制");
}
```

