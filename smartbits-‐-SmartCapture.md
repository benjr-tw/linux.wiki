除了 SmartWindow 主程式和 SmartCounters(可以看出目前 封包/訊框 數目和網路的 接受/傳送 平均值)我們是無法透過這幾項視窗看到&nbsp;封包/訊框&nbsp;的內容,此時必須透過 Capture the frame 功能.他可以忠實的將傳輸和接收到的 封包/訊框&nbsp;內容一五一十的記錄下來.只要在 SmartWindows 中選擇要紀錄的網路阜並在該網路阜點選右鍵,選擇 &quot;Start Capture&quot; 即可將接下來傳輸和接收到的 封包/訊框 記錄下來 &quot;SmartCapture&quot;.<br />


![alt](https://github.com/benjr-tw/linux/blob/main/smart12.png?raw=true)

如果網路阜有接受到資料後就可以看其封包/訊框 的內容.一樣在想要的網路阜右鍵點選 &quot;Stop Capture&quot;(前提是剛剛有使用 &quot;start Capture&quot;)再選擇 &quot;Capture&quot; 即可看到看其封包/訊框內容,也可以直接點選 &quot;Display Capture Data...&quot; .直接停止捉取封包/訊框並且查看其封包/訊框內容.<br />
<br />
下面是我們會看到的封包/訊框內容.目前只有一個封包點選裡面就可以看到&nbsp;封包/訊框&nbsp;詳細的內容.

![alt](https://github.com/benjr-tw/linux/blob/main/smart35.png?raw=true)

SmartCapture 視窗只要分為 3 大部分<br />
<ul>
	<li>
		第一部份 就是我們接收到的 封包/訊框 數目
		<ul>
			<li>
				<strong>#</strong><br />
				封包/訊框 接收順序</li>
			<li>
				<strong>Status</strong><br />
				封包/訊框 狀態</li>
			<li>
				<strong>Time (Rel.)</strong><br />
				[Time since reference or first frame] 此 封包/訊框 與第 1 封包/訊框 的間隔時間</li>
			<li>
				<strong>Time (Delta)</strong><br />
				[Time delta from previous packet] 此 封包/訊框 與前一 封包/訊框 的時間間隔</li>
			<li>
				<strong>Destination MAC address</strong><br />
				封包/訊框的目的地端</li>
			<li>
				<strong>source MAC address</strong><br />
				誰傳送此封包/訊框</li>
			<li>
				<strong>LLC </strong><br />
				TCP/IP 7 layers 的種類,有興趣起自行參考 wiki 網站 <a href="http://en.wikipedia.org/wiki/Logical_Link_Control" target="_blank">http://en.wikipedia.org/wiki/Logical_Link_Control</a> 說明</li>
		</ul>
	</li>
	<li>
		第二部份 已經轉換成 TCP/IP 傳輸協定的 封包/訊框 文字資料</li>
	<li>
		第三部份 實際 封包/訊框 以 16 位元進制的資料</li>
</ul>