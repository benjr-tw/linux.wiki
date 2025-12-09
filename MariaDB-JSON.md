測試環境為 CentOS 8 x86_64

使用關聯式資料庫（ RDBMS : Relational Database Management System ）的 MariaDB 也可以儲存與查詢 NoSQL ( Not Only SQL : 使用非關聯式資料庫的資料庫,資料儲存不需要固定的欄位 ) 的 JSON ( JavaScript Object Notation ）資料格式.

先來看一下 JSON 不同的資料類型 (透過 JSON_TYPE 函數來檢視目前資料是哪一種型態)： 
<ol>
	<li>物件 (Object) : 使用 { }  , 無序成對 (pair) 的 {鍵 Key name :值 value}  方式來儲存,鍵值之間使用逗號來分隔.

```bash
MariaDB [(none)]> SELECT JSON_TYPE('{"A":"1"}');
+------------------------+
| JSON_TYPE('{"A":"1"}') |
+------------------------+
| OBJECT                 |
+------------------------+
1 row in set (0.000 sec)
```

</li>
	<li>陣列 (Array) : 使用 [ ]  , 資料彼此間使用逗號來分割,如：[value, value] .

```bash
MariaDB [(none)]> SELECT JSON_TYPE('[0,1]');
+--------------------+
| JSON_TYPE('[0,1]') |
+--------------------+
| ARRAY              |
+--------------------+
1 row in set (0.000 sec)
```

</li>
	<li>數字 (Number) : 直接使用整數 (INTEGER) 或是浮點數 (DOUBLE).

```bash
MariaDB [(none)]> SELECT JSON_TYPE('0');
+----------------+
| JSON_TYPE('0') |
+----------------+
| INTEGER        |
+----------------+
1 row in set (0.000 sec)

MariaDB [(none)]> SELECT JSON_TYPE('0.1');
+------------------+
| JSON_TYPE('0.1') |
+------------------+
| DOUBLE           |
+------------------+
1 row in set (0.000 sec)
```

</li>
	<li>字串 (String) : 使用 "" (括號)來表示字串.

```bash
MariaDB [(none)]> SELECT JSON_TYPE('"ST"');
+-------------------+
| JSON_TYPE('"ST"') |
+-------------------+
| STRING            |
+-------------------+
1 row in set (0.000 sec)
```

</li>
	<li>布林函數 (Boolean) : 使用 TRUE 或 FALSE.

```bash
MariaDB [(none)]> SELECT JSON_TYPE('true');
+-------------------+
| JSON_TYPE('true') |
+-------------------+
| BOOLEAN           |
+-------------------+
1 row in set (0.000 sec)

MariaDB [(none)]> SELECT JSON_TYPE('false');
+--------------------+
| JSON_TYPE('false') |
+--------------------+
| BOOLEAN            |
+--------------------+
1 row in set (0.000 sec)
```

</li>
	<li>NULL 類型.

```bash

MariaDB [(none)]> SELECT JSON_TYPE(NULL);
+-----------------+
| JSON_TYPE(NULL) |
+-----------------+
| NULL            |
+-----------------+
1 row in set (0.000 sec)
```

</li>
</ol>