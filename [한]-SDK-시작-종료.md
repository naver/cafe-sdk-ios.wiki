## 네이버 카페 SDK 시작과 종료

네이버 카페 SDK를 특정한 탭이 선택된 상태로 시작하거나 네이버 카페 SDK를 종료한다.

### presentMainViewController: 메서드

네이버 카페 SDK를 실행한다.

```objective-c
(void)presentMainViewController;
```

다음은 presentMainViewController: 메서드를 구현한 예다.

```objective-c
/*
 네이버 카페 SDK 실행
 */
[[NCSDKManager getSharedInstance] presentMainViewController];
```

### presentMainViewControllerWithTabIndex: 메서드

특정한 탭이 선택된 상태로 네이버 카페 SDK 화면을 연다.

```objective-c
(void)presentMainViewControllerWithTabIndex:(NSUInteger)tabIndex;
```

다음은 presentMainViewControllerWithTabIndex: 메서드를 구현한 예다.

```objective-c
typedef NS_ENUM(NSUInteger, GLTabType) {
    kGLTabTypeHome = 0,
    kGLTabTypeNotice = 1,
    kGLTabTypeEvent = 2,
    kGLTabTypeMenuList = 3,
    kGLTabTypeProfile = 4,
};
/*
 네이버 카페 메인 TabIndex로 실행
 */
// 공지사항
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeNotice];
// 이벤트
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeEvent];
// 게시판 목록
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeMenuList];
// 프로필
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeProfile];
```
### presentMainViewControllerWithArticleId: 메서드
게시판 글이 열린 상태로 네이버 카페 SDK 화면을 연다.
```objective-c
(void)presentMainViewControllerWithArticleId:(NSUInteger)articleId;
```
다음은 presentMainViewControllerWithArticleId: 메서드를 구현한 예다.
```objective-c
/*
 네이버 카페 게시글로 이동
 */
[[NCSDKManager getSharedInstance] presentMainViewControllerWithArticleId:36];
```

### presentArticlePostViewControllerWithMenuId: 메서드

게시판 글쓰기 화면을 연다.

```objective-c
(void)presentArticlePostViewControllerWithMenuId:(NSInteger)menuId subject:(NSString *)subject content:(NSString *)content;
```

다음은 presentArticlePostViewControllerWithMenuId: 메서드를 구현한 예다.

```objective-c
/*
 네이버 카페 글쓰기 화면 실행
 */
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithMenuId:10 subject:@"제 점수는요" content:@"100점?"];
```

### presentArticlePostViewControllerWithType: 메서드

이미지 파일이나 동영상 파일이 첨부된 상태로 게시판 글쓰기 화면을 연다.

```objective-c
(void)presentArticlePostViewControllerWithType:(GLArticlePostType)type menuId:(NSInteger)menuId subject:(NSString *)subject content:(NSString *)content filePath:(NSString *)filePath;
```

다음은 presentArticlePostViewControllerWithType: 메서드를 구현한 예다.

```objective-c
typedef NS_ENUM(NSUInteger, GLArticlePostType) {
    kGLArticlePostTypeImage = 1,
    kGLArticlePostTypeVideo = 2,
};
...
// 이미지 첨부
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType:kGLArticlePostTypeImage menuId:10 subject:@"" 
// 동영상 첨부
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType: kGLArticlePostTypeVideo menuId:10 subject:@"" content:@"" filePath:@""];
```

### dismissMainViewController: 메서드

네이버 카페 SDK를 종료한다.

```objective-c
(void)dismissMainViewController;
```

다음은 dismissMainViewController: 메서드를 구현한 예다.

```objective-c
/*
 네이버 카페 SDK 종료
 */
[[NCSDKManager getSharedInstance] dismissMainViewController];
```
