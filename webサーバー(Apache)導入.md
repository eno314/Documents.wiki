ドットインストールを参考にapache導入

### インストール

1. apacheインストール  
> sudo yum install httpd  
  
2. 自動起動をon  
> sudo chkconfig httpd on  
  
### 設定  
  
1. バックアップ
> sudo cp /etc/httpd/conf/httpd.conf httpd.conf.org  
  
2. 設定変更  
> // 編集  
> sudo vim /etc/httpd/conf/httpd.conf  
```  
// リプライに含める情報を製品名だけに制限する  
ServerTokens Prod  
// エラーメッセージ出力時にフッタを表示しないようにする  
ServerSignature Off  
// ディレクトリにアクセスした際に、ファイル一覧を表示しない  
Options -Indexes FollowSymLinks 
// リプライに含める情報を製品名だけに制限する  
ServerTokens Prod  
// エラーメッセージ出力時にフッタを表示しないようにする  
ServerSignature Off  
// ディレクトリにアクセスした際に、ファイル一覧を表示しない  
Options -Indexes FollowSymLinks  
```  
    
3. シンタックスチェック  
> sudo service httpd configtest  
  
4. 設定反映  
> sudo service httpd start  
  
### ページ確認  
ドキュメントルートにファイルを置く 
  
> // ドキュメントルートのユーザーを変更   
> sudo chown -R hogehoge:hogehoge /var/www/html  
>  
> // インデックスファイルを用意(中身は適当に)  
> vim /var/www/html/index.html  
>   
> // 確認  
> http://hogehoge.sakura.ne.jp/  
  
### virtualhostの設定  
hogehoge-project.ne.jpでアクセスがきたら、/var/www/eno314-project.ne.jp/public_html以下を見るようにする  
  
1. virtualhostを許可  
> // バックアップ  
> sudo cp /etc/httpd/conf/httpd.conf httpd.conf.org  
>   
> // 編集  
> sudo vim /etc/httpd/conf/httpd.conf  
```NameVirtualHost *:80```  
  
2. ディレクトリの作成とユーザーの変更  
> sudo mkdir -p /var/www/eno314-project.ne.jp/public_html  
> sudo chown -R eno314:eno314 /var/www/eno314-project.ne.jp  
  
3. virtualhostの設定  
> // 新規にファイル用意  
> sudo vim /etc/httpd/conf.d/eno314-project.conf  
```  
<VirtualHost *:80>  
  ServerName eno314-project.ne.jp  
  DocumentRoot "/var/www/eno314-project.ne.jp/public_html"  
  DirectoryIndex index.html index.php  
  ErrorLog  /var/log/httpd/eno314-project.ne.jp_error_log  
  CustomLog /var/log/httpd/eno314-project.ne.jp_access_log combined  
  AddDefaultCharset UTF-8  
  <Directory "/var/www/eno314-project.ne.jp/public_html">  
    AllowOverride All  
  </Directory>  
</VirtualHost>  
```  
  
4. ファイル作成して表示確認(とりあえずはhostsを設定)  
> vim /var/www/eno314-project.ne.jp/public_html/index.html  