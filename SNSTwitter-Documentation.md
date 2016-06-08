## Getting Started

### Requirements

SNSTwitter provides a simple way to link your application with Twitter's functionalities. So, this library contains a reference to the STTwitter library to use Twitter web API.

However, to use Twitter integration, you must have a Twitter application which will be linked to your project. If you haven't, go to [Twitter](https://apps.twitter.com/) to create and configure the application.

Moreover the SNSTwitter library is only compatible for iOS 8 and above versions.


### Installation

For installation, you can clone this project or use CocoaPods :

```
pod 'SNSSocial/Twitter', '~> 1.3.2'
```

### Project configuration

**Configure the .plist**

Before to start using the SDK you must configures the .plist of your xcode project to linked it with your Twitter application.

1. Add a key called 'TwitterAPIKey' and set as value the API Key of your Twitter application.
2. Add a key called 'TwitterAPISecret' and set as value the API Secret of your Twitter application.
3. Add a key called 'TwitterCallBackScheme' and set as value : "tw-" + your Twitter API Key + "://twitter_access_tokens/"
4. Add an item in the array key 'URL types'. In this item add :
	- an array called 'URL Schemes' with a first item with value : "tw-" + your Twitter API Key
	- the key 'URL Identifier' and set the bundleId of your application
	
**Prepare your App Delegate**

The SDK is now ready, therefore you can link your application delegate to Twitter. For that, complete the openURL methods like the following code :

```
#import <SNSTwitter.h>


- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
    NSString *stringUrl = [url absoluteString];
    if ([stringUrl hasPrefix:@"tw-"])
    {
        [SNSTwitter openURL:url];
    }
    
    return NO;
}
```

## Start Coding

Your application is now ready to use all SNSTwitter functionalities. It's include login/logout and tweets sharing methods.

**Sample login**

```
[SNSTwitter loginWithCompletionBlock:^(id result, NSError *error)
{
	if (error != nil)
    {
    	// Display error
	}
}];
 ```
 
**Sample logout**

```
if ([SNSTwitter isLogged])
{
	[SNSTwitter logout];
}
 ```


**Sample link sharing with dialog feed**
(This methods logs the user if needed)

```
[SNSTwitter postTweetWithMessage:@"Tweet with SNS"
        fromParentViewController:self
                      completion:^(id result, NSError *error)
{
	if (error != nil)
    {
    	// Display error
    }
}];
```

**Sample request for username**
(This methods logs the user if needed)

```
[SNSTwitter retrieveUserNameWithCompletionBlock:^(id result, NSError *error)
{
    if (result != nil)
    {
         NSString *username = (NSString *)result;
    }
}];
```