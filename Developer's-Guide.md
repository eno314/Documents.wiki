[AwarenessAPI](https://github.com/eno314/Documents/wiki/Awareness-API)

Developer's Guide のまとめ
https://developers.google.com/awareness/overview

## Overview

### What is the Awareness API? 
Awareness APIには、位置、天気、ユーザーのアクティビティ、近くのビーコンなど、7種類のコンテキストが公開されている
これらのコンテキスト信号を組み合わせてユーザーの現在の状況を推測し、この情報を使用してカスタマイズされた体験を提供することができる
（たとえば、ユーザーがヘッドフォンを差し込み、ジョギングを開始したときにプレイリストを提案する等）

### Awareness API benefits（メリット）
* 実装の容易性、アプリケーションに単一のAPIを追加するだけ
* コンテキストデータの改善されていて、例えば、高度なアルゴリズムを使用して、ユーザーの活動を高い精度で判断します。
* バッテリ寿命とデータ使用率への影響を自動的に最適に管理してくれる

### Fences and snapshots
* Fence API
  * ユーザーの現在の状況をアプリに通知してくれる
  * 通知されるのはコンテキスト条件の組み合わせが満たされたとき
  * フェンスが登録されると、フェンスAPIはアプリ実行中でなくてもアプリケーションにコールバックを送信できます。
* Snapshot API
  * アプリがユーザーの現在のコンテキストに関する情報をリクエストできる
 
### Context types
コンテキストは、Awareness APIの中心にあります。
状況データには、場所（緯度/経度）、場所（家庭、仕事場、コーヒーショップ）、アクティビティ（歩行、運転）などのセンサー由来のデータが含まれます。 これらの基本信号は、より具体的にユーザの状況を推定するために組み合わせることができる。

現在Awareness APIによって提供されている基本的なコンテキストタイプ

* Time
  * Current local time
* Location
  * Latitude and longitude
* Place
  * Place, including place type
* Activity
  * Detected user activity (walking, running, biking)
* Beacons
  * Nearby beacons (including namespace, type, and content)
* Headphones
  * Are headphones plugged in?
* Weather
  * Current weather conditions

## Signup and API Keys
Google Awareness APIの使用を開始する前に必要なこと

### Overview
Google Awareness APIを使用するには、アプリにGoogleAPIキーを追加する必要がある
取得手順の概要は以下

1. アプリの証明書に関する情報を取得
2. GoogleDevelopersConsoleにプロジェクトを登録し、プロジェクトのサービスとしてUser Context APIを追加します。
3. キーを要求します。
4. アプリマニフェストに要素を追加して、アプリケーションにキーを追加します。

### Find your app's certificate information
APIキーは、SHA-1fingerprintと呼ばれる短い形式のアプリのデジタル証明書に基づいている
開発用とリリース用のものがある

* 開発用
  * Android SDKツールは、デバッグビルドを行うと自動的にこの証明書を生成される
  * テスト中のアプリでのみこの証明書を使用するため、デバッグ証明書で署名されたアプリを公開はダメ。

* リリース用
  * Android SDKツールは、リリースビルドを行うときにこの証明書を生成される
  * keytoolプログラムを使用してこの証明書を生成することもでる

以下の手順に従って、-vパラメーターを指定したkeytoolプログラムを使用して証明書のSHA-1フィンガープリントを表示します。
Keytoolの詳細については、Oracleのマニュアルを参照してください。  

* デバッグ
  * https://developers.google.com/awareness/android-api/get-a-key#debug-cert
* リリース
  * https://developers.google.com/awareness/android-api/get-a-key#release-cert

### Get an API key from the Google Developers Console
https://developers.google.com/awareness/android-api/get-a-key#get_an_api_key_from_the_console_name

### Activate Additional APIs
placesのAPIを使いたい場合はPlacesAPIforAndroid
beaconsのAPIを使いたい場合はNearbyMessagesAPI を有効にする

## セットアップ
* API KEY の追加
  * https://developers.google.com/awareness/android-api/get-started#add_your_api_key
  * https://github.com/eno314/AwarenessDemo/commit/8023e863da0ae179ef38dcd1b526f23fb13cca0f
* パーミッションの追加
  * https://developers.google.com/awareness/android-api/get-started#declare_android_permissions_in_androidmanifestxml
  * https://github.com/eno314/AwarenessDemo/commit/2e50af1a344ba197d175a58cdba92ea524846743
* AwarenessAPIに接続する
  * https://developers.google.com/awareness/android-api/get-started#connect_to_the_awareness_api
  * https://github.com/eno314/AwarenessDemo/commit/083335c58117504b7b702f71c42ccbb778e9d7a3

## ベストプラクティス
* ユーザーの期待に留意する、ユーザーが期待しないことはやらない
* ユーザーに関連する通知のみを行う
* 過度にFenceを登録したり、過度にSnapShotリクエストをしない。バッテリー効率が悪くなる
* データやクリーンアップ操作の同期化など、時間の影響を受けないタスクをアプリケーションで実行する必要がある場合は、JobSchedulerAPIを使用するこ


