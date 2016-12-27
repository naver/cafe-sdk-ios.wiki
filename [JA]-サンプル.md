## サンプルプロジェクトの実行

1. XCodeで**sample/navercafesdk-sample-ios**フォルダ内のプロジェクトを開きます。
2. プロジェクトをビルドします。
3. アプリでNAVER Cafe SDKが正常に実行することを確認します。

## プロジェクト設定

サンプルプロジェクトでは、NAVER Cafe SDKの実行に必要な開発環境設定と初期化設定が含まれています。

### 設定確認

NAVER Cafe SDKを使用するときにXcodeで開発環境を設定する方法は、以下のとおりです。

1. NAVER Loginへアプリ登録時に入力したURL Schemeをプロジェクトに登録します。
2. NAVER LoginライブラリとAFNetworkingライブラリをプロジェクトに追加します。
3. **Build Settings**の**Other Linker Flags**に**-ObjC**オプションを設定します。
4. **Build Phases**の**Link Binary With Libraries**に次のライブラリを追加します。追加したライブラリの**Status**は、**Required**で設定します。  
  − MobileCoreServices.framework  
  − SystemConfiguration.framework  
  − MediaPlayer.framework  
  − AVFoundation.framework  
  − CoreMedia.framework  
  − AssetsLibrary.framework  
  − Security.framework  
  − ImageIO.framework  
  − QuartzCore.framework  
5. **Build Phases**の**Link Binary With Libraries**に**ReplayKit.framework**ライブラリを追加します。**Status**は、**Optional**で設定します。

### NAVER Cafe SDKの初期化

以下のようにNAVER Cafe SDKの初期化を行います。クライアントIDとクライアントシークレットは、NAVER Loginにアプリを登録して得た値です。

```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
   /**
     * NAVER Loginデベロッパーセンターから取得した情報を使ってNAVER Cafe SDKの初期化を行います。
     * Glinkの別のメソッドを呼び出す前に必ず初期化を行わなければなりません。
     * デベロッパーセンター: https://nid.naver.com/devcenter/main.nhn
     */
    [[NCSDKManager getSharedInstance] setNaverLoginClientId:@"197CymaStozo7X5r2qR5"
                                     naverLoginClientSecret:@"evCgKH1kJL"
                                                     cafeId:28290504];
...
}
```

アプリデリゲートを設定してNAVER IDでのログインができたら、NAVER Cafe SDKにログイン情報が設定されます。

```objective-c
//AppDelegate
#import <NaverCafeSDK/NCSDKLoginManager.h>
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation { //ログイン情報をNAVER Loginオブジェクトに設定します。
    return [[NCSDKLoginManager getSharedInstance] finishNaverLoginWithURL:url];
}
```

NAVER Cafe SDK画面を開始するにはNAVER Cafe SDKビューコントローラを設定し、presentMainViewControllerメソッドを実行します。

```objective-c
    [[NCSDKManager getSharedInstance] setParentViewController:self];
    [[NCSDKManager getSharedInstance] presentMainViewController];
```

