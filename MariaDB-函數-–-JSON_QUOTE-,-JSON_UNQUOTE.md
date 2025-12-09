測試環境為 CentOS 8 x86_64
JSON 有保留字元,可以直接用以下函數來轉換.

\"	Double quote (")
\b	Backslash
\f	Formfeed
\n	Newline (linefeed)
\r	Carriage return
\t	Tab
\\	Backslash (\)
\uXXXX	UTF-8 bytes for Unicode value XXXX

<h3><strong>JSON_QUOTE</strong></h3>
範例 : https://mariadb.com/kb/en/json_quote/

```bash
MariaDB [(none)]> SELECT JSON_QUOTE('A'), JSON_QUOTE("B"), JSON_QUOTE('"C"');
+-----------------+-----------------+-------------------+
| JSON_QUOTE('A') | JSON_QUOTE("B") | JSON_QUOTE('"C"') |
+-----------------+-----------------+-------------------+
| "A"             | "B"             | "\"C\""           |
+-----------------+-----------------+-------------------+
1 row in set (0.000 sec)
```


<h3><strong>JSON_UNQUOTE</strong></h3>
範例 : https://mariadb.com/kb/en/json_unquote/

```bash
MariaDB [(none)]> SELECT JSON_UNQUOTE('"Monty"');
+-------------------------+
| JSON_UNQUOTE('"Monty"') |
+-------------------------+
| Monty                   |
+-------------------------+
1 row in set (0.000 sec)

MariaDB [(none)]> SELECT JSON_UNQUOTE('\"Monty\"');
+---------------------------+
| JSON_UNQUOTE('\"Monty\"') |
+---------------------------+
| Monty                     |
+---------------------------+
1 row in set (0.000 sec)
```



