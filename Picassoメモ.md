画像のダウンロードなどをうまいことやってくれるライブラリ

http://square.github.io/picasso/

# ダウンロード
仕様するモジュール内の build.gradle の dependenciesに以下を追記

```
compile 'com.squareup.picasso:picasso:2.5.0'
```

# 使い方
基本的には以下のように書けば問題なさそう

```
Picasso.with(context)
        .load(imageUrl)
        .fit()
        .centerCrop()
        .into(imageView);
```

* load の引数に表示させたい画像のurlを指定
* into の引数に画像を表示させるImageViewを指定
* fit は指定したImageViewのサイズに合わせて画像をリサイズしてくれる
* centerCrop をつけるとアスペクト比を保ったまま画像をリサイズしてくる

超カンタン！ 超ベンリ！！

# キャッシュ
調査中...

あんまり気にしなくても勝手にキャッシュしてくれるっぽい？