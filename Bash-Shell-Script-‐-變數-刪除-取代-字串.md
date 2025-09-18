測試環境為 Ubuntu 16.04 x64

在 Shell Script Bash $開頭的是變數 (可為 number 數字,  character 字元,  string of characters 字串)

<h3>#</h3>
<strong>由左至右,刪除符合字串中 最短的 那一個</strong>
$(variable#string) 刪除變數 Names 內指定的字串 Ben (可以搭配萬用字元 ? * 等來使用 )

```bash
root@ubuntu:~# Names="Benson;BenBen;Ben;Bentley;Benjamin"
root@ubuntu:~# echo $Names
Benson;BenBen;Ben;Bentley;Benjamin
root@ubuntu:~# echo ${Names#Ben*;}
BenBen;Ben;Bentley;Benjamin
```
Ben*; 可以代表為 
Benson; 
Benson;BenBen; 
Benson;BenBen;Ben; 
Benson;BenBen;Ben;Bentley;

那最短的就是 Benson; ,所以前後的差別就是
Benson;BenBen;Ben;Bentley;Benjamin
<del datetime="2017-04-21T01:50:07+00:00">Benson;</del>BenBen;Ben;Bentley;Benjamin

<h3>##</h3>
<strong>由左至右,刪除符合字串中 最長的 那一個</strong>
既然有最短當然也有最長的表示式 ##(由左至右 刪除符合字串中 最長的 那一個)

```bash
root@ubuntu:~# echo ${Names##Ben*;}
Benjamin
```
前面的 Ben*; 最長的代表為 Benson;BenBen;Ben;Bentley;  ,所以前後的差別就是
Benson;BenBen;Ben;Bentley;Benjamin
<del datetime="2017-04-21T02:50:18+00:00">Benson;BenBen;Ben;Bentley;</del>Benjamin

那我想把中間的 Ben 刪除,抱歉應該是做不到

```bash
root@ubuntu:~# echo ${Names#Ben;}
Benson;BenBen;Ben;Bentley;Benjamin
```
對於 Bash 而言 Benson;BenBen;Ben;Bentley;Benjamin 是一整個字串,從左至右並沒有符合 Ben; 這個字串.雖然中間有 Ben; 但是 Bash 的眼裡看到的是 Benson;BenBen;Ben;


<h3>%</h3>
<strong>由右至左,刪除符合字串中 最短的 那一個</strong>

```bash
root@ubuntu:~# Names="Benson;BenBen;Ben;Bentley;Benjamin"
root@ubuntu:~# echo $Names
Benson;BenBen;Ben;Bentley;Benjamin
root@ubuntu:~# echo ${Names%Ben*}
Benson;BenBen;Ben;Bentley;
```

由右至左 Ben* 可以代表為
Benjamin
Bentley;Benjamin
Ben;Bentley;Benjamin
BenBen;Ben;Bentley;Benjamin
Benson;BenBen;Ben;Bentley;Benjamin

那最短的就是 Benjamin; ,所以前後的差別就是
Benson;BenBen;Ben;Bentley;Benjamin
Benson;BenBen;Ben;Bentley;<del datetime="2017-04-21T02:56:47+00:00">Benjamin</del>

<h3>%%</h3>
<strong>由右至左,刪除符合字串中 最長的 那一個</strong>

```bash
root@ubuntu:~# Names="Benson;BenBen;Ben;Bentley;Benjamin"
root@ubuntu:~# echo $Names
root@ubuntu:~# echo ${Names%%Ben*}

```
那最長的就是 Benson;BenBen;Ben;Bentley;Benjamin ,所以前後的差別就是 (整行不見)
Benson;BenBen;Ben;Bentley;Benjamin
<del datetime="2017-04-21T02:56:47+00:00">Benson;BenBen;Ben;Bentley;Benjamin</del>

<h3>/舊字串/新字串</h3>
<strong>由左至右取代符合的第一個字串</strong>

```bash
ben@ubuntu:~$ Names="Benson;BenBen;Ben;Bentley;Benjamin"
ben@ubuntu:~$ echo $Names
Benson;BenBen;Ben;Bentley;Benjamin
ben@ubuntu:~$ echo ${Names/;/:}
Benson:BenBen;Ben;Bentley;Benjamin
```

<h3>//舊字串/新字串</h3> 
<strong>由左至右取代符合的所有字串</strong>

```bash
ben@ubuntu:~$ Names="Benson;BenBen;Ben;Bentley;Benjamin"
ben@ubuntu:~$ echo $Names
Benson;BenBen;Ben;Bentley;Benjamin
ben@ubuntu:~$ echo ${Names//;/:}
Benson:BenBen:Ben:Bentley:Benjamin
```