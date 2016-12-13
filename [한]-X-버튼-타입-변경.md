## X 버튼 타입 변경

X 버튼 클릭 시 동작할 타입을 변경한다.

> * X 버튼 옵션 변경 기능은 플러그 SDK 2.2.0 이상부터 지원한다.  


![theme](https://oss.navercorp.com/GLink/Android-public/blob/master/guide/images/wiki/xbutton_wiki.png?raw=true)

X 버튼 타입

```objective-c
/**
 * kGLXButtonTypeMinimize : PLUG 재실행 시 마지막으로 화면에서 시작한다. (기본값)
 * kGLXButtonTypeClose : PLUG 재실행 시 처음부터 시작한다.
**/
typedef NS_ENUM(NSUInteger, GLXButtonType) {
    kGLXButtonTypeMinimize = 0,
    kGLXButtonTypeClose = 1,
};

@property (nonatomic, assign) GLXButtonType xButtonType;
```

다음은 X 버튼 타입 변경을 구현한 예다.

```objective-c
[[NCSDKManager getSharedInstance] setXButtonType:kGLXButtonTypeClose];
```