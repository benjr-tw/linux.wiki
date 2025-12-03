測試環境為 CentOS 8 x86_64 虛擬機.
<ol>
	<li><strong>字串函數 ( String Functions ) 與 型別轉換 </strong> - <a href="http://benjr.tw/102953" rel="noopener noreferrer" target="_blank">http://benjr.tw/102953</a>
</li>
	<li><strong>數字函數 (Numeric Functions)</strong> - 這邊介紹.
</li>
	<li><strong>日期與時間函數 (Date & Time Functions)</strong> - <a href="http://benjr.tw/102964" rel="noopener noreferrer" target="_blank">http://benjr.tw/102964</a>
</li>
	<li><strong>資訊函數 (Information Functions)</strong> - <a href="http://benjr.tw/102961" rel="noopener noreferrer" target="_blank">http://benjr.tw/102961</a>
</li>
	<li><strong>GROUP BY 函數 (Aggregate Functions)</strong> - <a href="http://benjr.tw/102967" rel="noopener noreferrer" target="_blank">http://benjr.tw/102967</a>
</li>
	<li><strong>流程控制函數 (Control Flow Functions)</strong> - <a href="http://benjr.tw/102747" rel="noopener noreferrer" target="_blank">http://benjr.tw/102747</a>
</li>
</ol>

先建立一個測試用資料庫 (testdb) , 與 tables (employee) ,下面範例會使用到 . 格式為 K1 int(11) – auto_increment & PRIMARY KEY , Name char(20), Dept char(20), jobTitle char(20) ,email char(30) 以及 Salary int(11).

SELECT 查詢需注意資料庫字元編碼 Character Sets 與 文字排序 Collations ,請參考資料庫編碼 - <a href="http://benjr.tw/102156" rel="noopener noreferrer" target="_blank">http://benjr.tw/102156</a> .

```bash
[root@localhost ~]# mysql -u root -p
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 12
Server version: 10.3.11-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE testdb DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
Query OK, 1 row affected (0.001 sec)

MariaDB [(none)]> USE testdb;
Database changed
MariaDB [testdb]> CREATE TABLE employee (K1 int(11) NOT NULL auto_increment, Name char(20) NOT NULL, Dept char(20) NOT NULL, JobTitle char(20) NOT NULL, Salary int(11) NOT NULL , email char(30) NOT NULL, PRIMARY KEY (K1)) ;
Query OK, 0 rows affected (0.010 sec)
 
MariaDB [testdb]> DESCRIBE employee; 
+----------+----------+------+-----+---------+----------------+
| Field    | Type     | Null | Key | Default | Extra          |
+----------+----------+------+-----+---------+----------------+
| K1       | int(11)  | NO   | PRI | NULL    | auto_increment |
| Name     | char(20) | NO   |     | NULL    |                |
| Dept     | char(20) | NO   |     | NULL    |                |
| JobTitle | char(20) | NO   |     | NULL    |                |
| Salary   | int(11)  | NO   |     | NULL    |                |
| email    | char(30) | NO   |     | NULL    |                |
+----------+----------+------+-----+---------+----------------+
6 rows in set (0.004 sec)
```

透過 INSERT 新增加了五筆資料.

```bash
MariaDB [testdb]> INSERT INTO employee (Name , Dept , JobTitle , Salary , email) VALUES ('Ben' , 'Testing' , 'Engineer' , '45000' , 'ben@benjr.tw') , ('Afa' , 'Power' , 'Engineer' , '48000' , 'Afa@benjr.tw') , ('Boss' ,'Testing' , 'Manager' , '75000' , 'Boss@benjr.tw') , ('JoJo' , 'Testing' , 'Engineer' , '45000' , 'jojo@benjr.tw') ,  ('Ian' , 'PM' , 'Engineer' , '85000' , 'ian@benjr.tw');
Query OK, 5 rows affected (0.002 sec)
Records: 5  Duplicates: 0  Warnings: 0
 
MariaDB [testdb]> SELECT * FROM employee;
+----+------+---------+----------+--------+---------------+
| K1 | Name | Dept    | JobTitle | Salary | email         |
+----+------+---------+----------+--------+---------------+
|  1 | Ben  | Testing | Engineer |  45000 | ben@benjr.tw  |
|  2 | Afa  | Power   | Engineer |  48000 | Afa@benjr.tw  |
|  3 | Boss | Testing | Manager  |  75000 | Boss@benjr.tw |
|  4 | JoJo | Testing | Engineer |  45000 | jojo@benjr.tw |
|  5 | Ian  | PM      | Engineer |  85000 | ian@benjr.tw  |
+----+------+---------+----------+--------+---------------+
5 rows in set (0.001 sec)
```


<ul>
        <li><strong>ABS</strong>
取絕對值(非負數).

```bash
MariaDB [(none)]> SELECT ABS(-4); 
+---------+
| ABS(-4) |
+---------+
|       4 |
+---------+
1 row in set (0.001 sec)
```

</li>
        <li><strong>TRUNCATE</strong>
取小數點,不計算四捨五入,需計算四捨五入請使用 ROUND.

```bash
MariaDB [(none)]> SELECT TRUNCATE(100/3, 2); 
+--------------------+
| TRUNCATE(100/3, 2) |
+--------------------+
|              33.33 |
+--------------------+
1 row in set (0.001 sec)

MariaDB [(none)]> SELECT TRUNCATE(-1.25,1);
+-------------------+
| TRUNCATE(-1.25,1) |
+-------------------+
|              -1.2 |
+-------------------+
1 row in set (0.000 sec)

MariaDB [(none)]> SELECT ROUND(-1.25,1);
+----------------+
| ROUND(-1.25,1) |
+----------------+
|           -1.3 |
+----------------+
1 row in set (0.001 sec)
```

</li>
	<li><strong>ROUND</strong>
取小數點,四捨五入.

```bash
MariaDB [(none)]> SELECT ROUND(-1.23,1);
+----------------+
| ROUND(-1.23,1) |
+----------------+
|           -1.2 |
+----------------+
1 row in set (0.00 sec)

MariaDB [(none)]> SELECT ROUND(-1.25,1);
+----------------+
| ROUND(-1.25,1) |
+----------------+
|           -1.3 |
+----------------+
1 row in set (0.00 sec)
```

</li>
	<li><strong>SUM</strong>
計算數字加總. 

```bash
MariaDB [testdb]> SELECT SUM(Salary) FROM employee;
+-------------+
| SUM(Salary) |
+-------------+
|      298000 |
+-------------+
1 row in set (0.001 sec)
```

通常搭配 GROUP BY 使用,可以依據指定欄位將數字欄位把數字加總,還可以搭背 WITH ROLLUP 可以把分類的資料做個總結(數字部分),詳細範例請參考 - <a href="http://benjr.tw/98988" rel="noopener noreferrer" target="_blank">http://benjr.tw/98988</a> (GROUP BY , HAVING , ORDER BY 以及 LIMIT).

```bash
MariaDB [testdb]> SELECT Dept , SUM(Salary) FROM employee GROUP BY Dept;
+---------+-------------+
| Dept    | SUM(Salary) |
+---------+-------------+
| PM      |       85000 |
| Power   |       48000 |
| Testing |      165000 |
+---------+-------------+
3 rows in set (0.002 sec)
```

</li>
	<li><strong>AVG</strong>
計算數字平均.

```bash
MariaDB [testdb]> SELECT AVG(Salary) FROM employee;
+-------------+
| AVG(Salary) |
+-------------+
|  59600.0000 |
+-------------+
1 row in set (0.001 sec)
```

通常搭配 GROUP BY 使用.

```bash
MariaDB [testdb]> SELECT Dept , AVG(Salary) FROM employee GROUP BY Dept;
+---------+-------------+
| Dept    | AVG(Salary) |
+---------+-------------+
| PM      |  85000.0000 |
| Power   |  48000.0000 |
| Testing |  55000.0000 |
+---------+-------------+
3 rows in set (0.001 sec)
```

</li>
	<li><strong>MOD</strong>
取餘數,下面範例 11/3=3 餘2 (結果).

```bash
MariaDB [testdb]> SELECT 11 MOD 3; 
+----------+
| 11 MOD 3 |
+----------+
|        2 |
+----------+
1 row in set (0.000 sec)
```

</li>
	<li><strong>MAX , MIN</strong>
MAX() 函數會返回數值中最大的.

```bash
MariaDB [testdb]> SELECT MAX(Salary) FROM employee;
+-------------+
| MAX(Salary) |
+-------------+
|       85000 |
+-------------+
1 row in set (0.001 sec)

MariaDB [testdb]> SELECT Name , Dept , Salary FROM employee WHERE Salary = (SELECT MAX(Salary) FROM employee);
+------+------+--------+
| Name | Dept | Salary |
+------+------+--------+
| Ian  | PM   |  85000 |
+------+------+--------+
1 row in set (0.003 sec)
```

MIN() 函數會返回數值中最小的.

```bash
MariaDB [testdb]> SELECT MIN(Salary) FROM employee;
+-------------+
| MIN(Salary) |
+-------------+
|       45000 |
+-------------+
1 row in set (0.001 sec)

MariaDB [testdb]> SELECT Name , Dept , Salary FROM employee WHERE Salary = (SELECT MIN(Salary) FROM employee);
+------+---------+--------+
| Name | Dept    | Salary |
+------+---------+--------+
| Ben  | Testing |  45000 |
| JoJo | Testing |  45000 |
+------+---------+--------+
2 rows in set (0.001 sec)
```

</li>
	<li><strong>CONV</strong>
預設我們都使用 10 進制,要轉換可以透過 CONV 函數.

```bash
CONV(N,from_base,to_base)
```

下面範例把 F (16進制)轉換成為 15 (10進制)

```bash
MariaDB [(none)]> SELECT CONV('F',16,10);
+-----------------+
| CONV('F',16,10) |
+-----------------+
| 15              |
+-----------------+
1 row in set (0.001 sec)
```


Note : 16進制 (0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F)
</li>
</ul>