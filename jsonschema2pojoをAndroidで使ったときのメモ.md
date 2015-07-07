JSONをPOJOに変換してくれる[jsonschema2pojo](http://www.jsonschema2pojo.org/)を使ってみた時のメモ

# 使い方
サイトにアクセスすればサンプルが入力されているので、同じように入力していく。

GoogleFeedAPI（記事取得）用に作った時はこんな感じ<br>`Source type`のチェックは`JSON`に変更

```
{
  "responseData":{
    "feed": {
      "feedUrl": "string",
      "title": "string",
      "link": "string",
      "author":"string",
      "description":"string",
      "type":"string",
      "entries":[
        {
          "title": "string",
          "link": "string",
          "author":"string",
          "publishedDate":"string",
          "contentSnippet":"string",
          "categories":["string"]
        }
      ]
    }
  }
}
```

あとはJarを落としてくるなり、Previewからコピペするなりすればおｋ

# Android Studioで使う際のメモ
必要なライブラリがいくつかあった。

使いたいモジュールのbuild.gradleのdependenciesに以下を追記

```
compile 'com.fasterxml.jackson.core:jackson-core:2.+'
compile 'com.fasterxml.jackson.core:jackson-databind:2.+'
compile 'org.glassfish:javax.annotation:10.+'
```

これで警告は消えるが、これだけだとビルド時にエラーが起きる。。。

LICENSE, NOTICE が重複していてビルドエラーが発生するらしい（[参考](http://seesaawiki.jp/w/bokkuri_orz/d/Android%20Studio%20-%20%A5%D3%A5%EB%A5%C9%B4%D8%CF%A2)）

以下を使いたいモジュールのbuild.gradleのandroid内に追記

```
packagingOptions {
    exclude 'META-INF/LICENSE'
    exclude 'META-INF/NOTICE'
}
```
