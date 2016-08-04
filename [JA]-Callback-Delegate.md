## Callback Delegate

Callback Delegateを設定し、NAVER Cafe SDKで発生するイベントを処理します。

> Callback Delegateは、NAVER Cafe SDK 1.4.0以上から対応。

### 1. Callback Delegateの登録

Callback Delegateを処理するビューコントローラをNCSDKManagerクラスに登録します。

```objective-c
@interface ViewController () <NCSDKManagerDelegate>
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
```

### 2. Callback Delegateの実装

NAVER Cafe SDKでイベントが発生したときにCallback Delegateを通じて呼び出されるメソッドは以下の通りです。

```objective-c
#pragma mark – NCSDKManagerDelegate
// NAVER Cafe SDK実行
- (void)ncSDKViewDidLoad {
    NSLog(@"NAVER Cafe SDK実行");
}
// NAVER Cafe SDK終了
- (void)ncSDKViewDidUnLoad {
    NSLog(@"NAVER Cafe SDK終了");
}
// Cafe入会
- (void)ncSDKJoinedCafeMember {
    NSLog(@"Cafe入会完了");
}
// 記事投稿
- (void)ncSDKPostedArticleAtMenu:(NSInteger)menuId
                attachImageCount:(NSInteger)imageCount
                attachVideoCount:(NSInteger)videoCount {
    NSLog(@"書き込み完了, 掲示板ＩＤ[%@]", @(menuId));
}
// コメント投稿
- (void)ncSDKPostedCommentAtArticle:(NSInteger)articleId {
    NSLog(@"コメント入力完了, 記事ID[%@]", @(articleId));
}
// スクリーンショット
- (void)ncSDKRequestScreenShot {
    NSLog(@"スクリーンショット");    
}
// 投票完了
- (void)ncSDKDidVoteAtArticle:(NSInteger)articleId {
    NSLog(@"投票完了, 記事ID[%@]", @(articleId));
}

// Cafeウィジェットのスクリーンショットボタンをタップ
- (void)ncSDKWidgetPostArticleWithImage {
    NSLog(@"Cafeウィジェットスクリーンショット");
}
// 録画完了
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"Cafeウィジェット動画録画完了");
}
```

