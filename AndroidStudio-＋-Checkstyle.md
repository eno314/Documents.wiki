# 目的
プログラムの質を最低限担保させるためにCheckstyleをAndroidStudioに入れる

# 環境
AndroidStudio - 1.1.0

# プラグイン導入
1. メニューの AndroidStudio > Preferences... を選択
2. IDE Settings の Plugins 内で、`Browse Repositories`を選択
3. `CheckStyle`と入力して、一番上辺りに出てくる`CheckStyle-IDEA`をインストール
4. AndroidStudioを再起動

# 設定ファイル作成

[サンプル](https://github.com/eno314/Documents/blob/master/checkstyle_sample.xml)

> **TODO**  
> 使いながら調整する

# 設定ファイルをプロジェクトで使う
1. AndroidStudioでプロジェクトを開き、作成した設定ファイルを適当な場所に置く 
    * `[PROJECT_ROOT]/config/checkstyle/`など
2. メニューの AndroidStudio > Preferences... を選択
3. ProjectSettings の CheckStyle 内で、`Configuration File`の`＋`を選択
4. Descriptionは適当に埋め、`Use a local CheckStyle file`を選択して、作成した設定ファイルを読み込ませる
5. Activeにチェックを入れる

# コマンドラインから実行
[参考](http://qiita.com/usamao/items/beadc631056d7815e788#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%A7%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)