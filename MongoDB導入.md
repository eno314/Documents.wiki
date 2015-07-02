MongoDBの導入手順  
  
[公式サイト](http://www.mongodb.org/)  
  
# yumにリポジトリ追加  
> sudo su  
> vim /etc/yum.repos.d/10gen.repo  
```  
[10gen]  
name=10gen Repository  
baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64  
gpgcheck=0  
enabled=1  
```  
> yum update  

# インストール  
  
> yum install mongo-10gen mongo-10gen-server  
> 
> // 起動  
> service mongod start  
> chkconfig mongod on  
>   
> // 確認  
> mongo --version  
> MongoDB shell version: 2.4.5  

# 設定

## 外部から接続できるようにする
```
// $ sudo sudo vim /etc/mongodb.confで 編集
bind_ip=127.0.0.1 → bind_ip=0.0.0.0
```

## ポートの変更
```
// $ sudo sudo vim /etc/mongodb.confで 編集
#port=27017 → port=[好きなポート番号]
```

## 管理画面を有効にする
```
# httpinterface=true → httpinterface=true
```
  
# 操作方法  
  
## 基本  
```
// ログイン
$ mongo
  
// ログアウト
> exit

// mongo内ではjavascriptが書ける
> var x = 5;
> x;
> 5 
> new Date();
> ISODate("2013-07-07T08:58:39.460Z")
```
  
## DB操作   
``` 
> // db一覧表示
> show dbs

> // 使用するdbの選択
> use hogehoge

> // db作成
> use hugahuga
  # (存在しないdbをuseするだけでOK)
  # (実際に作られるのはコレクションが作られてから)

> // コレクション作成
> db.createCollection( 'hogehuga' );

> // 操作コマンド一覧表示  
> db.help();  

> // DBの情報表示  
> db.stats();

> // DBの削除
> db.dropDatabase();  
```

## ユーザー追加
addUserはdeprecatedになった模様

createUserを使う [参考](http://qiita.com/y-hara/items/83a86655bba48dc8b140)

## コレクション操作  
> use blog_app;  
>   
> // コレクションの作成  
> db.createCollection( 'posts' );  
> db.createCollection( 'users' );  
>   
> // コレクション一覧表示  
> show collections;  
>   
> // コレクション削除  
> db.users.drop();  
>   
> // コレクション名変更  
> db.posts.renameCollection("entries");  
>   
> show collections;  
  
## ドキュメント操作  
> // データの格納  
> db.users.insert({"name":"taguchi","email":"taguchi@gmail.com"});  
>   
> // 一覧表示  
> db.users.find();  
>   
> // 同じ形でなくても登録できる  
> db.users.insert({"name":"fkoji","lang":["php","ruby"]});  
> db.users.find();  
>   
> // 削除  
> db.users.remove();  
> db.users.find();  
>   
> // javasctiptを直接書けるので、以下のように一気にデータを入れることも可能  
```  
for ( var i=0; i< 10; i++ ) {  
    db.users.insert( {  
        "name" : "user"+i,  
        "team" : i%3,  
        "score": Math.floor( Math.random()*100 )  
    } );  
}  
```  
  
## 抽出方法  
> // 全件抽出  
> db.users.find();  
>   
> // team=0  
> db.users.find( { "team": 0 } );  
>   
> // team=0 で nameだけ抽出  
> db.users.find( { "team": 0 }, { "name": true } );  
>   
> // team!=0  
> db.users.find( { "team": { $ne: 0 } } );  
>   
> // score > 40  
> db.users.find( { "score": { $gt: 40 } } );  
>   
> // socre >= 40  
> db.users.find( { "score": { $gte: 40 } } );  
>   
> // socre < 80  
> db.users.find( { "socre": { $lt: 80 } } );  
>   
> // score <= 80  
> db.users.find( { "score": { $lte: 80 } } );  
>   
> // score > 40 && score < 80  
> db.users.find( { "score": { $gt: 40, $lt: 80 } } );  
>   
> // 正規表現  
> db.users.find( { "name": { $regex:/user-[0-5]/i } } );  
>   
> // scoreの昇順で並び替え  
> db.users.find().sort( { "score": 1 } );  
>   
> // scoreの降順で並び替え  
> db.users.find().sort( { "score": -1 } );  
>   
> // １番目の要素だけ  
> db.users.findOne();  
>   
> // ３番目の要素まで  
> db.users.find().limit(3);  
>   
> // 2番目から３つ要素を取得  
> db.users.find().skip(2).limit(3);  
>   
> // カウント  
> db.users.find().count();  
>   
> // 重複削除  
> db.users.distinct( "team" );  
>   
> // mysqlのinと同じ  
> db.users.find( { "name":{ $in: [ "user-0","user-1" ] } } );  
>   
> // not in  
> db.users.find( { "name":{ $nin: [ "user-0","user-1" ] } } );  
>   
> // emailのカラムが存在するどきゅめんとを取得  
> db.users.find( { "email": { $exists: true } } );  
>   
> // emailのカラムが存在しないドキュメントを取得  
> db.users.find( { "email": { $exists: true } } );  
   
## Index - 索引  
> // index表示  
> db.users.getIndexes();  
>   
> // scoreに昇順のインデックスを張る  
> db.users.ensureIndex({ "score": 1 } );  
>   
> // socreの昇順のインデックスを消す  
> db.users.dropIndex( { "score": 1 } );  
>   
> // socreに昇順のインデックスを張り、ユニーク制約も設ける  
> db.users.ensureIndex( { "name": 1 }, { "unique": true } );  
  
## 更新  
> // name="user-9"のところの要素を{"score":100}だけにする  
> db.users.update( { "name": "user-9" }, { "score": 100 } );  
>   
> // socre=100に更新する  
> db.users.update( { "name": "user-8" }, { $set: { "score": 100 } } );  
>   
> // scoreを-20する  
> db.users.update( { "name": "user-8" }, { $inc: { "score": -20 } } );  
>   
> // scoreの要素を消す  
> db.users.update( { "name": "user-8" }, { $unset: { "score": 1 } } );  
>   
> // teamの要素をmyteamに変更する  
> db.users.update( { "name": "user-8" }, { $rename: { "team": "myteam" } } );  
>   
> // upsert（user-10のドキュメントがあればsocre+5 なければscore=5でインサート）  
> db.users.update( { "name": "user-10" }, { $inc: { "score": 5 } }, true );  
> 
>     
> // multi  
>   
> // このままだと最初の１件しか更新しない  
> db.users.update( {}, { $inc: { "score": 10 } } );  
>   
> // 4つめの引数をtrueにすると全件更新する  
> db.users.update( {}, { $inc: { "score": 10 } }, false, true );  
   
## 外部ファイルを実行  
> // コマンドラインから実行  
> mongo [db名] [ファイル名]  
>   
> // mongoから実行  
> load( "ファイル名" );  
   
## バックアップ・復元  
> // blog_appの内容を全てバックアップ  
> mongodump --db blog_app  
>   
> // blog_app データベースの users コレクションをバックアップ  
> mongodump -d blog_app -c users  
>   
> // リストア(--dropはdbを一旦削除する)  
> mongorestore --drop  
>   
> // 指定したコレクションのみリストア  
> mongorestore -d blog_app -c users dump/blog_app/users.bson  