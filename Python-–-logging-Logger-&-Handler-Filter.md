測試環境為 CentOS 8 x86_64 (虛擬機)

參考文章 – https://docs.python.org/3/library/logging.html#filter-objects

使用 logging 類別,有以下 6 個物件. 
```bash
Logger <- Handler <- Formatter
   |        |
   <<<<<<<<<<<<<< Filter 
```
<ol>
	<li>Logger (紀錄器) - 用來執行日誌紀錄,透過 logging.getLogger(name=None) 來生成 .
</li>
	<li>Handler (處理器) - 選擇日誌的輸出地方,常用的 Handler ,生成後透過 logger.addHandler(hdlr) 把 Handler 加到 Logger .
<ul>
	<li><strong>StreamHandler</strong> - 透過 logging.StreamHandler(stream=None) 來生成, 將資料輸出到標準輸出 sys.stdout, sys.stderr 或是 file-like object .
</li>
	<li><strong>FileHandler</strong> - 透過 logging.FileHandler(filename, mode='a', encoding=None, delay=False, errors=None) 來生成 ,將資料儲存成檔案.</li>
</ul>
</li>
	<li>Formatter (格式器) - 顯示訊息的格式, 透過 logging.Formatter(fmt=None, datefmt=None, style='%', validate=True, *, defaults=None)來生成, 生成後透過 Handler.setFormatter(fmt) 把 Formatter 加到 Handler .
</li>
	<li>Filter (過濾器) - 用來控制訊息的輸出內容,看是要加到 logger 或是 Handler ,當你要所有的 Handler 都使用相同的 Filter 時就在 logger 物件透過 logger.addFilter(filter) 來生成 ,想要在個別 Handler 使用時就在 Handler 物件透過 handler.addFilter(filter) 來生成 .
</li>
	<li>LogRecord - 產生 Logger 時自動生成.
</li>
	<li>LoggerAdapter - 沒使用過.
</li>
</ol>

在官方網站說明 Filter 可以使用在 Handler 或是 Logger ,觀念應該跟 setLevel - <a href="https://benjr.tw/104370" rel="noopener" target="_blank">https://benjr.tw/104370</a> 一樣,我們可以依據使用情況設定 Filter ,當你要所有的 Handler 都使用相同的 Filter 時就在 Logger 物件設定 ,想要在個別 Handler 使用時就在 Handler 物件使用.

<ol>
	<li>範例 : 
資料同時輸出到文字命令列與檔案,並使用相同的 Filter .

```bash
[root@localhost ~]# vi logger_filter.py 
import logging

class stringFilter(logging.Filter):
    def filter(self, record):
        if record.msg.find('abc') == -1:
            return True
        return False

dev_logger = logging.getLogger(__name__)
dev_logger.setLevel(logging.DEBUG)

handler1 = logging.FileHandler('test.log')
handler2 = logging.StreamHandler()
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')

handler1.setFormatter(formatter)
handler2.setFormatter(formatter)
dev_logger.addHandler(handler1)
dev_logger.addHandler(handler2)

dev_logger.addFilter(stringFilter())

dev_logger.debug('debug message')
dev_logger.info('info message')
dev_logger.warning('warning message')
dev_logger.error('error message')
dev_logger.critical('abc-critical message')
```
執行結果
```bash
[root@localhost ~]# python3 logger_filter.py 
2022-05-31 11:07:36,767 - __main__ - DEBUG - debug message
2022-05-31 11:07:36,767 - __main__ - INFO - info message
2022-05-31 11:07:36,767 - __main__ - WARNING - warning message
2022-05-31 11:07:36,767 - __main__ - ERROR - error message
```
```bash
[root@localhost ~]# cat test.log 
2022-05-31 11:07:36,767 - __main__ - DEBUG - debug message
2022-05-31 11:07:36,767 - __main__ - INFO - info message
2022-05-31 11:07:36,767 - __main__ - WARNING - warning message
2022-05-31 11:07:36,767 - __main__ - ERROR - error message
```

說明:
自行定義 stringFilter 類別,主要內容是會檢查訊息是否包含 abc 字串,無才會顯示.
```bash
class stringFilter(logging.Filter):
    def filter(self, record):
        if record.msg.find('abc') == -1:
            return True
        return False
```
Filter 是設在 Logger 物件上,所有的 Handler 使用相同的 Filter.
```bash
dev_logger.addFilter(stringFilter())

```
</li>
	<li>範例 : 
資料同時輸出到文字命令列與檔案,並使用不同的 Filter.

```bash
[root@localhost ~]# vi lhandler_filter.py
import logging

class stringFilter1(logging.Filter):
    def filter(self, record):
        if record.msg.find('abc') == -1:
            return True
        return False

class stringFilter2(logging.Filter):
    def filter(self, record):
        if record.msg.find('123') != -1:
            return True
        return False

dev_logger = logging.getLogger(__name__)
dev_logger.setLevel(logging.DEBUG)

handler1 = logging.FileHandler('test.log')
handler2 = logging.StreamHandler()
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')

handler1.setFormatter(formatter)
handler2.setFormatter(formatter)
dev_logger.addHandler(handler1)
dev_logger.addHandler(handler2)

handler1.addFilter(stringFilter1())
handler2.addFilter(stringFilter2())

dev_logger.debug('debug message')
dev_logger.info('info message')
dev_logger.warning('warning message')
dev_logger.error('error message-123')
dev_logger.critical('abc-critical message')
```
執行結果
```bash
[root@localhost ~]# python3 lhandler_filter.py 
2022-05-31 11:14:20,779 - __main__ - ERROR - error message-123
```
```bash
[root@localhost ~]# cat test.log
2022-05-31 11:14:20,778 - __main__ - DEBUG - debug message
2022-05-31 11:14:20,778 - __main__ - INFO - info message
2022-05-31 11:14:20,779 - __main__ - WARNING - warning message
2022-05-31 11:14:20,779 - __main__ - ERROR - error message-123
```

說明:
這一次自行定義了 2 個 Filter.

stringFilter1 類別,主要內容是會檢查訊息是否包含 abc 字串,無才會顯示.
```bash
class stringFilter1(logging.Filter):
    def filter(self, record):
        if record.msg.find('abc') == -1:
            return True
        return False
```
stringFilter2 類別,主要內容是會檢查訊息是否包含 123 字串,有才會顯示.
```bash
class stringFilter2(logging.Filter):
    def filter(self, record):
        if record.msg.find('123') != -1:
            return True
        return False
```
透過個別 Handler 來設定不同 filter.
```bash
handler1.addFilter(stringFilter1())
handler2.addFilter(stringFilter2())
```
</li>
</ol>