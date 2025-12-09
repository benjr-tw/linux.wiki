測試環境為 CentOS 8 x86_64 (虛擬機)

我都是透過 Notepad++ 來編輯 MySQL / MariaDB 的 SQL Procedure ,但常常在把 SQL 丟到 SSH 的 SQL command Line 去執行時卻出現以下訊息.有時候這個訊息會讓 Procedure 無法執行下去.

[php]
mysql Display all 1358 possibilities? (y or n)
[/php]

找了一下原來是因為文字裡面包含了 \t  ( tab ) ,解決方式就是先把 \t 都先拿掉即可.

透過 notepad++ 的 Replace(取代) ctrl+H 把 \t 取代成為空字串.

![alt](https://github.com/benjr-tw/linux/blob/main/notepad_replace_t.png?raw=true)
