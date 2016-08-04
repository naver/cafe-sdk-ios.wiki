## ゲームIDとの連携

ユーザーのゲームIDとNAVER Cafe IDを連携して管理することができます。連携されたゲームIDとNAVER Cafe IDのリストは、Cafe管理メニューで確認できます。

ゲームIDをNAVER Cafe IDと連携するには、syncGameUserId: メソッドを使用します。

```objective-c
(void)syncGameUserId:(NSString *)gameUserId;
```

ゲームIDとCafe IDを連携する例を示します。

```objective-c
/*
 NAVER IDとゲームユーザーIDを連携する。
 */
[[NCSDKManager getSharedInstance] syncGameUserId:@"ユーザーのゲームＩＤ"];
```

> **setGameUserId: メソッド**  
> setGameUserId: メソッドはNAVER Cafe SDK 1.7.0以降から削除されています。  
> ~~`(void)setGameUserId:(NSString *)gameUserId fieldName:(NSString *)fieldName`~~
