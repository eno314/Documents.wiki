GCMを実装した際のメモ（2015/06時点）

基本的には[公式のドキュメント](https://developers.google.com/cloud-messaging/android/client) を読みながら実装していけばおｋ

## 1. プロジェクト作成
いつも通りプロジェクトを作成すればおｋ

GCMはAndroid2.2以上じゃないと使えないので、minSDKは2.2以上にする  
(今更2.2に対応する人はそうそう居ないだろうけど。。。)


## 2. GoogleService用の設定ファイル作成
[公式のドキュメント](https://developers.google.com/cloud-messaging/android/client) の`Get a configuration file`の項目にある`GET A CONFIGURATION FILE`のボタンをクリックして、導線に従って項目を入力していき、設定ファイルをダウンロードする。

ダウンロードした設定ファイルは、そのまま特に加筆する必要もなく、GCMを使うモジュールのディレクトリ直下に置く

## 3. 設定ファイルを解析するためのプラグイン設定
プロジェクト直下の`build.gradle`の`dependencies`に下記を追記

```
buildscript {
    ...
    dependencies {
        ...
        classpath 'com.google.gms:google-services:1.3.0-beta1'
        ...
    }
    ...
}
```

設定ファイルを置いたモジュールの`build.gradle`に下記を追記

```
...

apply plugin: 'com.google.gms.google-services'

android {
    ...
}
```

## 4. GooglePlayServiceを使う準備

GCMも使うモジュール（設定ファイルを置いたモジュール）の`build.gradle`の`dependencies`に下記を追記

```
...

dependencies {
    ...
    compile "com.google.android.gms:play-services:7.5.+"
    ...
}
```

## 5. Manifestファイルに必要なパーミッションを追記
```AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />

    <permission
        android:name="applicationPackage.permission.C2D_MESSAGE"
        android:protectionLevel="signature" />
    <uses-permission android:name="applicationPackage.permission.C2D_MESSAGE" />

   ...

</manifest>
```

## 6. GCMを受け取るためのレシーバーを登録
GCMのレシーバーは自分で作る必要は無く、ライブラリのクラスをManifestに登録するだけでおｋ

```AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ... >
    ...

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">

        ...

        <receiver
            android:name="com.google.android.gms.gcm.GcmReceiver"
            android:exported="true"
            android:permission="com.google.android.c2dm.permission.SEND" >
            <intent-filter>
                <action android:name="com.google.android.c2dm.intent.RECEIVE" />
                <category android:name="com.example.gcm" />
            </intent-filter>
        </receiver>

</manifest>
```

## 7. Googleのサーバーからトークンを取得するための処理を追加

[サンプル](https://github.com/eno314/GCMDemo/commit/e7636d52b59c1193a86b1020f9579a264e7ae17f)

## 8. GCMからのメッセージを受け取るためのサービスを実装

[サンプル](https://github.com/eno314/GCMDemo/commit/1349929800321cd2b5cd592433120a9d188d2176)

## 9. GCMへの登録処理実装

[サンプル](https://github.com/eno314/GCMDemo/commit/d3e764f23e0500ba51d0c21e5ee784505cba4c5b)
