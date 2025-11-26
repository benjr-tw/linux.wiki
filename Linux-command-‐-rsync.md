測試環境為 Ubuntu16.04 x64 虛擬機.

發現之前用 wordpress 時,其中一個步驟會用到 rsync ,查了一下以前自己的文章也有用過 rsync .
```bash
root@ubuntu:~# wget http://wordpress.org/latest.tar.gz
```

```bash
root@ubuntu:~# tar xzvf latest.tar.gz
```

將文件複製到目錄 /var/www/html/  (Nginx 預設的根目錄)

<h3><strong>RSYNC COMMAND</strong></h3>

```bash
root@ubuntu:~# rsync -avP ~/wordpress/ /var/www/html/
....

sent 23,449,511 bytes  received 29,044 bytes  9,391,422.00 bytes/sec
total size is 23,343,039  speedup is 0.99
```
參數
<ul>
	<li><strong>-a, --archive</strong>   archive mode; equals -rlptgoD (no -H,-A,-X)
<ul>
        <li><strong>-r, --recursive</strong>    recurse into directories
</li>
	<li><strong>-l, --links </strong>       copy symlinks as symlinks
</li>
	<li><strong>-p, --perms</strong>        preserve permissions
</li>
	<li><strong>-t, --times</strong>        preserve modification times
</li>
	<li><strong>-g, --group</strong>        preserve group
</li>
	<li><strong>-o, --owner</strong>        preserve owner (super-user only)
</li>
	<li><strong>-D</strong>                 same as --devices (This  option causes rsync to transfer character and block device files to the remote system to  recreate these devices. ) --specials (This option causes rsync to transfer special files such as named sockets and fifos)</li>
</ul>
</li>
	<li><strong>-v, --verbose</strong>   increase verbosity
</li>
	<li><strong>-P</strong>              same as --partial(keep partially transferred files) --progress(show progress during transfer)</li>
</ul>
相同的資料夾再複製一次,可以發現 rsync 實際上並沒再一次複製檔案到目地端.剛剛第一次複製檔案時,rsync 會將完整的檔案內容複製到目地端,第二次複製檔案時,會用先演算法檢查來源端與目的端檔案的差異,並傳送有差異的部份.

```bash
root@ubuntu:~# rsync -avP ~/wordpress/ /var/www/html/
sending incremental file list

sent 39,037 bytes  received 153 bytes  78,380.00 bytes/sec
total size is 23,343,039  speedup is 595.64
```

<h3><strong>RSYNC 遠端備份</strong></h3>
除了本地端外,遠端的資料夾一樣可以透過 rsync 來同步.

```bash
Local:  rsync [OPTION...] SRC... [DEST]
```

如同 scp 一樣 rsync 可以透過遠端的方式做資料同步的動作,使用的協定 protocol 為 SSH (遠端需開啟 SSH 服務).

```bash
Access via remote shell:
Pull: rsync [OPTION...] [USER@]HOST:SRC... [DEST]
Push: rsync [OPTION...] SRC... [USER@]HOST:DEST
```

```bash
root@ubuntu:~# rsync -avP /root/wordpress/ ben@172.16.15.249:/home/ben/Desktop/
The authenticity of host '172.16.15.249 (172.16.15.249)' can't be established.
ECDSA key fingerprint is SHA256:qRW5nzrgHLRzNj37o1EJtOt8/+2/o/c87aSc5JcquGE.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '172.16.15.249' (ECDSA) to the list of known hosts.
ben@172.16.15.249's password:
```

<h3><strong>RSYNC Exclude</strong></h3>
參數
<ul>
	<li><strong>--exclude=PATTERN</strong>
This option is a simplified form of the --filter option that defaults to an exclude rule and does not allow the full rule-parsing syntax of normal filter rules.
</li>
</ul>
Exclude 可以針對定檔案名稱.

```bash
root@ubuntu:~# rsync -avP --exclude *.php ~/wordpress/ /var/www/html/
```

Exclude 也可以針對定路徑名稱.

```bash
root@ubuntu:~# rsync -avP --exclude wp-admin/ ~/wordpress/ /var/www/html/
```

需要多個 Exclude 資料夾時,需要個別指定.

```bash
root@ubuntu:~# rsync -avP --exclude wp-admin/ --exclude wp-content/ ~/wordpress/ /var/www/html/
```

<h3><strong>RSYNC Daemon</strong></h3>
如果是要定時同步來源端與目的端檔案時,可以透過設定 rsyncd 服務,範例檔位於 /usr/share/doc/rsync/examples/rsyncd.conf ,複製至 /etc/rsyncd.conf ,並修改內容,啟動 rsyncd 的服務.

```bash
root@ubuntu:~# cp /usr/share/doc/rsync/examples/rsyncd.conf /etc/
```

```bash
root@ubuntu:~# systemctl start rsync
```

```bash
root@ubuntu:~# systemctl enable rsync
Synchronizing state of rsync.service with SysV init with /lib/systemd/systemd-sysv-install...
Executing /lib/systemd/systemd-sysv-install enable rsync
```

詳細設定請參考 <a href="http://benjr.tw/99075" rel="noopener noreferrer" target="_blank">http://benjr.tw/99075</a>

<h3><strong>遇過的問題</strong></h3>
隱藏檔案沒有同步過去,下面例子可以看到我用了 *(所有檔案),這時候隱藏檔案沒有同步過去,不使用 * 時才全部(包含隱藏檔)同步過去.

```bash
[root@localhost ~]# mkdir t1 t2
[root@localhost ~]# touch t1/.t1
[root@localhost ~]# touch t1/t1
[root@localhost ~]# ll -a t1
total 4
drwxr-xr-x   2 root root   27 Nov  6 02:21 .
dr-xr-x---. 18 root root 4096 Nov  6 02:21 ..
-rw-r--r--   1 root root    0 Nov  6 02:21 .t1
-rw-r--r--   1 root root    0 Nov  6 02:21 t1
[root@localhost ~]# rsync -avP t1/* t2/
sending incremental file list
t1
              0 100%    0.00kB/s    0:00:00 (xfr#1, to-chk=0/1)

sent 84 bytes  received 35 bytes  238.00 bytes/sec
total size is 0  speedup is 0.00
[root@localhost ~]# ll -a t2/
total 4
drwxr-xr-x   2 root root   16 Nov  6 02:21 .
dr-xr-x---. 18 root root 4096 Nov  6 02:21 ..
-rw-r--r--   1 root root    0 Nov  6 02:21 t1
[root@localhost ~]# rsync -avP t1/ t2/
sending incremental file list
./
.t1
              0 100%    0.00kB/s    0:00:00 (xfr#1, to-chk=1/3)

sent 125 bytes  received 38 bytes  326.00 bytes/sec
total size is 0  speedup is 0.00
[root@localhost ~]# ll -a t2/
total 4
drwxr-xr-x   2 root root   27 Nov  6 02:21 .
dr-xr-x---. 18 root root 4096 Nov  6 02:21 ..
-rw-r--r--   1 root root    0 Nov  6 02:21 .t1
-rw-r--r--   1 root root    0 Nov  6 02:21 t1
```
