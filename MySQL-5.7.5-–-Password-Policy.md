測試環境 CentOS 7

因為大多是實驗性質,我 MySQL 通常會使用很簡單的密碼,但現在會出現以下的錯誤訊息.

```bash
Failed! Error: Your password does not satisfy the current policy requirements
```



```bash
[root@localhost ~]# mysql -u root -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 5
Server version: 5.7.43 MySQL Community Server (GPL)

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
```


因為 Password Policy 我們沒辦法設定簡單密碼.

```bash
mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('111111');
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```


<h3><strong>validate_password_policy = LOW</strong></h3>
第一種方式就是可以把 Policy 降低.

```bash
mysql> SET GLOBAL validate_password_policy = LOW;
Query OK, 0 rows affected (0.00 sec)
```


雖然已經設定成 Low 但密碼不能像是 111111 之類的.

```bash
mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('111111');
ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
```


```bash
mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('12345678');
Query OK, 0 rows affected, 1 warning (0.00 sec)
```


如要成預設需在 my.cnf 加入參數.

```bash
[root@localhost ~]# vi /etc/my.cnf
[mysqld]
validate_password_policy=LOW
```


啟動服務.

```bash
[root@localhost ~]# systemctl start mysqld
```



<h3><strong>UNINSTALL PLUGIN validate_password</strong></h3>
另外一種方式就是將 validate_password PLUGIN 移除.

```bash
mysql> UNINSTALL PLUGIN validate_password;
Query OK, 0 rows affected (0.00 sec)
```


```bash
mysql> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('111111');
Query OK, 0 rows affected, 1 warning (0.00 sec)
```
