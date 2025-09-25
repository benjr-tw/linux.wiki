基本上架站 CMS (Drupal / Wordpress) 我們只要備份網頁 /var/www/html 資料與  Mysql / MariaDB (依據你所使用的資料庫) 的資料庫 /var/lib/mysql 目錄的資料即可.方法有兩種
<ol>
	<li><strong>利用 Linux </strong><strong>的 bash script </strong><strong>加上 cron </strong><strong>來自動備份.</strong>
</li>
	<li><strong>利用 Drupal backup module </strong><strong>手動來備份</strong>
</li>
</ol>

<h3><strong>利用 Linux </strong><strong>的 bash script </strong><strong>加上 cron </strong><strong>來自動備份</strong></h3>
<ul>
	<li><strong>備份網頁</strong>

```bash
[root@benjr ~]# mkdir -p /backup/`date +%F`
[root@benjr ~]# cd /backup/`date +%F`
[root@benjr 2007-12-26]# tar zcvf drupal.tar.gz /var/www/html
```
</li>
        <li><strong>備份資料庫</strong>

```bash
[root@benjr 2007-12-26]# mysqldump -u root -p database_name > mysql.sql
Enter password:
```
其中的 database 請依你實際的 database 名稱,我的 database 名稱為 drupal.

```bash
[root@benjr 2007-12-26]# tar zcvf mysql.tar.gz mysql.sql
[root@benjr 2007-12-26]# rm mysql.sql
```
我們還可以透過 bash script 加上 cron 讓他每天執行一次.

```bash
[root@benjr ~]# vi /root/backup.sh
#! /bin/bash
mkdir -p /backup/`date +%F`
cd /backup/`date +%F`
tar zcvf drupal.tar.gz /var/www/html
mysqldump -u root -p[yourpassword] database > mysql.sql
tar zcvf mysql.sql.tar.gz mysql.sql
rm mysql.sql
```
#-p[yourpassword] -p 和 [yourpassword] 中間沒有空格.

記得權限要改成可執行,當然沒有人要自己手動備份這些東西,最好是系統能自己備份,所以可以用 crontab 來幫我們.

```bash
[root@benjr ~]# chmod a+x backup.sh
[root@benjr ~]# crontab -e
0 2 * * * /root/backup.sh>
```
我們的備份策略為每天晚上兩點做一次 full backup.
</li>
        <li><strong>還原網頁</strong>

```bash
[root@benjr /]# cd /
[root@benjr /]# cp /backup/`date %F`/* ./
[root@benjr /]# tar zxvf drupal.tar.gz
```
</li>
        <li><strong>還原資料庫</strong>

```bash
[root@benjr html]# cd /backup/`date %F`/
[root@benjr 2007-12-26]# tar zxvf mysql.sql.tar.gz
[root@benjr 2007-12-26]# mysql -u root -p
Enter password:
mysql > create database drupal;
mysql> grant all privileges on drupal.* to drupaluser@localhost identified by 'your.password' ;
mysql > exit;
[root@benjr 2007-12-26]# mysql -u root -p drupal < mysql.sql

Enter password:
```
</li>
        <li><strong>mutt</strong> 
當然光是備份還不能滿足我們的需求,最好這些資料都能丟到遠端,以防止系統無法開機.這邊提供一個指令 mutt ,這是一個 mail 的指令,比起傳統的指令 mail 他還可以夾檔來傳送你的 mail.

```bash
[root@benjr backup]# mutt -s "benjr.tw `date +%F` backup" -a /backup/`date +%F`.tar.gz benjr.tw@gmail.com < /root/mail.txt
```
mutt 參數
<ul>
	<li>-s:信件主旨</li>
	<li>-a:夾附檔案</li>
	<li>-b:密件副本</li>
	<li>-c:副本</li>
	<li>&lt; /root/mail.txt mail 的內文,請自行產生並決定內容.</li>
</ul>
date 參數
<ul>
	<li>%F: full date; 和指定 %Y-%m-%d 一樣.</li>
	<li>%Y：顯示年份</li>
	<li>%m：顯示月份</li>
	<li>%d：顯示日期</li>
</ul>
bash 參數:&nbsp;` `：此符號為數字鍵 1 旁的 ~ 鍵，在` `中的指令優先執行，並將結果套用目前指令.

所以 backup.sh 就需要在修改一下了.

```bash
[root@benjr backup]# vi /root/backup.sh
#! /bin/bash
mkdir -p /backup/`date +%F`
cd  /backup/`date +%F`
tar zcvf  drupal.tar.gz /var/www/html
mysqldump -u root -p123456 drupal > mysql.sql
tar zcvf mysql.sql.tar.gz mysql.sql
rm mysql.sql
cd /backup/
tar zcvf `date +%F`.tar.gz /backup/`date +%F`
mutt -s "benjr.tw `date +%F` backup" -a /backup/`date +%F`.tar.gz benjr.tw@gmail.com < /root/mail.txt
```
如果你還不滿意這 bash script 太陽春, Drupal 有提供 backup/restore 的 bash script 可共使用.<a href="http://drupal.org/node/59369" target="_blank" rel="noopener noreferrer"> http://drupal.org/node/59369</a>
</li>
</ul>