### 1. 라이브러리 추가
PLUG LIVE SDK를 사용하려면 XCode에서 다음과 같이 개발 환경을 설정합니다.

1. **Build Phases**의 **Link Binary With Libraries**에 추가한다.
- NaverCafeSDKLive.framework (샘플 프로젝트에 포함)

2. **Build Phases**의 **Link Binary With Libraries**
- AVKit.framework
- AVFoundation.framework

3. **General**의 **Embdded Binaries**
- KaleidoCore.framwork (샘플 프로젝트에 포함)

### 2. 프로젝트 설정

1. LIVE 기능 사용시 필요한 권한
PLUG SDK LIVE 기능 사용시 필요한 권한을 info.plist에 추가한다.
- Privacy - Camera Usage Description
- Privacy - Photo Library Usage Description
- Info.plist 
````
…
	<key>LSApplicationQueriesSchemes</key>
	<array>
		<string>navercafe</string>
	</array>
	<key>LSRequiresIPhoneOS</key>
	<true/>
	<key>NSAppTransportSecurity</key>
	<dict>
		<key>NSAllowsArbitraryLoads</key>
		<true/>
	</dict>
	<key>NSCameraUsageDescription</key>
	<string>camera</string>
	<key>NSPhotoLibraryUsageDescription</key>
	<string>photo</string>
	<key>UIApplicationExitsOnSuspend</key>
…
````