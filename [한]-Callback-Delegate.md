## 콜백 델리게이트

콜백 델리게이트를 설정해 네이버 카페 SDK에서 발생하는 이벤트를 처리한다.

> 콜백 델리게이트는 네이버 카페 SDK 1.4.0 이상부터 지원한다.

### 1. 콜백 델리게이트 등록

콜백 델리게이트를 처리할 뷰 컨트롤러를 NCSDKManager 클래스에 등록한다.

```objective-c
@interface ViewController () <NCSDKManagerDelegate>
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
```

### 2. 콜백 델리게이트 구현

네이버 카페 SDK에서 이벤트가 발생할 때 콜백 델리게이트를 통해 호출되는 메서드는 다음과 같다.

```objective-c
#pragma mark – NCSDKManagerDelegate
// 네이버 카페 SDK 실행
- (void)ncSDKViewDidLoad {
    NSLog(@"네이버 카페 SDK 실행");
}
// 네이버 카페 SDK 종료
- (void)ncSDKViewDidUnLoad {
    NSLog(@"네이버 카페 SDK 종료");
}
// 카페 가입
- (void)ncSDKJoinedCafeMember {
    NSLog(@"카페 가입 완료");
}
// 게시글 등록
- (void)ncSDKPostedArticleAtMenu:(NSInteger)menuId
                attachImageCount:(NSInteger)imageCount
                attachVideoCount:(NSInteger)videoCount {
    NSLog(@"글쓰기 완료, 게시판 아이디[%@]", @(menuId));
}
// 댓글 등록
- (void)ncSDKPostedCommentAtArticle:(NSInteger)articleId {
    NSLog(@"댓글 쓰기 완료, 게시글 아이디[%@]", @(articleId));
}
// 스크린숏
- (void)ncSDKRequestScreenShot {
    NSLog(@"스크린숏");    
}
// 투표 완료
- (void)ncSDKDidVoteAtArticle:(NSInteger)articleId {
    NSLog(@"투표 완료, 게시글 아이디[%@]", @(articleId));
}

// 카페 위젯 화면 캡처 버튼 터치
- (void)ncSDKWidgetPostArticleWithImage {
    NSLog(@"카페 위젯 스크린숏");
}
// 녹화 완료
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"카페 위젯 동영상 녹화 완료");
}
```

