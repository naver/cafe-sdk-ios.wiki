## 关联游戏ID

可以将用户游戏账号和cafe账号进行关联管理。关联的游戏账号和cafe账号目录可以在cafe管理菜单中确认。
将游戏账号与cafe账号关联，可以使用syncGameUserId: 方法。

```objective-c
(void)syncGameUserId:(NSString *)gameUserId;
```

以下是游戏账号和cafe账号进行关联的举例。

```objective-c
/*
 关联Naver账号和游戏用户账号。
 */
[[NCSDKManager getSharedInstance] syncGameUserId:@"用户游戏账号"];
```

> **setGameUserId: 方法**  
> setGameUserId: 方法从NAVER Cafe SDK 1.7.0删除。 
> ~~`(void)setGameUserId:(NSString *)gameUserId fieldName:(NSString *)fieldName`~~
