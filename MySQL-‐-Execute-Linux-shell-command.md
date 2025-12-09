測試環境 CentOS8 - MariaDB 10.3.28

```bash
[root@localhost ~]# mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 10
Server version: 10.3.28-MariaDB-log MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
```


<h3><strong>SQL Shell</strong></h3>
在 SQL Shell 下面是可以直接透過 system 指令去執行 Linux 的 Shell 程式.

```bash
MariaDB [(none)]> system bash
[root@localhost ~]# exit
exit
MariaDB [(none)]> system ls
anaconda-ks.cfg  Desktop  Documents  Downloads  Music  original-ks.cfg  Pictures  Public  temp  Templates  Videos
```


<h3><strong>Stored Routines ( Procedure , Function 或是 Trigger )</strong></h3>
不過這個 system 指令基本安全考量才不能使用在 Stored Routines ( Procedure , Function 或是 Trigger ) 上,不過可以透過 User Define Function (UDF) 的方式來做,
<ol>
	<li><strong>mysql-udf</strong> - https://github.com/topics/mysql-udf
使用請參考 - <a href="https://benjr.tw/105113" rel="noopener" target="_blank">https://benjr.tw/105113</a>
</li>
	<li><strong>lib_mysqludf_sys library</strong> - https://github.com/mysqludf/lib_mysqludf_sys</li>
</ol>