使用 Bash shell script 有一部分是在利用 正規表示法 處理文件的格式化,下面幾個指令都與這有關.

<h3><strong>Shell 變數</strong></h3>
<ul>
	<li>變數的 刪除與取代 <a href="http://benjr.tw/96951" target="_blank" rel="noopener noreferrer">http://benjr.tw/96951</a>
</li>
	<li>變數的 測試與替換 <a href="http://benjr.tw/96998" target="_blank" rel="noopener noreferrer">http://benjr.tw/96998</a>
</li>
	<li>read 從鍵盤輸入,讀取變數 <a href="http://benjr.tw/97074" target="_blank" rel="noopener noreferrer">http://benjr.tw/97074</a>
</li>
	<li>變數的取用 echo <a href="http://benjr.tw/97071" target="_blank" rel="noopener noreferrer">http://benjr.tw/97071</a>
</li>
	<li>$() , ${} , $(()) 的用法差別 <a href="http://benjr.tw/97062" target="_blank" rel="noopener noreferrer">http://benjr.tw/97062</a>
</li>
        <li>變數 PS1,PS2,PS3,PS4 的特別定義 <a href="http://benjr.tw/96409" target="_blank" rel="noopener noreferrer">http://benjr.tw/96409</a></li>
        <li>變數 $? <a href="http://benjr.tw/97512" target="_blank" rel="noopener noreferrer">http://benjr.tw/97512</a>
</li>
        <li>eval <a href="https://benjr.tw/105797" target="_blank" rel="noopener noreferrer">https://benjr.tw/105797</a>
</li>
</ul>

<h3><strong>Bash shell script 的執行</strong></h3> 
<ul>
	<li>Bash shell script 的執行方式 source script, . script , ./script , sh script - <a href="http://benjr.tw/36365" target="_blank" rel="noopener noreferrer">http://benjr.tw/36365</a> , <a href="http://benjr.tw/97083" target="_blank" rel="noopener noreferrer">http://benjr.tw/97083</a>
</li>
	<li>xargs - <a href="http://benjr.tw/15639" target="_blank" rel="noopener noreferrer">http://benjr.tw/15639</a></li>
</ul>

<h3><strong>資料處理</strong></h3>
grep 是針對 行 裡面的字串做搜尋.sed 與 awk 都可以把文件做過濾和轉換成新的輸出內容. tr 只能做簡單的字元轉換與取代.
<ul>
	<li><strong>grep</strong> - 主要是在一群文字資料裡搜尋 Keyword 關鍵字在哪一行.
            常用參數 <a href="http://benjr.tw/93776" target="_blank" rel="noopener noreferrer">http://benjr.tw/93776</a>
            正規表示式 <a href="http://benjr.tw/97395" target="_blank" rel="noopener noreferrer">http://benjr.tw/97395</a>
</li>
        <li><strong>tr</strong> – <a href="http://benjr.tw/97553" target="_blank" rel="noopener noreferrer">http://benjr.tw/97553</a> 這個指令可以用來做字元的取代或是刪除.tr 只能針對字元來處理,如果要對字串做處理的話,必須使用 sed 來處理.
</li>
        <li><strong>cut</strong> – <a href="http://benjr.tw/101500" target="_blank" rel="noopener noreferrer">http://benjr.tw/101500</a> 如果是要簡單擷取特定字串內容可以直接透過這個指令. 
</li>
        <li><strong>sed</strong> – <a href="http://benjr.tw/97129" target="_blank" rel="noopener noreferrer">http://benjr.tw/97129</a> 適合用於一整行的資料處理
</li>
	<li><strong>awk</strong> - 則比較適合將一整行做多個 欄位 的資料處理.
            輸出語法 <a href="http://benjr.tw/97139" target="_blank" rel="noopener noreferrer">http://benjr.tw/97139</a> 
            內建變數 <a href="http://benjr.tw/95645" target="_blank" rel="noopener noreferrer">http://benjr.tw/95645</a>
            程式結構 <a href="http://benjr.tw/97423" target="_blank" rel="noopener noreferrer">http://benjr.tw/97423</a>
            參數 <a href="http://benjr.tw/96104" target="_blank" rel="noopener noreferrer">http://benjr.tw/96104</a>
            應用 (資料的列轉行) <a href="http://benjr.tw/97533" target="_blank" rel="noopener noreferrer">http://benjr.tw/97533</a>
</li>
        <li>Linux 的資料導向 <a href="http://benjr.tw/97461" target="_blank" rel="noopener noreferrer">http://benjr.tw/97461</a>
</li>
</ul>

<h3><strong>條件判斷式與迴圈</strong></h3>
<ul>
	<li>select 迴圈 - <a href="http://benjr.tw/97124" target="_blank" rel="noopener noreferrer">http://benjr.tw/97124</a></li>
        <li>for 迴圈 - <a href="http://benjr.tw/97502" target="_blank" rel="noopener noreferrer">http://benjr.tw/97502</a></li>
        <li>while 迴圈 - <a href="http://benjr.tw/97517" target="_blank" rel="noopener noreferrer">http://benjr.tw/97517</a></li>
</ul>

<h3><strong>檔案搜尋</strong></h3>
<ul>
	<li>which , find , whereis , (s)locate 尋找檔案 - <a href="http://benjr.tw/183" target="_blank" rel="noopener noreferrer">http://benjr.tw/183</a>
</li>
	<li>find 與綜合應用(重覆的檔案) - <a href="http://benjr.tw/95124" target="_blank" rel="noopener noreferrer">http://benjr.tw/95124</a></li>
</ul>
<h3><strong>綜合應用</strong></h3>
<ul>
	<li>列出目錄及檔案數量 <a href="http://benjr.tw/66816" target="_blank" rel="noopener noreferrer">http://benjr.tw/66816</a>
</li>
	<li>輸出 IP Address <a href="http://benjr.tw/97558" target="_blank" rel="noopener noreferrer">http://benjr.tw/97558</a>
</li>
	<li>利用 grep , awk, sort , uniq 統計 syslog 裡面 UFW BLOCK 的 SRC (來源端的 IP) 出現次數 <a href="http://benjr.tw/98079" target="_blank" rel="noopener noreferrer">http://benjr.tw/98079</a>
</li>
	<li>取代文字檔案內字串 <a href="http://benjr.tw/103931" target="_blank" rel="noopener noreferrer">http://benjr.tw/103931</a>
</li>
</ul>

<h3><strong>bash 常用指令</strong></h3>
<ul>
	<li>file & test - <a href="http://benjr.tw/23436" target="_blank" rel="noopener noreferrer">http://benjr.tw/23436</a> ,常用來檢查檔案的兩個工具.</li>
        <li>diff , cmp & meld - <a href="http://benjr.tw/14285" target="_blank" rel="noopener noreferrer">http://benjr.tw/14285</a> ,常用來做檔案比對的工具.</li>
        <li>wc ( Count bytes / words / lines) - <a href="http://benjr.tw/23416" target="_blank" rel="noopener noreferrer">http://benjr.tw/23416</a> ,用來算出檔案有多少個字元的工具.</li>
        <li>stat - <a href="http://benjr.tw/24116" target="_blank" rel="noopener noreferrer">http://benjr.tw/24116</a> ,Linux 會記錄檔案的三種時間 atime / mtime / ctime .</li>
        <li>cat , less , tail , head - <a href="http://benjr.tw/22800" target="_blank" rel="noopener noreferrer">http://benjr.tw/22800</a> ,檢視檔案內容的工具.</li>
</ul>

<h3><strong>Function</strong></h3>
<ul>
	<li>可以把常用的 Bash shell script 可以寫成一個函數 function 提供呼叫使用 - <a href="http://benjr.tw/101131" rel="noopener noreferrer" target="_blank">http://benjr.tw/101131</a> </li>
</ul>

<h3><strong>除錯</strong></h3>
<ul>
	<li>perf - <a href="http://benjr.tw/99567" target="_blank" rel="noopener noreferrer">http://benjr.tw/99567</a>, 程式到底在執行哪一些呼叫,在 Linux 環境下可以透過 perf - Performance analysis tools for Linux 來檢視.</li>
</ul>