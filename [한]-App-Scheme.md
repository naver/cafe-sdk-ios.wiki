## App Scheme 처리

게임에서 네이버 카페 SDK의 홈 화면에 나오는 배너 이미지를 누르면 App Scheme으로 이동해 게임 기능을 실행하게 할 수 있다.

> App Scheme으로 이동할 배너 이미지는 카페 관리 메뉴에서 등록한다.

App Scheme으로 이동하는 배너 이미지를 누르면 openURL: 메서드를 실행해 App Scheme을 처리하도록 다음 예와 같이 앱 델리게이트를 설정한다.

```objective-c
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
//관리 메뉴에서 등록된 Scheme을 AppDelegate에서 처리합니다.
//ex : gLinkSample://test
    if ([[url scheme] isEqualToString:@"gLinkSample"]) {
        if ([[url host] isEqualToString:@"test"]) {
            //todo
        }
    }
}
```
