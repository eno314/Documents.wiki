ドットインストールを参考にPHPを導入  
  
### インストール  
> sudo yum install php php-devel php-mysql php-mbstring php-g
  
### 設定変更  
1. バックアップ  
> sudo cp /etc/php.ini php.ini.org  
  
2. 編集  
> sudo vim /etc/php.ini  
```  
// エラーログの場所の変更
error_log = /var/log/php_errors.log  
// 日本語の有効化と文字コードの変更  
mbstring.language = Japanese  
mbstring.internal_encoding = UTF-8  
// HTTP 入力文字エンコーディングのデフォルト値をautoにする  
mbstring.http_input = auto  
// 文字コード検出のデフォルト値  
mbstring.detect_order = auto  
// 余計な情報を表示させない  
expose_php = Off  
// timezoneを東京に  
date.timezone = Asia/Tokyo  
```  
  
3. apache再起動  
> sudo service httpd restart  