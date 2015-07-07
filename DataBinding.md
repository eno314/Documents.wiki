[これ](https://developer.android.com/tools/data-binding/guide.html)

まだbeta時(2015/07/07時点)の時のメモなので注意

## 環境
* AndroidStudio
 * 1.3 (beta)
* buildToolsVersion
 * 23.0.0 rc2

## 準備
プロジェクトルートの`build.gradle`の`dependencies`に以下を追記

```gradle
buildscript {
    ...
    dependencies {
        // buildToolsVersionが 23.0.0rc2 だったら、1.3.0-beta1 ではビルドエラーになる
        classpath "com.android.tools.build:gradle:1.3.0-beta4"
        classpath "com.android.databinding:dataBinder:1.0-rc0"
    }
    ... 
}
```

DataBindを使いたいアプリケーションモジュールの`build.gradle`に以下を追記

```gradle
apply plugin: 'com.android.databinding'
```