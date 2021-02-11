# UI Guide
This guide is User Interface Guideline to integrate RMP for Apps Native Version SDK([Android](https://github.com/rakuten-ads/Rakuten-Reward-Native-Android), [iOS](https://github.com/rakuten-ads/Rakuten-Reward-Native-iOS)).

## About Guideline
Native Reward SDK provides mission related APIs to implement User Info, Login, Mission, Achieve Mission, Claim Points.

(2021/02) If you use Taiwan Region setting, we don't provide Point Exchange API, so please use built in UI for Point Exchange.

Developers can customize UI using those APIs.
(SDK provides built in User Interface, too)

This Guideline explains required User Interface to start RMP for Apps

## UI
1. Rakuten Reward SDK Portal
2. 楽天会員ログイン
3. 楽天リワードTOP
4. ミッションリスト
5. ポイント未獲得ミッションリスト
6. ポイント獲得／広告配信
7. その他画面
8. ミッション達成通知バナー
9. その他注意点

### Rakuten Reward SDK Portal
1. アプリ内に楽天リワードへの導線を設置頂く必要があります
2. 楽天リワード初回参加時にユーザから楽天リワードの利用規約同意を取得して頂く必要があります
(リワード参加前に規約同意を得るフローをご用意ください。（ポップアップ、パブリッシャー様側の利用規約に追記など)


### 楽天会員ログイン
リワードミッション初回参加時やユーザが一度ログアウトした場合、楽天会員ログインが必要です
枠内のログイン画面は楽天共通画面となるためカスタマイズ不可となります

-- Image --

### 楽天リワードTOP
会員情報、ポイント情報やリワードに関するお知らせを確認するページです



### ミッションリスト
ユーザがアプリ内で開催されているミッション内容やミッションの達成状況を確認できるページです
リワード管理画面上で設定したミッション内容の情報が表示されます



### ポイント未獲得ミッションリスト
ミッション達成済／ポイント未獲得のミッションが表示されるページです
「獲得」ボタンを押すと広告が配信されポイントがユーザに付与されます
ユーザは達成済ミッションごとにポイント獲得のアクションを実行する必要があります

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