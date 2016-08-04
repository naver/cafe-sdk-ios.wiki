## Start or Stop the NAVER Cafe SDK

Here, we will explain how to start or stop the NAVER Cafe SDK when a certain tab is selected.

### presentMainViewController: Method

Starts the NAVER Cafe SDK.

```objective-c
(void)presentMainViewController;
```

The following code shows an example of how to implement the presentMainViewController: method.


```objective-c
/*
 Start the NAVER Cafe SDK.
 */
[[NCSDKManager getSharedInstance] presentMainViewController];
```

### presentMainViewControllerWithTabIndex: Method

Opens the NAVER Cafe SDK activity when a certain tab is selected.

```objective-c
(void)presentMainViewControllerWithTabIndex:(NSUInteger)tabIndex;
```

The following code shows an example of how to implement the presentMainViewControllerWithTabIndex: method.

```objective-c
typedef NS_ENUM(NSUInteger, GLTabType) {
    kGLTabTypeHome = 0,
    kGLTabTypeNotice = 1,
    kGLTabTypeEvent = 2,
    kGLTabTypeMenuList = 3,
    kGLTabTypeProfile = 4,
};
/*
 Use TabIndex.
 */
// Notice
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeNotice];
// Event
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeEvent];
// Menu List
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeMenuList];
// Profile
[[NCSDKManager getSharedInstance] presentMainViewControllerWithTabIndex:kGLTabTypeProfile];
```
### presentMainViewControllerWithArticleId: Method
Opens the NAVER Cafe SDK activity when a post is opened.
```objective-c
(void)presentMainViewControllerWithArticleId:(NSUInteger)articleId;
```
The following code shows an example of how to implement the presentMainViewControllerWithArticleId: method.
```objective-c
/*
 Go to the post in the NAVER Cafe community.
 */
[[NCSDKManager getSharedInstance] presentMainViewControllerWithArticleId:36];
```

### presentArticlePostViewControllerWithMenuId: Method

Opens a post compose activity.

```objective-c
(void)presentArticlePostViewControllerWithMenuId:(NSInteger)menuId subject:(NSString *)subject content:(NSString *)content;
```

The following code shows an example of how to implement the presentArticlePostViewControllerWithMenuId: method.

```objective-c
/*
 Execute a post compose activity in the NAVER Cafe community.
 */
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithMenuId:10 subject:@"My grade is" content:@"A+?"];
```

### presentArticlePostViewControllerWithType: Method

Opens a post compose activity with an image or video attachment.

```objective-c
(void)presentArticlePostViewControllerWithType:(GLArticlePostType)type menuId:(NSInteger)menuId subject:(NSString *)subject content:(NSString *)content filePath:(NSString *)filePath;
```

The following code shows an example of how to implement the presentArticlePostViewControllerWithType: method.

```objective-c
typedef NS_ENUM(NSUInteger, GLArticlePostType) {
    kGLArticlePostTypeImage = 1,
    kGLArticlePostTypeVideo = 2,
};
...
// Attach an image file.
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType:kGLArticlePostTypeImage menuId:10 subject:@"" 
// Attach a video file.
[[NCSDKManager getSharedInstance] presentArticlePostViewControllerWithType: kGLArticlePostTypeVideo menuId:10 subject:@"" content:@"" filePath:@""];
```

### dismissMainViewController: Method

Stops the NAVER Cafe SDK.

```objective-c
(void)dismissMainViewController;
```

The following code shows an example of how to implement the dismissMainViewController: method.

```objective-c
/*
 Stop the NAVER Cafe SDK.
 */
[[NCSDKManager getSharedInstance] dismissMainViewController];
```
