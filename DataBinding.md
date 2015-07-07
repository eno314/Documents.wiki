[これ](https://developer.android.com/tools/data-binding/guide.html)

2015/07/07時点のメモ

まだbeta時の時のメモなので注意してください

## 準備
上記の公式通りにプロジェクトルートの`build.gradle`の`dependencies`に以下を追記

```
buildscript {
    ...
    dependencies {
        classpath "com.android.tools.build:gradle:1.3.0-beta1"
        classpath "com.android.databinding:dataBinder:1.0-rc0"
    }
    ... 
}

したら早速ビルドエラーになる。。。


```