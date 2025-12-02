測試環境 CentOS8 

vim 預設會把 # (註解) 行使用 暗藍色,基本上從螢幕根本看不出來是什麼字(如下).

![alt](https://github.com/benjr-tw/linux/blob/main/color01.png?raw=true)


暫時的方式可以在 vim 按下 "ESC" 鍵到 命令列模式下以下指令將 color syntax highlighting 功能關閉.

```bash
:syntax off
```

如需打開

```bash
:syntax on
```

下面來修改一下預設的顏色設定 (預設 .vim 檔案置於 /usr/share/vim/vim80/colors/ ),這邊下載 kolor.vim 的顏色定義. 

```bash
[root@localhost ~]# wget --no-check-certificate http://www.vim.org/scripts/download_script.php?src_id=21276
--2022-03-29 17:05:47--  http://www.vim.org/scripts/download_script.php?src_id=21276
Resolving www.vim.org (www.vim.org)... 44.237.4.221
Connecting to www.vim.org (www.vim.org)|44.237.4.221|:80... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://www.vim.org/scripts/download_script.php?src_id=21276 [following]
--2022-03-29 17:05:48--  https://www.vim.org/scripts/download_script.php?src_id=21276
Connecting to www.vim.org (www.vim.org)|44.237.4.221|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: unspecified [application/octetstream]
Saving to: ‘download_script.php?src_id=21276’

download_script.php?src_id=21     [  <=>                                             ]  13.93K  59.5KB/s    in 0.2s

2022-03-29 17:05:49 (59.5 KB/s) - ‘download_script.php?src_id=21276’ saved [14260]
```

下載的名稱有點奇怪,修改一下.

```bash
[root@localhost ~]# mv 'download_script.php?src_id=21276' kolor.vim
```

個人 Color 顏色設定檔案放在 ~/.vim/colors

```bash
[root@localhost ~]# mkdir ~/.vim
[root@localhost ~]# mkdir ~/.vim/colors
[root@localhost ~]# cp kolor.vim  ~/.vim/colors
```

如需所有人皆使用需置於 /usr/share/vim/vim80/colors/ 路徑.

```bash
[root@localhost ~]# cp kolor.vim /usr/share/vim/vim80/colors/
```

修改 /etc/vimrc 使用 kolor.vim 的顏色定義.  

```bash
[root@localhost ~]# echo 'colorscheme kolor' >> /etc/vimrc
```
現在編輯檔案不會看到# (註解) 行使用 暗藍色了.

![alt](https://github.com/benjr-tw/linux/blob/main/color02.png?raw=true)