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

<strong>JSON 語法</strong>
<ul>
	<li>JSON - <a href="http://benjr.tw/103200" target="_blank" rel="noopener noreferrer">http://benjr.tw/103200</a>
</li>
	<li>Nested Object 的 JSON - <a href="http://benjr.tw/103211" target="_blank" rel="noopener noreferrer">http://benjr.tw/103211</a></li>
	<li>JSON Path - <a href="http://benjr.tw/103526" rel="noopener" target="_blank">http://benjr.tw/103526</a>
</li>
</ul>

<strong>JSON 函數</strong>
<ul>
	<li>常用 JSON 函數 - <a href="http://benjr.tw/103860" rel="noopener noreferrer" target="_blank">http://benjr.tw/103860</a>
</li>
	<li>JSON_KEYS , JSON_QUERY , JSON_VALUE 與 JSON_EXTRACT - <a href="http://benjr.tw/103237" rel="noopener noreferrer" target="_blank">http://benjr.tw/103237</a>
</li>
	<li>JSON_CONTAINS - <a href="http://benjr.tw/103258" rel="noopener noreferrer" target="_blank">http://benjr.tw/103258</a>
</li>
	<li>JSON_MERGE , JSON_MERGE_PRESERVE - <a href="http://benjr.tw/103395" rel="noopener noreferrer" target="_blank">http://benjr.tw/103395</a>
</li>
	<li>JSON_SEARCH - <a href="http://benjr.tw/103447" rel="noopener noreferrer" target="_blank">http://benjr.tw/103447</a>
</li>	
        <li>JSON_TYPE , JSON_LENGTH 與 JSON_DEPTH - <a href="http://benjr.tw/103896" rel="noopener noreferrer" target="_blank">http://benjr.tw/103896</a>
</li>
        <li>JSON_QUOTE , JSON_UNQUOTE - <a href="http://benjr.tw/104064" rel="noopener noreferrer" target="_blank">http://benjr.tw/104064</a>
</li>
</ul>

<strong>綜合應用</strong>
<ul>
	<li>JSON 轉成 Table (Rows & Columns) - <a href="http://benjr.tw/103501" rel="noopener" target="_blank">http://benjr.tw/103501</a>
</li>
        <li>Convert CSV to JSON - <a href="http://benjr.tw/103317" target="_blank" rel="noopener noreferrer">http://benjr.tw/103317</a></a>
</li>
        <li>JSON 陣列加總函數 (SUM JSON Array) - <a href="https://benjr.tw/16112" target="_blank" rel="noopener noreferrer">https://benjr.tw/16112</a></a>
</li>
        <li>Remove JSON None (or null) attributes - <a href="https://benjr.tw/105135" target="_blank" rel="noopener noreferrer">https://benjr.tw/105135</a></a>
</li>
</ul>