###SDK 시작/종료

* NAVER CAFE SDK를 시작/종료하기 위한 메소드에 대하여 기술합니다.



--
**1. presentMainViewController**

네이버카페SDK를 기본 탭(home)으로 실행

(void)presentMainViewController;

```objc

/*
 네이버 카페 메인 실행
 */
[[NCSDKManager getSharedInstance] presentMainViewController];
```

--
**2. presentMainViewControllerWithTabIndex(특정 게시판)**

네이버카페SDK를 특정 탭으로 실행

(void)presentMainViewControllerWithTabIndex:(NSUInteger)tabIndex;

```objc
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
//공지사항
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeNotice];
//이벤트
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeEvent];
//메뉴리스트
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeMenuList];
//프로필
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeProfile];
```


--
**3. presentMainViewControllerWithArticleId**

네이버카페SDK를 특정 게시글로 실행

(void)presentMainViewControllerWithArticleId:(NSUInteger)articleId;

```objc

/*
 네이버 카페 게시글로 이동, 게시글 ID
 */
[[NCSDKManager getSharedInstance] presentMainViewControllerWithArticleId:36];
```


--
**4. presentArticlePostViewControllerWithMenuId**

네이버카페SDK를 글쓰기 작성 화면으로 실행

(void)presentArticlePostViewControllerWithMenuId:(NSInteger)menuId
                                         subject:(NSString *)subject
                                         content:(NSString *)content;


```objc

/*
 네이버 카페 글쓰기 화면 실행
 */
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithMenuId:10 subject:@"제 점수는요" content:@"100점?"];
```


--
**5. presentArticlePostViewControllerWithType**

네이버카페SDK를 이미지 or 동영상 첨부 글쓰기 작성 화면으로 실행

(void)presentArticlePostViewControllerWithType:(GLArticlePostType)type
                                        menuId:(NSInteger)menuId
                                       subject:(NSString *)subject
                                       content:(NSString *)content
                                      filePath:(NSString *)filePath;

```objc
typedef NS_ENUM(NSUInteger, GLArticlePostType) {
    kGLArticlePostTypeImage = 1,
    kGLArticlePostTypeVideo = 2,
};
...
//이미지 첨부
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType:kGLArticlePostTypeImage menuId:10 subject:@"" 
//동영상 첨부
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType: kGLArticlePostTypeVideo menuId:10 subject:@"" content:@"" filePath:@""];
```

--
**6. dismissMainViewController**

네이버카페SDK를 종료합니다.

(void)dismissMainViewController;

```objc
/*
 네이버 카페 메인 종료
 */
[[NCSDKManager getSharedInstance] dismissMainViewController];

```