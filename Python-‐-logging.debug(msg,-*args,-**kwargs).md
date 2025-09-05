測試環境為 CentOS 8 x86_64 (虛擬機)

參考文章 – https://docs.python.org/3/library/logging.html

在使用 ogging  以下 Method ,可以發現參數除了 msg 後面接著 *args, **kwargs 這是要怎麼使用?
<ul>
	<li>logging.debug(msg, *args, **kwargs)
</li>
	<li>logging.info(msg, *args, **kwargs)
</li>
	<li>logging.warning(msg, *args, **kwargs)
</li>
	<li>logging.error(msg, *args, **kwargs)
</li>
	<li>logging.critical(msg, *args, **kwargs)
</li>
	<li>logging.exception(msg, *args, **kwargs)
</li>
	<li>logging.log(level, msg, *args, **kwargs)</li>
</ul>

下面來看一下.
<ul>
	<li><strong>*args</strong>
使用上跟 print 字串一樣.
</li>
	<li><strong>**kwargs</strong>
kwargs (keyword arguments) 有 3 種使用方式.
<ol>
	<li><strong>exc_info</strong> - 看不懂
</li>
	<li><strong>stack_info</strong> - 看不懂
</li>
	<li><strong>extra</strong> - 在 formatter 來定義哪些資訊是透過字典 dict 資料型態物件來獲取.
字典 dict 資料型態物件定義使用大括號{} 來表示為 dic ,內的格式為 key:valu ( pair 組成 並由逗點隔開) 如下.

```bash
 d = {'clientip': '192.168.0.1', 'user': 'fbloggs'}
```

</li>
</ol>
</li>
</ul>

看一下下面範例

```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Mar 25 2022, 11:15:52) 
[GCC 8.5.0 20210514 (Red Hat 8.5.0-10)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import logging
>>> FORMAT = '%(asctime)s %(clientip)-15s %(user)-8s %(message)s'
>>> logging.basicConfig(format=FORMAT)
>>> d = {'clientip': '192.168.0.1', 'user': 'fbloggs'}
>>> logging.warning('Protocol problem: %s', 'connection reset', extra=d)
2022-05-31 16:28:51,850 192.168.0.1     fbloggs  Protocol problem: connection reset
```

說明:
Formatter 格式請參考說明 – https://docs.python.org/3/library/logging.html#logrecord-attributes , 其中 clientip 與 user 是透過字典 dict 資料型態物件來獲取. 
```bash
FORMAT = '%(asctime)s %(clientip)-15s %(user)-8s %(message)s'
logging.basicConfig(format=FORMAT)
```

logging.warning 這邊使用到 extra=d , d 就是我們定義的 字典 dict 資料型態物件.
```bash
d = {'clientip': '192.168.0.1', 'user': 'fbloggs'}
logging.warning('Protocol problem: %s', 'connection reset', extra=d)
```

Format 與輸出結果.
```bash
%(asctime)s -> 2022-05-31 16:28:51,850
```
```bash
%(clientip)-15s -> 192.168.0.1
```
```bash
%(user)-8s -> fbloggs
```
```bash
%(message)s -> Protocol problem: %s', 'connection reset' -> Protocol problem: connection reset
```