測試環境為 CentOS 8 x86_64 (虛擬機)

參考文章 – https://medium.com/ccclub/ccclub-python-for-beginners-tutorial-bf0648108581

Python 提供 檔案物件 file object 來存取檔案.

開啟檔案 open()
```bash
open(file, mode='模式')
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

檔案範本
```bash
[root@localhost ~]# cat PythonSample.txt 
Python number one
Taiwan number one
```

直接進入 Python command 模式,來試試不同讀取檔案的方式.
```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52) 
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
```

<ul>
	<li><strong>file.read()</strong>

```bash
f1=open('PythonSample.txt','r')
words = f1.read()
type(words)
f.close()
```
執行結果
```bash
>>> f1=open('PythonSample.txt','r')
>>> words = f1.read()
>>> print(words)
Python number one
Taiwan number one

>>> type(words)
<class 'str'>

>>> f.close()
```

</li>
	<li><strong>file.readline()</strong>
每次讀一行.

```bash
f1=open('PythonSample.txt','r')
words = f1.readline()
print(words)
type(words)
f.close()
```
執行結果
```bash
>>> f1=open('PythonSample.txt','r')
>>> words = f1.readline()
>>> print(words)
Python number one

>>> type(words)
<class 'str'>

>>> f.close()
```

</li>
	<li><strong>file.readlines()</strong>
讀取的資料存放成 list (串列).

```bash
f1=open('PythonSample.txt','r')
for lines in f1.readlines():
    print(lines)
type(words)
f.close()
```
執行結果
```bash
>>> f1=open('PythonSample.txt','r')
>>> for lines in f1.readlines():
...     print(lines)
... 
Python number one

Taiwan number one

>>> type(words)
<class 'list'>
>>> f.close()
```

</li>
	<li><strong>file.write()</strong>
寫入檔案.

```bash
f = open('PythoneWrite.txt', 'w')
f.write("Write file")
f.close()
```
執行結果
```bash
>>> f = open('PythoneWrite.txt', 'w')
>>> f.write("Write file")
10
>>> f.close()
>>> 
[2]+  已停止               python3
[root@localhost ~]# cat PythoneWrite.txt
Write file
```

</li>
	<li><strong>file.writelines()</strong>
寫入檔案.其資料格式須為 list (陣列).

```bash
f = open('PythoneWrite.txt', 'w')
data1 = ["Python write file\n","Sample here"]
f.writelines(data1)
f.close()
```
執行結果
```bash
>>> f = open('PythoneWrite.txt', 'w')
>>> data1 = ["Python write file\n","Sample here"]
>>> f.writelines(data1)
>>> f.close()
>>> 
[3]+  已停止               python3
[root@localhost ~]# cat PythoneWrite.txt
Python write file
Sample here
```

</li>
	<li><strong>file.seek()</strong>
有個指標來標記檔案目前在哪一行,指標在讀取所有資料後就會指向在檔案最後,再次去讀取檔案就讀不到資料(因為指標已經在最後了),須透過 seek()重新指定檔案的指標 (0 表示為檔案最前面).

```bash
f1=open('PythonSample.txt','r')
words = f1.read()
print(words);

words = f1.read()
print(words);

f1.seek(0)
words = f1.read()
print(words);
```
執行結果
```bash
>>> f1=open('PythonSample.txt','r')
>>> words = f1.read()
>>> print(words);
Python number one
Taiwan number one

>>> words = f1.read()
>>> print(words);

>>> f1.seek(0)
0
>>> words = f1.read()
>>> print(words);
Python number one
Taiwan number one
```

</li>
	<li><strong>file.tell()</strong>
指出目前檔案指標( 0 表示檔案的最前面)在哪裡.

```bash
f1=open('PythonSample.txt','r')
words = f1.readline(3)
print(words);
print(f1.tell());
```

執行結果
```bash
>>> f1=open('PythonSample.txt','r')
>>> words = f1.readline(3)
>>> print(words);
Pyt
>>> print(f1.tell());
3
```</li>
</ul>