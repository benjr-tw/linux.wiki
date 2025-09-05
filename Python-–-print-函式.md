測試環境為 CentOS 8 x86_64 (虛擬機)

print 函式 它是 Python 的內建函式–  https://docs.python.org/zh-tw/3.11/library/functions.html#print 使用方式如下.

```bash
print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)
```

參考文章 – https://openhome.cc/zh-tw/python/basics/io-format-encoding/#print-函式

```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52) 
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
```

來看幾個範例說明.
<ul>
	<li><h3><strong>sep=' ' & end='\n'</strong></h3>

```bash
>>> print('Test' , 1, 2, 3, sep=':' , end='\n')
Test:1:2:3
```

說明:
<ul>
	<li><strong>sep</strong> - 分隔字元(預設為空白字元)
</li>
	<li><strong>end</strong> - 輸出後的最後一個字元(預設值為 '\n')</li>
</ul>
</li>
	<li><h3><strong>file=sys.stdout</strong></h3>

```bash
>>> print('Test' , 1, 2, 3, file = open('data.txt', 'w'))
```
執行結果

```bash
[root@localhost ~]# cat data.txt
Test 1 2 3
```

說明:
這邊使用到 open 函數,成功會回傳 file object.

```bash
open(file, mode='r', buffering=- 1, encoding=None, errors=None, newline=None, closefd=True, opener=None)
``` 

有以下模式
<ul>
	<li><strong>r</strong> - Read 唯讀模式.
</li>
	<li><strong>w</strong> - Write 寫入模式,當檔案不存在時新增檔案,檔案存在時覆寫原檔案.
</li>
	<li><strong>x</strong> - open for exclusive creation, failing if the file already exists
</li>
	<li><strong>a</strong> - append 附加模式,新增內容到檔案的後面.
</li>
	<li><strong>b</strong> - binary mode
</li>
	<li><strong>t</strong> - text mode (default)
</li>
	<li><strong>+</strong> - open for updating (reading and writing)</li>
</ul>
</li>
	<li><h3><strong>str.format(*args, **kwargs)</strong></h3>
使用 string 字串物件的 format method 方法.

```bash
>>> print('{0:5d} 除以 {1:5d} 是 {2:10.2f}'.format(10, 3, 10 / 3))
   10 除以     3 是       3.33
```

說明:
format 裡的資料就對應到字串的 {} ,格式是參數詳細說明請參考 - https://docs.python.org/3/library/string.html#formatstrings
<ul>
	<li>{0:5d} 對應到 format(10, 3, 10 / 3) 裡的第 0 個資料 10(數字),並指定格式為 5d (5格空間的十進制數字)
</li>
	<li>{1:5d} 對應到 format(10, 3, 10 / 3) 裡的第 1 個資料 3(數字),並指定格式為 5d (5格空間的十進制數字)
</li>
	<li>{2:10.2f}' 對應到 format(10, 3, 10 / 3) 裡的第 2 個資料 10/3(數字),並指定格式為 10.2f (小數點前為 10 格空間,小數點後為 2 格空間)</li>
</ul>
</li>
	<li><h3><strong>f-string (Python 3.6 以上版本)</strong></h3> 
字串時以 f 或 F 作為開頭就可以將字串進行格式化,稱為 f-strings.

```bash
>>> name = 'Justin'
>>> print(f'Hello, {name}')
Hello, Justin
```

{ } 內可以為字串實例 (Instance) 也可以為運算式.

```bash
>>> print(f'{n:5d} 除以 {m:5d} 是 {10/3:10.2f}')
   10 除以     3 是       3.33
```
```bash
>>> n=10
>>> m=3
>>> print(f'{n:5d} 除以 {m:5d} 是 {n / m:10.2f}')
   10 除以     3 是       3.33
```

{ } 內可以為運算式,所以像是 if else 運算式等函式都可以呼叫.

```bash
>>> print(f'Hello, {"Guest" if name == None else name}')
Hello, Justin
```
</li>
</ul>