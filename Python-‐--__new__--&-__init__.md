測試環境為 CentOS 8 x86_64 (虛擬機)

在 Class 裡 __new__ , __init__ 的差別.
<ul>
	<li><strong>object.__new__(cls[, ...])</strong> - https://docs.python.org/3/reference/datamodel.html#object.__new__
建構函式, Called to create a new instance of class cls. __new__() 
</li>
	<li><strong>object.__init__(self[, ...])</strong> - https://docs.python.org/3/reference/datamodel.html#object.__init__
初始化函式, Called after the instance has been created (by __new__())
</li>
</ul>
__new__() 與 __init__() 都是在建立 Instance 會去執行的 , __new__() 是在產生 Instance 前執行, __init__() 是產生 Instance 之後.

<ul>
	<li>參考範例 - https://www.gushiciku.cn/pl/pI4S/zh-tw

```bash
[root@localhost ~]# vi new_init1.py
class Test:
    def __new__(cls):
        print('__new__')
        return super().__new__(cls)
    def __init__(self):
        print('__init__')

Test=Test()
```
執行結果

```bash
[root@localhost ~]# python3 new_init1.py
__new__
__init__
```

說明:
__new__() 的返回值為新的 Instance,通過 super().__new__(cls[, ...]) 來使用.

```bash
        return super().__new__(cls)
```
</li>
	<li>參考範例 - https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/374044/

```bash
[root@localhost ~]# vi new_init2.py
class PositiveInteger(int):
    def __new__(cls, value):
        return super(PositiveInteger, cls).__new__(cls, abs(value))
i = PositiveInteger(-3)
print (i)
```
執行結果

```bash
[root@localhost ~]# python3 new_init2.py
3
```

說明:
在回傳新 Instance 時就透過 abs 函數把數值轉成正數.

```bash
        return super(PositiveInteger, cls).__new__(cls, abs(value))
```
</li>
</ul>