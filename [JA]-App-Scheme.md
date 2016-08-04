## App Schemeの処理

ゲーム内でNAVER Cafe SDKのホームのバナーをタップすると、App Schemeに移動しゲーム機能を実行させることができます。

> App Schemeに移動するバナーはCafe管理メニューで登録します。

App Schemeに移動するバナーをタップしたらopenURL: メソッドを実行してApp Schemeを処理するよう、次のようにアプリデリゲートを設定します。

```objective-c
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
//バナーに"gLinkSample://scheme_test"を登録
    if ([@"scheme_test" isEqualToString:url.host]) {
        //ゲーム内のショップへ移動
    }
}
```
