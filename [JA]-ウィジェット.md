## Cafeウィジェット

Cafeウィジェットは、NAVER Cafe SDKを閉じると画面に自動表示されるウィジェットです。Cafeウィジェットを使えばゲームプレイ中にどこからでもCafeを利用することができます。

> Cafeウィジェットは、NAVER Cafe SDK 1.6.0以上から対応。

![Cafeウィジェット](https://github.com/naver/cafe-sdk-android/raw/master/guide/images/widget_screenshot.gif)
 
### スクリーンショットボタン

Cafeウィジェットからスクリーンショットボタンをタップすると、ゲーム画面のスクリーンショットを撮ることができます。

スクリーンショットボタンをタップしたときに画面を撮る機能はncSDKWidgetPostArticleWithImageメソッドで実装します。

```objective-c
(void)ncSDKWidgetPostArticleWithImage;
```

ユーザーがCafeウィジェットからスクリーンショットボタンをタップしたらncSDKWidgetPostArticleWithImageメソッドを呼び出すようにデリゲートを登録した例です。

```objective-c
...
[[NCSDKManager getSharedInstance] setNcSDKDelegate:self];
...
- (void)ncSDKWidgetPostArticleWithImage {
    NSLog(@"スクリーンショットの要求");
}
```

### 動画録画ボタン

Cafeウィジェットで動画録画ボタンをタップするとゲーム画面を録画できます。

#### 動画録画ボタンの表示

useWidgetVideoRecord属性で動画録画機能の使用有無を設定します。

```objective-c
@property (nonatomic, assign) BOOL useWidgetVideoRecord;
```

useWidgetVideoRecord属性の値を`YES`に設定するとCafeウィジェットに動画録画ボタンが表示されます(基本値: NO)。

```objective-c
  /**
   * 動画録画機能の使用有無を決めます。
   */
[NCSDKManager getSharedInstance].useWidgetVideoRecord = YES;
```

#### 録画完了処理

動画の録画が完了したときに処理する作業はncSDKWidgetSuccessVideoRecordメソッドで実装します。

> ncSDKWidgetSuccessVideoRecordメソッドはNAVER Cafe SDK 1.7.0から対応。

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

### Cafeウィジェット表示

NAVER Cafe SDKを閉じるときにCafeウィジェットを表示するかどうかは、showWidgetWhenUnloadSDK属性で設定します。

```objective-c
@property (nonatomic, assign) BOOL showWidgetWhenUnloadSDK;
```

showWidgetWhenUnloadSDK属性の値を`YES`に設定するとNAVER Cafe SDKを閉じるときにCafeウィジェットが表示されます(基本値: YES)。
Cafeウィジェットを表示するように実装した例です。

```objective-c
  /**
   * NAVER Cafe SDKを閉じるときにCafeウィジェットを表示するかどうか決めます。
   */
[NCSDKManager getSharedInstance].showWidgetWhenUnloadSDK = YES;
```

### Cafeウィジェットの実行

Cafeウィジェットを実行するにはstartWidgetメソッドを使用します。

> startWidgetメソッドは、NAVER Cafe SDK 1.7.0から対応。

```objective-c
(void)startWidget;
```

Cafeウィジェットの実行例を示します。

```objective-c
  /**
   * Cafeウィジェットを実行します。
   */
[[NCSDKManager getSharedInstance] startWidget];
```

### Cafeウィジェットを閉じる

Cafeウィジェットを閉じるにはstopWidgetメソッドを使用します。

> stopWidgetメソッドは、NAVER Cafe SDK 1.7.0から対応。

```objective-c
(void)stopWidget;
```

Cafeウィジェットを強制的に閉じる例を示します。

```objective-c
  /**
   * Cafeウィジェットを閉じます。
   */
[[NCSDKManager getSharedInstance] stopWidget];
```

