# Target Customers
TW region developers.  
Reward SDK has region setting. If your app use TW region. Please read this documentation.

## Background
Reward SDK Native uses Programatic Ads. 
Programatic Ads requires some preparation to enhance advertisement optimization using advertisement common technology.<br>
We recommend to support app-ads.txt to prepare for publishers.

## What is required actions
1. Prepare app-ads.txt, and ads.txt for SSP (SDK team prepare this file)
<br>If your service already had this, please merge it
2. Put this file under your web page domain (app web page domain)
<br>Example)  https://www.rakuten.co.jp   →   https://www.rakuten.co.jp/app-ads.txt    https://www.rakuten.co.jp/ads.txt  
Please check your developer's website.

3. Please inform following information to SDK team 

|  Item name  |  What?  | Example |
| ---- | ---- | ---- |
|  Bundle name (iOS)  |  Bundle ID for iOS (app identifier)  | jp.co.rakuten.reward.RewardSDKiOSApp |
|  App package name (Android)  |  App package (use in google store)  | jp.co.rakuten.reward.RewardSDKAndroidApp |
| Application Name | Application name usually use | 樂天 |

4. Change codes (add some information from Reward SDK API)


### app-ads.txt, ads.txt
This is for SSP and DPS, DPS read this data and understand app details.<br>
It's better to use this to improve advertisement performance. For more details, please check iAB or Google web page.

**Expected file (Please use following)**
```
# Partners Domain
inventorypartnerdomain=reward.rakuten.co.jp
# Pubmatic
pubmatic.com, 159615, RESELLER, 5d62403b186f2ace
```

## Reward SDK API
This function supports from ver 2.1.0 both iOS and Android.
 
|    |  What info?  | Example |
| ---- | ---- | ---- |
| appDomain | Application Domain(Page top etc...)  | https://reward.rakuten.co.jp |
| storeUrl | Google Play, iTunes Store(App Store) URL | Android : https://play.google.com/store/apps/details?id=jp.co.rakuten.android <br> iOS : https://apps.apple.com/jp/app/%E6%A5%BD%E5%A4%A9%E5%B8%82%E5%A0%B4/id419267350?l=en |


### Block Specific domain Ads
There are some cases not to show specific ads for example, competitor.

In this case  you can add it to Block Domain

**Android**
```kotlin
RakutenRewardAdConfiguration.addBlockDomain("www.example.com")
```

**iOS**
```swift
RakutenRewardAdConfiguration.addBlockCategory("www.example.com")
```






 