9月18日のハンズオンでのコピペ用テキスト置き場

# P.12(ログイン)

https://clova-developers.line.me

# P.15(プロバイダー作成or選択)

https://developers.line.me/console/register/provider/

# P.16（スキルの登録）

サンプルメニュー

# P.17(項目の入力）

|項目|入力内容|
|---|-------|
|タイプ|カスタム|
|Extension ID|（com.あなたのフルネーム.skill.first)など|
|スキル名|サンプルメニュー|
|呼び出し名（メイン）|サンプルメニュー|
|呼び出し名（サブ）|3フルメニュー|
|AudioPlayerの使用|いいえ|
|提供者について|個人 ＞ 欄を埋める。LINE IDは現時点では不要。|

# P.23（スロットの作成）

timezone

# P.24&25（代表語を入力&同義語を入力）

|代表語|同義語|
|---|---|
|朝|朝ご飯, 朝ごはん, 朝御飯, 朝食|
|昼|昼ご飯, 昼ごはん, 昼御飯, 昼食|
|夜|夜ご飯, 夜ごはん, 夜御飯, 晩ご飯, 晩ごはん, 晩御飯, 晩飯|

# P.28（インテントを作成）

MenuIntent

# P.29（サンプル発話を追加）

夜に何を食べたらいい？

# P.31（スロットとの紐付け）

timezone

# P.33（サンプル発話の追加）

夜ご飯を教えて

# P.35（サンプル発話の追加）

* `朝ごはん`を教えろ
* `昼ごはん`でお願い
* `夜ご飯`を教えて
* `朝`

# P.39（Lambda関数作成）

* https://aws.amazon.com/jp/console/
* lambda

# P.41（Lambda関数作成）

|項目|値|
|---|--|
|名前|sample-menu|
|ランタイム|Node.js 8.10|
|ロール|カスタムロールの作成(既存のロールがある方は「既存のロールを選択」を選んでください)|

# P.42（Lambda関数作成）

https://github.com/imajoriri/sample-menu-skill/raw/master/upload.zip

|キー|値|
|---|--|
|applicationId|スキルのExtensionID（スキルの設定画面から確認してください）|

# P.45（API Gatewayの作成）

api

# P.46（API Gatewayの作成）

|キー|値|
|---|--|
|API名|sample-menu-api|
|説明|サンプルメニューのAPIです。|
|エンドポイントタイプ|地域|

# P.47（API Gatewayの作成）

clova

# P.48（API Gatewayの作成）

samlpe-menu

# P.50（API Gatewayの作成）

|キー|値|
|---|--|
|デプロイされるイメージ|新しいステージ|
|ステージ名|prod|
|ステージの説明|production|
|デプロイメントの説明|first release|

# P.55（ブラウザでテスト）

夜ご飯を教えて

# P.57(チャンネルを作成）

https://developers.line.me/console/

# P.58（項目を入力）

|項目|有力内容|
|---|---|
|アプリアイコン画像|お好きな画像をお使いください（特に何もしなくても大丈夫です。）|
|アプリ名|サンプルメニュー|
|アプリ説明|メニューを通知します。|
|プラン|Developer Trial|
|大業種|ご自身に合わせてお選びください|
|小業種|ご自身に合わせてお選びください|
|メールアドレス|ご自身に合わせてお選びください|

# P.59(環境変数を設定)

|キー|値|
|---|--|
|channelAccessToken|メモしたアクセストークン|

# P.66

https://clova-developers.line.me/guide/#/Design/Design_Guideline_For_Extension.md#Precautions
