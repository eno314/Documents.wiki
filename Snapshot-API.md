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
