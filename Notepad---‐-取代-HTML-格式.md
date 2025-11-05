測試環境 Windows 10 

如何透過 Notepad++  來取代掉文章內的 HTML 格式,範例如下.

![alt](https://github.com/benjr-tw/linux/blob/main/notepad11.png?raw=true)


可以透過 取代 Replace (Ctrl + H) 的 搜尋模式 / 規則運算式.


先把 &lt;br&gt; 換行字元換成 Windows 文字檔的 \r（carriage return）和 \n（line feed）

![alt](https://github.com/benjr-tw/linux/blob/main/notepad12.png?raw=true)


預設我們看不到這些控制字元,透過 顯示所有字元就可以看到 CR 跟 LF (就是 \r \n)

![alt](https://github.com/benjr-tw/linux/blob/main/notepad13-1.png?raw=true)


接下來就是透過 &lt;[^>]+&gt; 就可以把  &lt; * &gt; 所有資料取代掉.

![alt](https://github.com/benjr-tw/linux/blob/main/notepad14.png?raw=true)


已經完成取代.

![alt](https://github.com/benjr-tw/linux/blob/main/notepad15.png?raw=true)