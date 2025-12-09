測試環境為 CentOS 8 x86_64 , Mariadb 10.3.17-1 (虛擬機)

MariaDB 版本需要 10.2.2 以上才有支援 Recursive Common Table Expressions .

什麼是 CTE : Common Table Expressions ,它可以把 SELECT 後整個 Table 儲存起來,共後續 SQL 語法來使用.詳細說明請參考 - <a href="http://benjr.tw/102498" rel="noopener" target="_blank">http://benjr.tw/102498</a>

什麼是 Recursive Common Table Expressions (適用於存取階層式的資料)我們直接來看 MariaDB 提供的範例 - https://mariadb.com/kb/en/recursive-common-table-expressions-overview/ (以下圖示皆是來至於此)來說明.

```bash
[root@localhost ~]# mysql -u root -p
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 2774
Server version: 10.3.27-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE testdb;
Query OK, 1 row affected (0.001 sec)

MariaDB [(none)]> USE testdb;
Database changed
MariaDB [testdb]> CREATE TABLE folks (id int(11) , name varchar(50),  father varchar(50) , mother varchar(50));
Query OK, 0 rows affected (0.008 sec)
```

資料為親子的關係(誰是誰的父母親).

```bash
INSERT INTO folks VALUES 
  ('100', 'Alex' , 20 , 30), 
  ('20', 'Dad' , 10 , NULL), 
  ('30', 'Mom', NULL , NULL), 
  ('10', 'Grandpa Bill' , NULL , NULL), 
  ('98', 'Sister Amy' , 20 , 30);
```

<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation.png" alt="" width="640" height="298" class="alignnone size-full wp-image-103487" /></a>


```bash
MariaDB [testdb]> INSERT INTO folks VALUES 
    ->   ('100', 'Alex' , 20 , 30), 
    ->   ('20', 'Dad' , 10 , NULL), 
    ->   ('30', 'Mom', NULL , NULL), 
    ->   ('10', 'Grandpa Bill' , NULL , NULL), 
    ->   ('98', 'Sister Amy' , 20 , 30);
Query OK, 5 rows affected (0.002 sec)
Records: 5  Duplicates: 0  Warnings: 0

MariaDB [testdb]> SELECT * FROM folks;
+------+--------------+--------+--------+
| id   | name         | father | mother |
+------+--------------+--------+--------+
|  100 | Alex         | 20     | 30     |
|   20 | Dad          | 10     | NULL   |
|   30 | Mom          | NULL   | NULL   |
|   10 | Grandpa Bill | NULL   | NULL   |
|   98 | Sister Amy   | 20     | 30     |
+------+--------------+--------+--------+
5 rows in set (0.001 sec)
```


我們要怎麼查詢 Alex 的親屬關係呢! 一般要透過好幾次的 SELECT 才能達成,透過 Recursive Common Table Expressions 可以快速達成.

```bash
WITH RECURSIVE ancestors AS (
SELECT * FROM folks
WHERE name = 'Alex'
UNION
SELECT f.*
FROM folks as f, ancestors AS a
WHERE
  f.id = a.father or f.id = a.mother
)
SELECT * FROM ancestors;
```


程式主要可以區分為兩區
<ul>
	<li><strong>Anchor Part</strong>
只會執行一次,資料為外部資料表.

```bash
SELECT * FROM folks
WHERE name = 'Alex'
```


</li>
	<li><strong>Recursive Part</strong>
會重複執行直到 Where 判斷為非,資料為 CTE 本身資料表.

```bash
SELECT f.*
FROM folks as f, ancestors AS a
WHERE
  f.id = a.father or f.id = a.mother
```

</li>
</ul>

執行結果:

```bash
MariaDB [testdb]> WITH RECURSIVE ancestors AS (
    -> SELECT * FROM folks
    -> WHERE name = 'Alex'
    -> UNION
    -> SELECT f.*
    -> FROM folks as f, ancestors AS a
    -> WHERE
    ->   f.id = a.father or f.id = a.mother
    -> )
    -> SELECT * FROM ancestors;
+------+--------------+--------+--------+
| id   | name         | father | mother |
+------+--------------+--------+--------+
|  100 | Alex         | 20     | 30     |
|   20 | Dad          | 10     | NULL   |
|   30 | Mom          | NULL   | NULL   |
|   10 | Grandpa Bill | NULL   | NULL   |
+------+--------------+--------+--------+
4 rows in set (0.001 sec)
```


為什麼結果是這樣,我們來看一下官方的說明:
<ol>
	<li>第一段 SELECT 會得到 Alex 本身的資料.

```bash
SELECT * FROM folks
WHERE name = 'Alex'
```

<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte1.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte1.png" alt="" width="600" height="313" class="alignnone size-full wp-image-103489" /></a>
</li>
	<li>第二段 SELECT 會得到 Alex 父母的資料.

```bash
SELECT f.*
FROM folks as f, ancestors AS a
WHERE
  f.id = a.father or f.id = a.mother
```

<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_2.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_2.png" alt="" width="600" height="320" class="alignnone size-full wp-image-103488" /></a>
<ul>
	<li>FROM folks as f, ancestors AS a
依據兩個 Table 來做 FROM folks as f(原本的資料) ancestors AS a(剛剛 SELECT Alex 的資料)
</li>
	<li>WHERE f.id = a.father or f.id = a.mother
比對 f(原本的資料)的 id 與 a(剛剛 SELECT Alex 的資料) 的 father 或是 mother 相同 id 的.</li>
</ul>

這時候 ancestors 資料表變成為 Alex 父母的資料.
<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_2b.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_2b.png" alt="" width="600" height="253" class="alignnone size-full wp-image-103491" /></a>
</li>
	<li>RECURSIVE 會重覆第二段 SELECT 會拿 Alex 父母的資料去做比對.
<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_3.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_3.png" alt="" width="600" height="263" class="alignnone size-full wp-image-103492" /></a>
這樣會查到 Alex 祖父母的資料.這時候 ancestors 資料表變成為 Alex 祖父母的資料.
<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_3b.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_3b.png" alt="" width="600" height="272" class="alignnone size-full wp-image-103493" /></a>
</li>
	<li>RECURSIVE 會重覆第二段 SELECT 會拿 Alex 祖父母的資料去做比對,沒有資料後就停止 RECURSIVE .
<a href="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_4.png"><img src="http://benjr.tw/wp-content/uploads/2021/04/rcte_computation_4.png" alt="" width="600" height="267" class="alignnone size-full wp-image-103494" /></a>
</li>
	<li>最後 UNION 這些資料.
</li>
	<li>最後透過 SELECT 讀取完整 ancestors 資料表的資料.

```bash
SELECT * FROM ancestors;
```

</li>
</ol>