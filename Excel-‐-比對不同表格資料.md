測試環境 Windows 10 , Excel 2016

參考文章 - https://officeguide.cc/excel-compare-two-excel-sheets-tutorial-examples/

Excel 這兩張表格的差異在哪裡,用肉眼比對很累,有什麼方式可以快速比對.可以的,先把要比對的資料選取起來.
<a href="https://benjr.tw/wp-content/uploads/2022/09/excel3.png"><img src="https://benjr.tw/wp-content/uploads/2022/09/excel3.png" alt="" width="682" height="185" class="alignnone size-full wp-image-104845" /></a>

點選 常用 / 設定格式化的條件 / 新增規則

![alt](https://github.com/benjr-tw/linux/blob/main/excel4.png?raw=true)

在 選取規則類型 選擇使用公式來決定要格式化哪些儲存格

![alt](https://github.com/benjr-tw/linux/blob/main/excel5.png?raw=true)

<ol>
	<li>在 格式化在此公式為 True 的值 中 填入兩張表格的第一個儲存格(不同 worksheet 也可以)與 < > (為不等於),須注意 選取時會自動產生錢字號（$）要移除.
</li>
	<li>並選擇當資料有差異時的儲存格格式.</li>
</ol>

![alt](https://github.com/benjr-tw/linux/blob/main/excel6.png?raw=true)

就可以看到2張表格的差異點了.

![alt](https://github.com/benjr-tw/linux/blob/main/excel7.png?raw=true)
