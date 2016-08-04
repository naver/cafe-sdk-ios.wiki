## 動画の録画

Cafeウィジェットの動画録画ボタンを利用してゲームプレイ中にゲーム画面を録画することができます。

> * 動画録画機能は、NAVE Cafe SDK 1.7.0以上から対応。  
> * 動画録画機能は、iOS 9.0以上のデバイスに対応。

[画像挿入予定]

### 動画録画機能の使用

useWidgetVideoRecord属性で動画録画機能の使用有無を設定します。

```objective-c
@property (nonatomic, assign) BOOL useWidgetVideoRecord;
```

useWidgetVideoRecord属性の値を`YES`に設定するとCafeウィジェットに動画録画ボタンが表示されます(基本値: NO)。

> iOS 9.0以下のデバイスでは、useWidgetVideoRecord属性の値が`YES`であってもCafeウィジェットに動画録画ボタンが表示されません。

```objective-c
  /**
   * 動画録画機能の使用有無を決めます。

   */
[NCSDKManager getSharedInstance].useWidgetVideoRecord = YES;
```

### 録画完了デリゲート

録画完了時に処理する作業は、ncSDKWidgetSuccessVideoRecordメソッドで実装します。

```objective-c
(void)ncSDKWidgetSuccessVideoRecord;
```

ユーザーがCafeウィジェットで動画録画ボタンをタップして動画の録画を終えたらncSDKWidgetSuccessVideoRecordメソッドを呼び出すようにデリゲートを登録した例です。

```objective-c
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
- (void)ncSDKWidgetSuccessVideoRecord {
    NSLog(@"動画録画完了");
}
```
