## Connect Game ID with NAVER Cafe ID

Connects user's game ID with NAVER Cafe ID. The list of connected IDs can be found in the Community Settings page.

Use the syncGameUserId: method to implement this functionality.

```objective-c
(void)syncGameUserId:(NSString *)gameUserId;
```

The following code shows an example of how to connect user's game ID with NAVER Cafe ID.

```objective-c
/*
 Connect user's game ID with NAVER Cafe ID.
 */
[[NCSDKManager getSharedInstance] syncGameUserId:@"game ID"];
```

> **setGameUserId: Method as Deprecated**  
> The setGameUserId: method has been deprecated from the NAVER Cafe SDK 1.7.0.  
> ~~`(void)setGameUserId:(NSString *)gameUserId fieldName:(NSString *)fieldName`~~
