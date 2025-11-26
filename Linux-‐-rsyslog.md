從 Ubuntu 11.04 (natty)之後的版本,就找不到 /var/log/messages ,因為原本的 syslog 變成了 rsyslog - RSYSLOG (rocket-fast system for log processing) .

<img src="http://www.rsyslog.com/common/images/rsyslog-features-imagemap.png" width="780" height="587" class="aligncenter" />

圖片出自於 http://www.rsyslog.com/

rsyslog 檔案儲存在 /var/log/syslog ,RHEL / CentOS 6 ,7  使用 rsyslog 但保留一樣的檔案名稱 (/var/log/messages)

<strong>RSYSLOG 基本上就是強化版的 syslog 套件</strong>
<ul>
	<li><strong>Multi-threading</strong>
可以同時記錄傳送多達(每秒高達百萬筆記錄),不管是本底端或是遠端資料.
</li>
	<li><strong>TCP, SSL, TLS, RELP</strong>
更安全的傳輸
</li>
	<li><strong>MySQL, PostgreSQL, Oracle and more</strong>
可以使用 MySQL 與 PostgreSQL 資料庫當做儲存的媒介
</li>
	<li><strong>Filter any part of syslog message</strong>
更好的過濾器 (Filter) 來分析記錄.
</li>
	<li><strong>Fully configurable output format</strong>
支援自定的紀錄格式以及可以使用
</li>
	<li><strong>Suitable for enterprise-class relay chains</strong>
適用於企業的資料
</li>
</ul>

rsyslog 儲存名稱與路徑是依據 rsyslog 設定檔來決定,我們可以自行修改設定檔,將系統訊息寫到 /var/log/messages 以及其他的 log 中.
<ul>
	<li><strong>Ubuntu</strong>
編輯  /etc/rsyslog.d/50-default.conf

```bash
#sudo vi /etc/rsyslog.d/50-default.conf
```

</li>
	<li><strong>RHEL/CentOS 6/7</strong>
編輯  /etc/rsyslog.conf

```bash
[root@localhost ~]$ vi /etc/rsyslog.conf 
#### MODULES ####

# The imjournal module bellow is now used as a message source instead of imuxsock.
$ModLoad imuxsock # provides support for local system logging (e.g. via logger command)
$ModLoad imjournal # provides access to the systemd journal

#### GLOBAL DIRECTIVES ####

# Where to place auxiliary files
$WorkDirectory /var/lib/rsyslog

# Use default timestamp format
$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

# File syncing capability is disabled by default. This feature is usually not required,
# not useful and an extreme performance hit
#$ActionFileEnableSync on

# Include all config files in /etc/rsyslog.d/
$IncludeConfig /etc/rsyslog.d/*.conf

# Turn off message reception via local log socket;
# local messages are retrieved through imjournal now.
$OmitLocalLogging on

# File to store the position in the journal
$IMJournalStateFile imjournal.state

#### RULES ####
# Log anything (except mail) of level info or higher.
# Don't log private authentication messages!
*.info;mail.none;authpriv.none;cron.none                /var/log/messages

# The authpriv file has restricted access.
authpriv.*                                              /var/log/secure

# Log all the mail messages in one place.
mail.*                                                  -/var/log/maillog

# Log cron stuff
cron.*                                                  /var/log/cron

# Everybody gets emergency messages
*.emerg                                                 :omusrmsg:*

# Save news errors of level crit and higher in a special file.
uucp,news.crit                                          /var/log/spooler

# Save boot messages also to boot.log
local7.*                                                /var/log/boot.log
```

</li>
</ul>
設定方式類似 syslog 更多關於設定請參考 <a href="http://benjr.tw/22756" target="_blank">http://benjr.tw/22756</a>
每一列都要包含的格式 <strong>facility.level action</strong>
<ul>
          <li><strong>facility</strong>
用以代表訊息的來源, local0 至 local7 為使用者自定.系統預定的有
   <ul>
        <li><strong>kern :</strong>kernel message</li>
        <li><strong>user : </strong>generic user level message</li>
        <li><strong>mail : </strong>mail system</li>
        <li><strong>daemon : </strong>other daemon</li>
        <li><strong>authpriv : </strong>security/authorization messages</li>
        <li><strong>syslog : </strong>internal syslog messages</li>
        <li><strong>lpr : </strong>printing system</li>
	<li><strong>news : </strong>news system</li>
	<li><strong>uucp : </strong>UUCP subsystem</li>
	<li><strong>authpriv : </strong>security/authorization messages</li>
        <li><strong>ftp : </strong>FTP daemon</li>
	<li><strong>cron : </strong>clock daemons(atd and crond)</li>
   </ul>
</li>
          <li><strong>level(priority)</strong>
代表何種等級的錯誤訊息需要登錄,可選用的錯誤等級(由高至低):
“emerg” (0), “alert” (1),”crit” (2), “err” (3), “warning” (4), “notice” (5), “info” (6),”debug” (7).
使用*代表所有的錯誤皆登錄,還有一種為none代表系統停用此一登錄措施.</li>
</li>
          <li><strong>action</strong>
代表系統日誌檔所存放的位址,除了本機可存放,還可以指定遠端機器來存放日誌檔.
</li>
</ul>
裡面會在 Action 的設置中看到比較特別的寫法 -/var/log/maillog , 減號(-) 代表的是先記錄到記憶體中,之後在同步到檔案中.

修改存檔後，重新啟動 rsyslog

```bash
# sudo /etc/init.d/rsyslog restart
```

SystemD 版本的 Linux 則是透過本身的 systemd-journald 來協助記錄系統日誌 (可以透過指令 #journalctl 來檢視),讀取系統日誌檔時,可以依據需求做分類,請參考 <a href="http://benjr.tw/97011" rel="noopener" target="_blank">http://benjr.tw/97011</a>