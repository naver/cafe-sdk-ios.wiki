## 透明度の調整

NAVER Cafe SDK左側の透明度調整スライダーを使って透明度を調整すると、ゲームをプレイしながらCafeを同時に楽しむことができます。

|透明度|説明|
|---|---|
|透明度100%|NAVER Cafe SDKからタッチイベントを渡す。|
|透明度100%以下|ゲームからイベントを渡す。|

> 透明度調整機能は、NAVER Cafe SDK 1.4.0以上から対応。

透明度調整スライダーの使用有無は、disableTransparentSlider: メソッドで設定します。

```objective-c
(void)disableTransparentSlider:(BOOL)disable;
```

disableパラメータの値を`YES`に設定すると透明度調整スライダーを使用できます。(基本値: YES)。

透明度調整スライダーを使用するように実装した例です。

```objective-c
/*
 透明度調整スライダーの使用有無を設定する。
 */
// 透明度機能使用
[[NCSDKManager getSharedInstance] disableTransparentSlider:YES];
```

透明度調整スライダーを使用しないように実装した例です。

```objective-c
// 透明度機能削除
[[NCSDKManager getSharedInstance] disableTransparentSlider:NO];
```

![透明度調整]
(http://cafeptthumb1.phinf.naver.net/20160216_145/cafesdksupport_1455585439365KD6pt_PNG/open_templete_V2.1.png?type=w740)
