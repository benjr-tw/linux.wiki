測試環境為 CentOS 8 x86_64 (虛擬機)

__init__ , __str__ , __repr__ 是 Class 預設 method .下面來看一下使用的時機點.

<ul>
	<li><strong>object.__init__(self[, ...])</strong> - https://docs.python.org/3/reference/datamodel.html#object.__init__
建構函式, 在建立新的 實體 (instance) 後會呼叫使用. 
</li>
	<li><strong>object.__str__(self)</strong> - https://docs.python.org/3/reference/datamodel.html#object.__str__
可以透過 str(object) 呼叫使用或是透過內建函數 format() 與 print() 直接使用.
</li>
	<li><strong>object.__repr__(self)</strong> - https://docs.python.org/3/reference/datamodel.html#object.__repr__
可以透過內建函數 repr() 呼叫使用.
</li>
</ul>

Class 範例如下.
```bash
[root@localhost ~]# vi computer3.py
# Computer Class
class Computer:
    # Constructor
    def __init__(self , brand , color):
        # Attribute
        self.brand = brand
        self.color = color

    # Method
    def __str__(self):
       return f"STR: This Computer brand is {self.brand} and Color is {self.color}."
    def __repr__(self):
       return f"REPR: This Computer brand is {self.brand} and Color is {self.color}."

#Object
Customer1=Computer("apple","sliver")

print (Customer1)
print (str(Customer1))

print (repr(Customer1))
```

執行結果
```bash
[root@localhost ~]# python3 computer3.py
STR: This Computer brand is apple and Color is sliver.
STR: This Computer brand is apple and Color is sliver.
REPR: This Computer brand is apple and Color is sliver.
```

說明:
<ul>
	<li><strong>__init__ </strong>
建構式 (Constructor) __init__() method (方法) 是 Class 預設 method 之一  ,會在建立 instance 後執行.

需 self 參數(代表該物件的本身)，其他輸入參數使用逗號來區隔.

```bash
    def __init__(self , brand , color):
        # Attribute
        self.brand = brand
        self.color = color
```
建立 instance .
```bash
Customer1=Computer("apple","sliver")
```

</li>
	<li><strong>__str__</strong>
透過 str() 或是直接使用 print (instance) 時.

```bash
    def __str__(self):
       return f"STR: This Computer brand is {self.brand} and Color is {self.color}."
```
```bash
print (Customer1)
print (str(Customer1))
```

執行結果
```bash
STR: This Computer brand is apple and Color is sliver.
STR: This Computer brand is apple and Color is sliver.
```
</li>
	<li><strong>__repr__</strong>
透過 repr() 時.

```bash
    def __repr__(self):
       return f"REPR: This Computer brand is {self.brand} and Color is {self.color}."
```

```bash
print (repr(Customer1))
```

執行結果
```bash
REPR: This Computer brand is apple and Color is sliver.
```
</li>
</ul>

__str__ , __repr__ 使用上是有差別的,很多說明使用時間當作範例來看他們之間的差異性.
```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52) 
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import datetime
>>> today = datetime.datetime.now()
```
<ul>
	<li><strong>__str__</strong>
建議使用於用戶端.

```bash
>>> print(str(today))
2022-05-18 21:07:11.455780
```
</li>
	<li><strong>__repr__</strong>
建議使用於開發人員.

```bash
>>> print(repr(today))
datetime.datetime(2022, 5, 18, 21, 7, 11, 455780)
```
</li>
</ul>