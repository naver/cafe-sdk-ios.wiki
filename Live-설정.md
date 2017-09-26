### 1. iOS SDK 사용시 필요한 권한
Privacy - Camera Usage Description

Privacy - Photo Library Usage Description



### 2. iOS SDK 3.0.0 추가 System Libraries
AVKit.framework

AVFoundation.framework



### 3. iOS SDK 3.0.0 추가 Thirdparty Libraries
XCode > General > Embdded Binaries 

KaleidoCore.framwork 추가 (Unity Package 에 포함되어 있습니다.)


### 4. Info.plist 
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