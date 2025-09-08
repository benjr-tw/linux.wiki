測試環境為 CentOS 8 x86_64 (虛擬機)

參考範例 - https://note.charlestw.com/python-how-to-connect-sqlite/

python 可以將資料儲存在 sqlite 資料庫裡.
```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52) 
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
```

匯入 sqlite3 套件.
```bash
>>> import sqlite3
```

透過 sqlite3.connect 連線到資料庫檔案,沒有該資料庫檔案時會自動建立在現行路徑.
```bash
>>> con = sqlite3.connect('sqlite.db')
```
回傳 con 為 sqlite3.Connection 物件.

透過剛剛建立的 con 物件來建立 cursoe 物件.
```bash
>>> cur = con.cursor()
```

之後就可以透過這個 sqlite3.Cursor 物件來執行 SQL Query.下面先來看一下基本的 SQL 語法.

<ul>
	<li><strong>CREATE TABLE</strong>
使用 SQL 語法 CREATE TABLE 建立資料表(使用 IF NOT EXISTS 時該資料表不存在時才會建立).
```bash
>>> cur.execute("CREATE TABLE IF NOT EXISTS Employee (Name CHAR(20),Dept CHAR(20),JobTitle CHAR(20))")
<sqlite3.Cursor object at 0x7f12c257bc70>
```
</li>
	<li><strong>INSERT</strong>
使用 SQL 語法 INSERT INTO 一次插入多筆資料.
```bash
>>> cur.execute("INSERT INTO Employee VALUES ('Ben','Testing','Engineer'), ('Afa','Power','Engineer')")
<sqlite3.Cursor object at 0x7f12c257bc70>
```

其他插入資料方法.

單筆資料.
```bash
>>> cur.execute("INSERT INTO employee VALUES ('Ben','Testing','Engineer')")
<sqlite3.Cursor object at 0x7f12c257bc70>
```

指定欄位.
```bash
>>> cur.execute("INSERT INTO employee (Name , Dept) VALUES ('Afa','Power')")
<sqlite3.Cursor object at 0x7f12c257bc70>
```

多筆資料, 使用 cur 物件的 executemany 方法(Method).
```bash
>>> sqldata = [('Ben','Testing','Engineer'), ('Afa','Power','Engineer')]
>>> cur.executemany("INSERT INTO Employee VALUES(? , ? , ?)", sqldata)
<sqlite3.Cursor object at 0x7f0d881beb20>
```
</li>
	<li><strong>SELECT</strong>
使用 SQL 語法 SELECT 讀取資料表資料.
```bash
>>> data1=cur.execute("SELECT * FROM Employee")
```

資料可以透過以下幾種方式來觀看.
```bash
>>> list(data1)
[('Ben', 'Testing', 'Engineer'), ('Afa', 'Power', 'Engineer')]
```

fetchall method.
```bash
>>> cur.fetchall()
[('Ben', 'Testing', 'Engineer'), ('Afa', 'Power', 'Engineer')]
```

或是透過 for in 迴圈.
```bash
>>> for row in cur.execute('SELECT * FROM Employee'):
...     print(row)
... 
('Ben', 'Testing', 'Engineer')
('Afa', 'Power', 'Engineer')
```
</li>
</ul>

將資料儲存到資料庫檔案.
```bash
>>> con.commit()
```

關閉資料庫連線.
```bash
>>> con.close()
```

<h3><strong>其他 SQLite 項目</strong></h3>
<ol>
	<li>關於 SQL 基礎 INSERT , SELECT , UPDATE , DELETE  
語法請參考 - <a href="https://benjr.tw/95609" rel="noopener" target="_blank">https://benjr.tw/95609</a>
</li>
	<li>SQLite 是無法建立 Function 或是 Procedure
可以透過 python 提供 sqlite3 物件提供的 create_function 來建立相對應的 function - https://pynative.com/python-sqlite-create-or-redefine-sqlite-functions/
</li>
	<li>SQLite 的 db 
可以直接透過 DB Browser for SQLite 工具來查看其資料 - https://sqlitebrowser.org/dl/
</li>
	<li>REGEXP SQL Query 無法使用
需定義 REGEXP - <a href="https://benjr.tw/104785" rel="noopener" target="_blank">https://benjr.tw/104785</a>
</li>
</ol>