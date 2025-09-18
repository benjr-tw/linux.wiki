透過 sed 與 awk 都可以把文件做過濾和轉換成新的輸出內容.不過 <strong>sed</strong> - <a href="http://benjr.tw/97129" target="_blank">http://benjr.tw/97129</a> 適合用於一整行的資料處理,而 <strong>awk</strong> 則比較適合將一整行做多個 欄位(Field) 的資料處理.先來看看 awk 的幾個範例.

```bash
# mawk  [-W  option]  [-F value] [-v var=value] [--] 'program text' [file...]
```
awk 是 mawk 的連結,兩種方式都可以下指令.

awk 要處理的資料來源可以是透過 | (pipe) , 或是檔案 .
```bash
root@ubuntu:~# cat /etc/passwd | awk '{print}'
```
```bash
root@ubuntu:~# awk '{print}' /etc/passwd
```

<h3><strong>print</strong></h3>
輸出格式 $0 ORS 到標準輸出 (預設為 terminal)
<ul>
	<li><strong>$0</strong> 則是代表 一整行的資料.
</li>
	<li><strong>ORS</strong> 是內建的變數,他所代表的意思 terminates each record on output, 等同 = "\n" (newline)</li>
</ul>
下面這個範例跟 ll 輸出一樣.因為輸出格式為 $0 ORS ,字串沒有做任何處理.

```bash
root@ubuntu:~# ll | awk '{print}'
total 40
drwx------  5 root root 4096 Jul  2 23:50 ./
drwxr-xr-x 24 root root 4096 Jul  2 23:46 ../
-rw-------  1 root root 3672 Mar  2 03:27 .bash_history
-rw-r--r--  1 root root 3106 Oct 22  2015 .bashrc
drwx------  2 root root 4096 Jul 19  2016 .cache/
drwx------  3 root root 4096 Nov 16  2016 .gnupg/
-rw-------  1 root root   35 Jul  2 23:50 .lesshst
drwxr-xr-x  2 root root 4096 Nov 16  2016 .nano/
-rw-r--r--  1 root root  148 Aug 17  2015 .profile
-rw-------  1 root root  638 Dec 29  2016 .viminfo
```
print 後面不接參數,直接會用 $0  ORS 輸出到標準輸出.

```bash
root@ubuntu:~# ll | awk '{print}'
```
<h3><strong>print expr1, expr2, ..., exprn</strong></h3>
輸出格式 expr1 OFS expr2 OFS ... exprn ORS 到標準輸出 (預設為 terminal). 
<ul>
	<li><strong>OFS</strong> 是內建的變數,他所代表的意思 inserted between fields on output, 等同 = " ".</li>
</ul>
下面的範例是擷取 ll 的第 3 (Owner) 9(Filename) 欄資料並輸出到標準輸出 (預設為 terminal).$1 代表第一欄資料, $2 代表第二欄資料,以此類推.$0 則是代表 一整行的資料

```bash
root@ubuntu:~# ll | awk '{print $3,$9}'
 
root ./
root ../
root .bash_history
root .bashrc
root .cache/
root .gnupg/
root .lesshst
root .nano/
root .profile
root .viminfo
```
<h3><strong>printf format, expr-list</strong></h3>
簡單來說就是 printf 可以使用更多種格式 (ANSI C format) 輸出到標準輸出.可以使用的格式如下.

ANSI C format
<ul>
	<li>%c char single character
</li>
	<li>%d (%i) int signed integer
</li>
	<li>%e (%E) float or double exponential format
</li>
	<li>%f float or double signed decimal
</li>
	<li>%g (%G) float or double use %f or %e as required
</li>
	<li>%o int unsigned octal value
</li>
	<li>%p pointer address stored in pointer
</li>
	<li>%s array of char sequence of characters
</li>
	<li>%u int unsigned decimal
</li>
	<li>%x (%X) int unsigned hex value</li>
</ul>
下面的範例是擷取 ll 的第 3 (Owner) 9(Filename) 欄資料並輸出到標準輸出 (預設為 terminal).$1 代表第一欄, $2 代表第二欄,以此類推.
下面範例使用 printf format, expr-list ,可以以更格式化的方式輸出資料.
%s 輸出字串,可以自訂長度.

```bash
root@ubuntu:~# ll | awk '{printf "%5s %10s\n",$3,$9 }' 
                
 root         ./
 root        ../
 root       1024
 root .bash_history
 root    .bashrc
 root   bash.sh*
 root    .cache/
 root dumpfile.sh*
 root  ens33.txt
 root    .gnupg/
 root   .lesshst
 root       log/
 root     .nano/
 root     passwd
 root    pay.txt
 root   .profile
 root pstres.txt
 root select.sh*
 root   .viminfo
```

剛剛有使用到 \n 他們是控制字元的 跳脫序列（Escape Sequences）,可用的格式化輸出說明如下:

<strong>\\ </strong> - \

<strong>\" </strong> - "

<strong>\a</strong> - alert, ascii 7

<strong>\b</strong> - backspace, ascii 8

<strong>\t</strong> - tab, ascii 9

<strong>\n</strong> - newline, ascii 10

<strong>\v</strong> - vertical tab, ascii 11

<strong>\f</strong> - formfeed, ascii 12

<strong>\r</strong> - carriage return, ascii 13

<strong>\ddd</strong> - 1, 2 or 3 octal digits for ascii ddd

<strong>\xhh</strong> - 1 or 2 hex digits for ascii  hh