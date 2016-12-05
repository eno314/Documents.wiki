SnapshotAPI のまとめ  
https://developers.google.com/awareness/android-api/snapshot-api-overview

## Snapshot API Overview
SnapshotAPIを使用すると、ユーザーの現在の環境に関する情報を取得できる

システムはこれらの値をキャッシュして、迅速に返すことができます。  
データがない場合には、新しい状態値を返すためにセンシングおよび推論が実行される。  
Awareness APIは、パブリックAPIを持つコンテキストタイプの既存のデータ型を返します。  
たとえば、SnapshotApi.getPlaces（）を呼び出すと、PlaceLikelihoodインスタンスのリストが返されます。  
そこから、ユーザーの現在地付近の場所に関するデータを取得できます。

各コンテキスト信号には、対応するSnapshot APIメソッドがあります。  
たとえば、現在検出されているアクティビティを取得するにはこんな感じで書ける

https://github.com/eno314/AwarenessDemo/commit/860902e06c0b721f4da02120518a60a5028a10b1

## Get Snapshot Data
このセクションでは、Snapshot APIを使用して、サポートされている各コンテキストタイプの現在の状態を取得する方法を示します。   
Snapshot APIを使用する前に、アプリをGoogle PlayサービスAPIクライアントに接続する必要があります。  
詳細については、https://developers.google.com/awareness/android-api/get-started

### Get the current activity
getDetectedActivity（）を呼び出すことによって、ユーザーの現在のアクティビティーを取得できます。  
このアクティビティーは、ユーザーの最新の現在のアクティビティーに関する情報を含むActivityRecognitionResultを戻します。  

getDetectedActivity（）メソッドには、com.google.android.gms.permission.ACTIVITY_RECOGNITION権限が必要です。   
AndroidManifest.xmlにこの権限を追加します。  

ユーザーの現在のアクティビティを取得するには：

1. SnapshotApi.getDetectedActivity（）を呼び出し、Google Playサービスクライアントのインスタンスを渡します。
1. ResultCallbackを使用してDetectedActivityResultを取得します。
1. getStatus（）を呼び出して、結果が有効であることを確認します。
1. DetectedActivityResult.getActivityRecognitionResult（）を呼び出すと、ActivityRecognitionResultが返されます。これを使用して、ユーザーの現在のアクティビティのさまざまな側面を取得できます。例えば：
  * 最も可能性の高いアクティビティーのみを取得するには、getMostProbableActivity（）を呼び出します。
  * 確率でランク付けされた最近のアクティビティのリストを取得するには、getProbableActivities（）を呼び出します。
  * getActivityConfidence（）を呼び出して、特定のアクティビティタイプの信頼値を返します。
  * IntentにActivityRecognitionResultが含まれているかどうかを検出するhasResult（）を呼び出します。

次のコード例は、getMostProbableActivity（）を使用して検出された最も可能性の高いアクティビティを取得し、その結果をコンソールに記録する方法を示しています。