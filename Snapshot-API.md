SnapshotAPI のまとめ  
https://developers.google.com/awareness/android-api/snapshot-api-overview

## Snapshot API Overview
SnapshotAPIを使用すると、ユーザーの現在の環境に関する情報を取得できる

## Get Snapshot Data
各コンテキストタイプの現在の情報を取得する方法

Snapshot APIを使用する前に、アプリをGoogle PlayサービスAPIクライアントに接続する必要がある

### Get the current activity
getDetectedActivity（）を呼び出すことによって、ユーザーの現在のアクティビティーを取得できる  
com.google.android.gms.permission.ACTIVITY_RECOGNITION権限が必要  

#### 取得手順

1. SnapshotApi.getDetectedActivity（）を呼び出し、Google Playサービスクライアントのインスタンスを渡します。
1. ResultCallbackを使用してDetectedActivityResultを取得します。
1. getStatus（）を呼び出して、結果が有効であることを確認します。
1. DetectedActivityResult.getActivityRecognitionResult（）を呼び出すと、ActivityRecognitionResultが返されます。これを使用して、ユーザーの現在のアクティビティのさまざまな側面を取得できます。例えば：
  * 最も可能性の高いアクティビティーのみを取得するには、getMostProbableActivity（）を呼び出します。
  * 確率でランク付けされた最近のアクティビティのリストを取得するには、getProbableActivities（）を呼び出します。
  * getActivityConfidence（）を呼び出して、特定のアクティビティタイプの信頼値を返します。
  * IntentにActivityRecognitionResultが含まれているかどうかを検出するhasResult（）を呼び出します。

#### 実装例  
https://github.com/eno314/AwarenessDemo/commit/860902e06c0b721f4da02120518a60a5028a10b1

### Get nearby beacons
近くのビーコンに関する情報の取得

android.permission.ACCESS_FINE_LOCATION のパーミッションが必要

Google Developers ConsoleプロジェクトのNearby Messages APIを有効にする必要がある

APIレベル18（Jelly Bean）以上のみサポート  
以前のバージョンを実行しているデバイスから呼び出した場合、getStatus（）はステータスコードAPI_NOT_AVAILABLEを返す

#### 取得手順
1. 権限が許可されているかどうかを確認（もし許可されていなかったらユーザーに許可を取る）
1. BeaconState.TypeFilterを定義する。namespaceとtypeを指定して、条件と一致したビーコンだけを返すようにする。
1. SnapshotApi.getBeaconState（）を呼び出す
1. ResultCallbackを使用してBeaconStateResultを取得する
1. getStatus（）を呼び出して、結果が有効であることを確認する
1. BeaconStateResult.getBeaconState（）を呼び出して、ビーコン状態を返します
1. BeaconState.BeaconInfoを取得するには、BeaconState.getBeaconInfo（）を呼び出す

### Get headphone state
ヘッドフォンがデバイスに接続されているかどうかを取得する

#### 取得手順
1. SnapshotApi.getHeadphoneState（）を呼び出す
1. ResultCallbackを使用してHeadphoneStateResultを取得
1. getStatus（）を呼び出して、結果が有効であることを確認
1. HeadphoneStateResult.getHeadphoneState（）を呼び出して、ヘッドホンの状態を取得
1. HeadphoneState.Stateを取得するには、HeadphoneState.getState（）を呼び出す。この値は、PLUGGED_INまたはUNPLUGGEDのいずれかになる

### Get location
SnapshotApi.getLocationSnapshot（）を呼び出すことで、ユーザーの現在地（緯度/経度）を取得できる  
次に、getLocation（）を呼び出して、現在の位置情報を持つLocationを取得できる

`android.permission.ACCESS_FINE_LOCATION`の権限が必要

#### 取得手順
1. 権限が許可されているかどうかを確認（もし許可されていなかったらユーザーに許可を取る）
1. SnapshotApi.getLocation（）を呼び出す
1. ResultCallbackを使用してLocationResultを取得
1. getStatus（）を呼び出して、結果が有効であることを確認
1. LocationResult.getLocation（）を呼び出して、現在のLocationを取得

### Get nearby places
近くの場所のリストを取得できる

PlacesResult.getPlaceLikelihoods() を使うと現在地の最適な場所をランク付けしてリストにしてくれる

android.permission.ACCESS_FINE_LOCATION のパーミッションが必要

Google Developers ConsoleプロジェクトのGoogle Places API for Androidを有効にする必要がある

#### 取得手順
1. 権限が許可されているかどうかを確認（もし許可されていなかったらユーザーに許可を取る）
1. SnapshotApi.getPlaces（）を呼び出す
1. ResultCallbackを使用してPlacesResultを取得する
1. getStatus（）を呼び出して、結果が有効であることを確認
1. PlaceLikelihoodインスタンスのListを返すには、PlacesResult.getPlaceLikelihoods（）を呼び出す

### Get weather
現在地の気象条件を取得する

android.permission.ACCESS_FINE_LOCATION のパーミッションが必要

#### 取得手順
1. 権限が許可されているかどうかを確認（もし許可されていなかったらユーザーに許可を取る）
1. SnapshotApi.getWeather（）を呼び出す
1. ResultCallbackを使用してWeatherResultを取得
1. getStatus（）を呼び出して、結果が有効であることを確認
1. WeatherResult.getWeather（）を呼び出す