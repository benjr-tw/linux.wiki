測試環境為 CentOS 8 (虛擬機)

可以透過 select_dtypes 與 dtypes 函數來指定只顯示那種資料格式的欄位, Pandas 所使用的資料格式如下.

參考資料 - https://note.nkmk.me/en/python-pandas-dtype-astype/
<ul>
	<li><strong>int8</strong>		
8-bit signed integer
</li>
	<li><strong>int16</strong>	
16-bit signed integer
</li>
	<li><strong>int32</strong>
32-bit signed integer
</li>
	<li><strong>int64</strong>
64-bit signed integer
</li>
	<li><strong>uint8</strong>
8-bit unsigned integer
</li>
	<li><strong>uint16</strong>
16-bit unsigned integer
</li>
	<li><strong>uint32</strong>
32-bit unsigned integer
</li>
	<li><strong>uint64</strong>
64-bit unsigned integer
</li>
	<li><strong>float16</strong>
16-bit floating-point number
</li>
	<li><strong>float32</strong>
32-bit floating-point number
</li>
	<li><strong>float64</strong>
64-bit floating-point number
</li>
	<li><strong>float128</strong>
128-bit floating-point number
</li>
	<li><strong>complex64</strong>
64-bit complex floating-point number
</li>
	<li><strong>complex128</strong>
128-bit complex floating-point number
</li>
	<li><strong>complex256</strong>
256-bit complex floating-point number
</li>
	<li><strong>bool</strong>
Boolean (True or False)
</li>
	<li><strong>unicode</strong>
Unicode string
</li>
	<li><strong>object</strong>
Python objects</li>
</ul>

安裝所需模組
```bash
[root@localhost ~]# pip install pandas
```

匯入模組
```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Sep 10 2021, 09:13:53)
[GCC 8.5.0 20210514 (Red Hat 8.5.0-3)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import pandas as pd
```

資料範例.
```bash
df = pd.DataFrame({
    "Class":
    {
        "Ben": 'A1',
        "Alex": 'A1',
        "Jeff": 'B1',
        "Dexter": 'B1'
    },
    "Chinese":
    {
        "Ben": 68,
        "Alex": 86,
        "Jeff": 57,
        "Dexter": 95
    },
    "English":
    {
        "Ben": 63,
        "Alex": 92,
        "Jeff": 83,
        "Dexter": 89
    },
    "Math":
    {
        "Ben": 65,
        "Alex": 89,
        "Jeff": 77,
        "Dexter": 100
    }
})
```

```bash
>>> df
       Class  Chinese  English  Math
Ben       A1       68       63    65
Alex      A1       86       92    89
Jeff      B1       57       83    77
Dexter    B1       95       89   100
```

透過以下兩種方式.
<h3><strong>select_dtypes</strong></h3>

```bash
>>> df.select_dtypes(include=['int64','float64'])
        Chinese  English  Math
Ben          68       63    65
Alex         86       92    89
Jeff         57       83    77
Dexter       95       89   100
```
```bash
>>> list(df.select_dtypes(include=['int64','float64']))
['Chinese', 'English', 'Math']
```

<h3><strong>dtypes</strong></h3>

```bash
>>> df.dtypes
Class      object
Chinese     int64
English     int64
Math        int64
dtype: object
```

```bash
>>> df.columns
Index(['Class', 'Chinese', 'English', 'Math'], dtype='object')
>>> df.dtypes=='int64'
Class      False
Chinese     True
English     True
Math        True
dtype: bool
```

```bash
>>> df.columns[df.dtypes=='int64']
Index(['Chinese', 'English', 'Math'], dtype='object')
```

```bash
>>> list(df.columns[df.dtypes=='int64'])
['Chinese', 'English', 'Math']
```