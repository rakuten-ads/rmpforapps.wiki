# UI Guide
This guide is User Interface Guideline to integrate RMP for Apps Native Version SDK([Android](https://github.com/rakuten-ads/Rakuten-Reward-Native-Android), [iOS](https://github.com/rakuten-ads/Rakuten-Reward-Native-iOS)).

## About Guideline
Native Reward SDK provides mission related APIs to implement User Info, Login, Mission, Achieve Mission, Claim Points.

(2021/02) If you use Taiwan Region setting, we don't provide Point Exchange API, so please use built in UI for Point Exchange.

Developers can customize UI using those APIs.
(SDK provides built in User Interface, too)

This Guideline explains required User Interface to start RMP for Apps

## UI
1. Can join Reward SDK Mission
2. Rakuten Membership Login 
3. Rakuten Reward Top (member info etc...)
4. Active Mission List
5. Unclaim Mission Point List
6. Point Claim / Show Advertisement
7. Others(Settings)
8. Mission Achievement Banner

### Rakuten Reward SDK Portal
1. Application is required to use Rakuten Reward function
2. Need agreement to use Rakuten Reward
Please prepare flow to get agreement from users

### Rakuten Membership Login
To join Rakuten Reward Mission, the user needs to login as Rakuten Member.
SDK provides Login page for developers.
Unfortunately, this part is not customizable. Please use built in function

### Rakuten Reward Top
Rakuten Member information(point, member name), Reward SDK point info etc...

### Active Mission List 
Users can check active mission list
This mission list is from Reward Developer portal


### Unclaim Mission Point List
The page to show Achieved Mission(Unclaim Point)
If users press achievement button, they can get points with claim UI
This UI required to show each achievement items (Use API responses)

### Point Claim / Advertisement
Advertisement part is not customisable 
To tap close button, can close claim UI

### Others
Show point history (3 months)

Japan Region
* Terms and Conditions(https://reward.rakuten.co.jp/tos/）
* Privacy Policy(https://reward.rakuten.co.jp/privacy)
* Help Page(https://biz.reward.faq.rakuten.net/s/)

Taiwan Region
* Terms and Conditions(https://reward.rakuten.co.jp/tos/）
* Privacy Policy(https://reward.rakuten.co.jp/tw/privacypolicy.html)
* Help Page(https://reward.faq.rakuten.net/tw/s/)

※ SDK Provides API to show Terms and Condition, Privacy Policy, and Help Page using built in browser.


### Mission Achievement UI
Developer can customize mission achievement notification.
When the user taps achievement UI, to call claim API provided by SDK, can jump SDK Portal Claim page directly.
(When you use custom UI, need to select custom type from Reward SDK dashboard)

### Others
We did not support Dark Mode for iOS
Developer can decide to provide portrait and landscape UI
Built in UI support both orientations.