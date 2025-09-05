測試環境為 CentOS 8 x86_64 (虛擬機)

下面來看一下 Function 函數與 Return 回傳值的使用.

```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52)
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
```

<strong>function (def)</strong>
透過 def 來建立 multi function ( 需輸入參數 n 跟 m ).

```bash
>>> def multi(n,m):
...     print(n*m)
...
```

執行結果.
```bash
>>> multi(2,3)
6
```

<strong>Return</strong>
使用 return 回傳值.

```bash
>>> def multi(n,m):
...     return n*m
...
```

執行結果.

```bash
>>> print(multi(2,3))
6
```

以上簡單說明完 Function 與 Return 的使用方式,下面來詳細看一下其進階的使用方式.

<h3><strong>Function</strong></h3>
<ul>
	<li><strong>預設引數值</strong>
使用預設 輸入參數 n=1 跟 m=1 .

```bash
>>> def multi(n=1,m=1):
...     return n*m
...
```

執行結果.

```bash
>>> print(multi())
1
```
說明:
當無輸入參數時,使用預設參數 n=1 跟 m=1 .

```bash
>>> print(multi(3))
3
```
說明:
當只有一輸入參數時, m 使用預設參數 1 .

```bash
>>> print(multi(3,4))
12
```
說明:
參數皆有值
</li>
	<li><strong>關鍵字引數</strong>
在呼叫函數時指定其參數名稱.

```bash
>>> def multi(n=1,m=1):
...     return n*m
```

執行結果.

```bash
>>> print(multi(m=2))
2
```
說明:
指定輸入參數 m=2 ,n 使用預設參數為 1. 

```bash
>>> print(multi(n=3,m=2))
6
>>> print(multi(m=3,n=2))
6
```
說明:
指定輸入參數 n=3 與 m=2.

```bash
>>> print(multi(n=5))
5
```
說明:
指定輸入參數 n=5 ,m 使用預設參數為 1. 
</li>
	<li><strong>*args (*) , **kwargs (**)</strong>
請參考 - <a href="https://benjr.tw/104484" rel="noopener" target="_blank">https://benjr.tw/104484</a>
</li>
</ul>

<h3><strong>Return</strong></h3>
<ul>
	<li>範例 : 回傳數字( int , float ) ,字串( str )
回傳字串( str )

```bash
>>> def returnfun():
...     return "Test Result"
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
'Test Result'
>>> type(result)
<class 'str'>
```

回傳數字( int ) 

```bash
>>> def returnfun():
...     return 12
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
12
>>> type(result)
<class 'int'>
```

回傳浮點數( float ) 

```bash
>>> def returnfun():
...     return 12.1
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
12.1
>>> type(result)
<class 'float'>
```
</li>
	<li>範例 : 回傳串列( list )

```bash
>>> def returnfun():
...     return [12.1 , 1 , "Test"]
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
[12.1, 1, 'Test']
>>> type(result)
<class 'list'>
```
</li>
	<li>範例 : 回傳 元組 ( tuple )
Tuple 跟 List 資料型態物件類似,但 Tuple 為 不可變（ Immutable） 使用者無法新增,刪除,修改其內容,並 使用 小括號表示為 Tuple 資料型態.

```bash
>>> def returnfun():
...     return (1 , "test" , 1,5)
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
(1, 'test', 1, 5)
>>> type(result)
<class 'tuple'>
```
</li>
	<li>範例 : 回傳字典( dict )
dict ( dictionary ),資料是由 key (鍵值,可使用 括字串(str),整數(int)與浮點數(float) ) + Value (值,可以為任何東西).定義使用大括號{} 來表示為 dic ,內的格式為 key:valu ( pair 組成 並由逗點隔開)

```bash
>>> def returnfun():
...     return {"v1":12.1 ,2:1 , "v3":"Test"}
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
{'v1': 12.1, 2: 1, 'v3': 'Test'}
>>> type(result)
<class 'dict'>
```
</li>
	<li>範例 : 回傳多個資料
回傳多個資料時一樣是 Tuple 資料型別.

```bash
>>> def returnfun():
...     return 1 , "test"
...
```
執行結果.

```bash
>>> result=returnfun()
>>> result
(1, 'test')
>>> type(result)
<class 'tuple'>
```

可以使用多個物件來承接資料.

```bash
>>> result1 , result2 =returnfun()
>>> result1
1
>>> type(result1)
<class 'int'>
>>> result2
'test'
>>> type(result2)
<class 'str'>
```
</li>
</ul>