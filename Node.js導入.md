node.jsの導入

[参考](http://tmlife.net/programming/javascript/nvm-nodejs-install.html)
  
### インストール  
node.jsのバージョン管理  

1. nvm をインストールする  
> $git clone https://github.com/creationix/nvm.git ~/.nvm  
  
2. nvm.sh を実行して nvm を使えるようにする  
> source ~/.nvm/nvm.sh  
  
3. node.js をインストール  
> nvm install v0.10.12  

4. 確認  
> node -v  
> npm -v  
  
5. ログイン時にnvmを起動する  
> vim .bashrc  
```  
# node.jsの読み込み  
source ~/.nvm/nvm.sh  
```  
  
### xml2js  
xmlをjsonオブジェクトに変換してくれるライブラリ
  
> npm install xml2js  
>  
> // サンプル  
> rss_reader.js  
```  
// rssをhttpで取ってきてjsonオブジェクトに変換する
var http = require( 'http' ),
    xml2js = require( 'xml2js' ),
    xmlParser = new xml2js.Parser(),
    options = {
        hostname: 'ssbiyori.blog.fc2.com',
        port: 80,
        path: '/?xml',
        method: 'GET'
    };
var req = http.request( options, function( res ) {
    console.log( 'STATUS: ' + res.statusCode );
    console.log( 'HEADERS: ' + JSON.stringify( res.headers ) );
    res.setEncoding( 'utf8' );
    res.on( 'data', function( chunk ) {
        xmlParser.parseString( chunk, function( err, result ) {
            console.log( result );
        } );
    } );
} );
req.on( 'error', function( e ) {
    console.log("Got error: " + e.message);
} );
req.end();
```  
  
# mysql連携  
参考(https://github.com/felixge/node-mysql)  
  
> $ npm install mysql@2.0.0-alpha8  
>   
> $ npm ls  
> /home/eno314  
> ├─┬ mysql@2.0.0-alpha8  
> │ ├── bignumber.js@1.0.1  
> │ └── require-all@0.0.3  
> └─┬ xml2js@0.2.8  
>   └── sax@0.5.4  