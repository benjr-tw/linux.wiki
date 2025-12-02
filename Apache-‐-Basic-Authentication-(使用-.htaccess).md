測試環境為 CentOS 7 x86_64 虛擬機

安裝完 Apache (Httpd),預設所有知道 IP , DNS Name 的人都可以存取網頁,有辦法可以直接設定帳號密碼來限制存取嗎? 我們可以利用 .htaccess 這個檔案來對網頁存取時需數入帳號與密碼,更多關於 .htaccess 請參考 - <a href="http://benjr.tw/100916" rel="noopener noreferrer" target="_blank">http://benjr.tw/100916</a>

```bash
[root@localhost ~]# yum install -y httpd
```

```bash
[root@localhost ~]# systemctl enable httpd
Created symlink from /etc/systemd/system/multi-user.target.wants/httpd.service to /usr/lib/systemd/system/httpd.service.
[root@localhost ~]# systemctl start httpd
[root@localhost ~]# systemctl status httpd
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
   Active: active (running) since Fri 2017-07-21 12:03:23 CST; 5s ago
     Docs: man:httpd(8)
           man:apachectl(8)
 Main PID: 6418 (httpd)
   Status: "Processing requests..."
   CGroup: /system.slice/httpd.service
           ├─6418 /usr/sbin/httpd -DFOREGROUND
           ├─6419 /usr/sbin/httpd -DFOREGROUND
           ├─6420 /usr/sbin/httpd -DFOREGROUND
           ├─6421 /usr/sbin/httpd -DFOREGROUND
           ├─6422 /usr/sbin/httpd -DFOREGROUND
           └─6423 /usr/sbin/httpd -DFOREGROUND
```

<a href="http://benjr.tw/wp-content/uploads/2013/09/Apache001.png"><img src="http://benjr.tw/wp-content/uploads/2013/09/Apache001.png" alt="" width="1243" height="728" class="alignnone size-full wp-image-97754" /></a>
如果連不上請先確一下 Firewall 的狀態.

```bash
[root@localhost ~]# systemctl stop firewalld
```

<h3><strong>AllowOverride 為 All (或 AuthConfig)</strong></h3>
Apache 預設不使用 .htaccess 做設定,先確認 Apache 網頁資料夾 (預設為 /var/www/html) 權限的 AllowOverride 需設定為 All (或 AuthConfig),之後在 .htaccess 設定不需重新啟動 http 服務就可立即生效.

```bash
[root@localhost ~]# vi /etc/httpd/conf/httpd.conf
<Directory "/var/www/html">
    AllowOverride All
</Directory>
```

```bash
[root@localhost ~]# systemctl restart httpd
[root@localhost ~]# systemctl status httpd
● httpd.service - The Apache HTTP Server
   Loaded: loaded (/usr/lib/systemd/system/httpd.service; enabled; vendor preset: disabled)
   Active: active (running) since 二 2019-06-18 22:27:08 CST; 9s ago
     Docs: man:httpd(8)
           man:apachectl(8)
  Process: 9880 ExecStop=/bin/kill -WINCH ${MAINPID} (code=exited, status=0/SUCCESS)
 Main PID: 9883 (httpd)
   Status: "Total requests: 0; Current requests/sec: 0; Current traffic:   0 B/sec"
    Tasks: 6
   CGroup: /system.slice/httpd.service
           ├─9883 /usr/sbin/httpd -DFOREGROUND
           ├─9885 /usr/sbin/httpd -DFOREGROUND
           ├─9886 /usr/sbin/httpd -DFOREGROUND
           ├─9887 /usr/sbin/httpd -DFOREGROUND
           ├─9888 /usr/sbin/httpd -DFOREGROUND
           └─9889 /usr/sbin/httpd -DFOREGROUND
```


<h3><strong>建立 Apache Basic Authentication 所需的使用者帳號與密碼</strong></h3>
這邊使用的是 Apache Basic Authentication , 使用者帳號與密碼皆寫在檔案中,需透過指令 #htpasswd 來建立.

```bash
[root@localhost ~]# htpasswd -c /etc/httpd/.htpasswd user1
New password: 
Re-type new password: 
Adding password for user user1
```

參數說明:
<ul>
	<li><strong>-c</strong>
會建立使用者密碼檔,如果檔案已存在時,內容會被覆蓋,只需在建立第一筆資料時使用該參數.</li>
</ul>

建立第二位使用者與其密碼.

```bash
[root@localhost ~]# htpasswd /etc/httpd/.htpasswd user2
New password: 
Re-type new password: 
Adding password for user user2
```

使用者:非明碼密碼.

```bash
[root@localhost ~]# cat /etc/httpd/.htpasswd
user1:$apr1$bQMgjIh2$Mbbr0x/SjIHmqrBBqMrzB0
user2:$apr1$zUmY5.Yf$1jVE3y30LJVLloEr.CiVD0
```

該檔案會透過 apache 使用者做存取 (Ubuntu 則為 www-data).

```bash
[root@localhost ~]# chown apache:apache /etc/httpd/.htpasswd
[root@localhost ~]# chmod 0660 /etc/httpd/.htpasswd
[root@localhost ~]# ll /etc/httpd/.htpasswd 
-rw-rw---- 1 apache apache 88  6月 18 13:54 /etc/httpd/.htpasswd
```

<h3><strong>設定 .htaccess - Apache Basic Authentication</strong></h3>
設定 .htaccess 

```bash
[root@localhost ~]# vi /var/www/html/.htaccess
AuthType Basic
AuthName "Restricted Content"
AuthUserFile /etc/httpd/.htpasswd
Require valid-user
```

參數說明:
<ul>
	<li><strong>AuthType Basic</strong>
模式有這幾種 None , Basic , Digest 與 Form ,詳細說明請參考 https://httpd.apache.org/docs/2.4/mod/mod_authn_core.html#authtype
</li>
	<li><strong>AuthName "Restricted Content"</strong>
輸入 使用者與密碼顯示時的提示信息.
</li>
	<li><strong>AuthUserFile /etc/httpd/.htpasswd</strong>
剛剛產生的使用者與密碼檔位置.
</li>
	<li><strong>Require valid-user</strong>
所有經過身份驗證的使用者皆可存取網頁,更多關於 Require 的使用請參考 https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html#require
</ul>

<h3><strong>測試與除錯</strong></h3>
再次登入網站就需要輸入帳號及密碼了.
<a href="http://benjr.tw/wp-content/uploads/2019/06/ApacheBasicAuthentication001.png"><img src="http://benjr.tw/wp-content/uploads/2019/06/ApacheBasicAuthentication001.png" alt="" width="459" height="191" class="alignnone size-full wp-image-101683" /></a>

有錯誤發生時,請先檢視 /var/log/httpd/ /var/log/httpd/error_log 及 /var/log/httpd/access_log