## 初始化设置

添加运行NAVER Cafe SDK所需要的开发环境设置与初始化设置。

### 1. 项目设置

使用NAVER Cafe SDK，在Xcode需要设置以下开发环境。

1. Naver账号登陆在应用程序注册时输入的URL Scheme登记到项目。
2. 使用Naver账号将登陆库和AFNetworking库添加到项目。
3. 在**Build Settings**的**Other Linker Flags**设置**-ObjC**选项。
4. 在**Build Phases**d**的Link Binary With Libraries**添加以下库。添加库的**Status**设置为**Required**。
  − MobileCoreServices.framework  
  − SystemConfiguration.framework  
  − MediaPlayer.framework  
  − AVFoundation.framework  
  − CoreMedia.framework  
  − AssetsLibrary.framework  
  − Security.framework  
  − ImageIO.framework  
  − QuartzCore.framework  
5. 在**Build Phases**d**的Link Binary With Libraries**添加**ReplayKit.framework**库。**Status**设置为**Optional**。

### 2. NAVER Cafe SDK 初始化

以下格式将NAVER Cafe SDK初始化。客户端ID和客户端密钥是Naver账号登陆注册应用程序后获得的值。

```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
   /**
     * 使用Naver账号登陆在开发者中心获得的信息将NAVER Cafe SDK初始化。
     * 呼叫Glink其他方法前，一定要先初始化。
     * 开发者中心: https://nid.naver.com/devcenter/main.nhn
     */
    [[NCSDKManager getSharedInstance] setNaverLoginClientId:@"197CymaStozo7X5r2qR5"
                                     naverLoginClientSecret:@"evCgKH1kJL"
                                                     cafeId:28290504];
...
}
```

以下方式设置应用程序代理，完成Naver账号登陆就会在NAVER Cafe SDK设置登陆信息。

```objective-c
//AppDelegate
#import <NaverCafeSDK/NCSDKLoginManager.h>
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation { //使用Naver账号，将登陆信息设置到登录个体。
return [[NCSDKLoginManager getSharedInstance] finishNaverLoginWithURL:url];
}
```
