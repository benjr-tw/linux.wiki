測試環境為 CentOS 8 x86_64 (虛擬機)

一般宣告的 List（串列）資料型態,其資料不好搜尋到,這時候可以使用 dict ( dictionary ),資料是由 key (鍵值,可使用 括字串(str),整數(int)與浮點數(float) ) + Value (值,可以為任何東西)

定義使用大括號{} 來表示為 dic ,內的格式為 key:valu ( pair 組成 並由逗點隔開) 如下.
```bash
Computer1={"CPU":"Intel" , "MEM":["Hynix 16G","Hynix 16G"] , "Disk":"Samsung"}
```

其他資料型態
<ol>
	<li><strong>String</strong> - <a href="https://benjr.tw/104605" rel="noopener" target="_blank">https://benjr.tw/104605</a>
使用單,雙 或是 三重引號來表示為字串.
</li>
	<li><strong>List</strong> - <a href="https://benjr.tw/104232" rel="noopener" target="_blank">https://benjr.tw/104232</a>
使用 中括弧 [ ] 表示 ,其中資料用逗號做區隔.
</li>	
	<li><strong>dic</strong> - <a href="https://benjr.tw/104234" rel="noopener" target="_blank">https://benjr.tw/104234</a>
使用 大括弧 { } 表示 ,格式為 key:valu ( pair 組成 並由逗點隔開).
</li>
        <li><strong>Tuple</strong> - <a href="https://benjr.tw/104461" rel="noopener" target="_blank">https://benjr.tw/104461</a>
使用 小括號 ( ) 表示 ,其中資料用逗號做區隔.
</li>
	<li><strong>set</strong> - <a href="https://benjr.tw/104696" rel="noopener" target="_blank">https://benjr.tw/104696</a>
大括弧 { } 表示 ,其中資料用逗號做區隔.
</li>
</ol>

要存取 dic 只需指定其 Key 值(陣列可以指定位置).
```bash
[root@localhost ~]# vi dic1.py
Computer1={"CPU":"Intel" , "MEM":["Hynix 16G","Hynix 16G"] , "Disk":"Samsung"}
print(Computer1["CPU"])
print(Computer1["MEM"])
print(Computer1["MEM"][0])
```

執行結果.
```bash
[root@localhost ~]# python3 dic1.py
Intel
['Hynix 16G', 'Hynix 16G']
Hynix 16G
```

<ul>
	<li><strong>get (method)</strong>
如資料不存在會回傳 Error ,建議透過 dic 的 get (method) 來存取. 

```bash
[root@localhost ~]# vi dic2.py
Computer1={"CPU":"Intel" , "MEM":["Hynix 16G","Hynix 16G"] , "Disk":"Samsung"}
print(Computer1["IO"])
```

執行結果.
```bash
[root@localhost ~]# python3 dic2.py
Traceback (most recent call last):
  File "dic2.py", line 2, in <module>
    print(Computer1["IO"])
KeyError: 'IO'
```

```bash
[root@localhost ~]# vi dic3.py
Computer1={"CPU":"Intel" , "MEM":["Hynix 16G","Hynix 16G"] , "Disk":"Samsung"}
print(Computer1.get("CPU" , 'Not Found'))
print(Computer1.get("IO" , 'Not Found'))
```

執行結果.
```bash
[root@localhost ~]# python3 dic3.py
Intel
Not Found
```
</li>
	<li><strong>keys & values (method)</strong>
要檢視 Key 值.

```bash
[root@localhost ~]# vi dic4.py
Computer1={"CPU":"Intel" , "MEM":["Hynix 16G","Hynix 16G"] , "Disk":"Samsung"}
print(Computer1.keys())
print(Computer1.values())
```

執行結果.
```bash
[root@localhost ~]# python3 dic4.py
dict_keys(['CPU', 'MEM', 'Disk'])
dict_values(['Intel', ['Hynix 16G', 'Hynix 16G'], 'Samsung'])
```
</li>
</ul>

以下是 dic 物件的 method , 參考文件 - https://docs.python.org/3/library/stdtypes.html#typesmapping
<ul>
	<li>list(d)
</li>
	<li>len(d)
</li>
	<li>iter(d)
</li>
	<li>clear()
</li>
	<li>copy()
</li>
	<li>get(key[, default])
</li>
	<li>items()
</li>
	<li>keys()
</li>
	<li>pop(key[, default])
</li>
	<li>popitem() 
</li>
	<li>reversed(d)
</li>
	<li>setdefault(key[, default])
</li>
	<li>update([other])
</li>
	<li>update()
</li>
	<li>values()</li>
</ul>