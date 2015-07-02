ドットインストールを参考にさくらVPSの開発環境構築  
（というかほぼそのまま）  
  
# 手順
  
## 初期設定
  
1. yumを最新の状態にする  
> yum update

2. 日本語化  
> vim /etc/sysconfig/i18n
```  
// 下記に書き換える  
LANG="ja_JP.UTF-8"  
```  

3. 作業用ユーザーの作成

> // ユーザー追加  
> useradd ユーザー名  
>   
> // パスワード設定  
> passwd ユーザー名  
>   
> // sudo追加  
> usermod -G wheel ユーザー名  
> visudoでwheelのコメントアウトを外す

## 鍵の登録  
  
macで以前作ったのを使い回す  
  
1. sshの置き場の作成  
> // サーバーで作業  
> mkdir .ssh  
> chmod 700 .ssh  

2. sshのscp  
> // ローカルで作業  
> scp ~/.ssh/id_rsa.pub hogehoge@www12139ui.sakura.ne.jp:~/.ssh/authorized_keys  
>  
> // 鍵で入れるか確認  
> ssh -i ~/.ssh/id_rsa hogehoge@www12139ui.sakura.ne.jp  
  
## sshの設定変更  
  
1. バックアップ  
> cp /etc/ssh/sshd_config ./sshd_config.org  
  
2. 設定ファイルの修正  
> sudo vim /etc/ssh/sshd_config
```  
// ポート番号の変更  
Port [ポート番号]  
// パスワードログインの禁止  
PasswordAuthentication no    
// ルートログインの禁止  
PermitRootLogin no  
```  

3. 設定反映  
> sudo service sshd restart  

4. ログイン確認  
> ssh -p ポート番号 -i ~/.ssh/id_rsa hogehoge@www12139ui.sakura.ne.jp  
  
## ファイアーウォールの設定  
  
1. 設定ファイルを用意  
> sudo vim /etc/sysconfig/iptables  
```  
*filter  
:INPUT    DROP    [0:0]  
:FORWARD  DROP    [0:0]  
:OUTPUT   ACCEPT  [0:0]  
:SERVICES -       [0:0]  
-A INPUT -i lo -j ACCEPT  
-A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s --limit-burst 4  -j ACCEPT  
-A INPUT -p tcp -m state --state ESTABLISHED,RELATED -j ACCEPT  
-A INPUT -p tcp -m state --state NEW -j SERVICES  
-A INPUT -p udp --sport 53 -j ACCEPT  
-A INPUT -p udp --sport 123 --dport 123 -j ACCEPT  
-A SERVICES -p tcp --dport [sshポート番号] -j ACCEPT  
-A SERVICES -p tcp --dport 80 -j ACCEPT  
-A SERVICES -p tcp --dport 443 -j ACCEPT  
COMMIT  
```  
  
2. 設定反映  
> sudo service iptables restart  
  
3. 確認  
> sudo iptables -L  