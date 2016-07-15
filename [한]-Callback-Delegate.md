>해당 기능은 NAVER CAFE SDK 1.4.0 이상부터 지원합니다.

###Callback Delegate

* NAVER CAFE SDK에서 제공하는 Callback Delegate에 대하여 기술합니다.

**4. Delegate 설정**
```objc
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
#pragma mark - NCSDKManagerDelegate
- (void)ncSDKViewDidLoad {
    NSLog(@"SDK 실행");
}
- (void)ncSDKViewDidUnLoad {
    NSLog(@"SDK 종료");
}
- (void)ncSDKJoinedCafeMember {
    NSLog(@"카페 가입 완료");
}
- (void)ncSDKPostedArticleAtMenu:(NSInteger)menuId
                attachImageCount:(NSInteger)imageCount
                attachVideoCount:(NSInteger)videoCount {
    NSLog(@"글쓰기 완료, 게시판 아이디[%@]", @(menuId));
}
- (void)ncSDKPostedCommentAtArticle:(NSInteger)articleId {
    NSLog(@"댓글쓰기 완료, 게시글 아이디[%@]", @(articleId));
}
- (void)ncSDKRequestScreenShot {
    NSLog(@"스크린샷");    
}
- (void)ncSDKDidVoteAtArticle:(NSInteger)articleId {
    NSLog(@"투표 완료, 게시글 아이디[%@]", @(articleId));
}

- (void)ncSDKWidgetPostArticleWithImage {
    NSLog(@"위젯 스크린샷");
}
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"위젯 동영상 녹화 완료");
}
```