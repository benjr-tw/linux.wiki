前面已經針對 smartbits 做過簡短的介紹如 <strong><a href="http://benjr.tw/4329" target="_blank">transmit Setup</a></strong> / &nbsp;<strong><a href="http://benjr.tw/4208" target="_blank">SmartWindow</a></strong> / <strong><a href="http://benjr.tw/4313" target="_blank">SmartCounters</a></strong> / <strong><a href="http://benjr.tw/4321" target="_blank">SmartCapture</a></strong>&nbsp;這邊全部會再使用到.這一次我們先來傳送一個簡單的封包試試看,開啟我們的 smartbits 連接上 smartWindow 後再要傳送的埠上按右鍵選擇將 Transmit Setup 選為 Traditional Mode. 裡面要修改的只有<br />
<ul>
	<li>
		<strong>Transmit Mode</strong> ,預設為 Continuous 改為<strong> Single Burst</strong> ,Count 也給成為<strong> 1</strong>.</li>
	<li>
		VFD1 Setup (MAC Destination) 的 <strong>State </strong>改為 <strong>Static </strong>(當設定成 off 時預設值其實也是 ff ff ff ff ff ff),<strong>Start Value: ff ff ff ff ff ff </strong>也就是廣播封包.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/smart33.png?raw=true)

這只傳送出一個最簡單的廣播封包出去而已.設定好 Transmit Mode 第一步就是要將模組資料做更新的動作並把這一些資訊傳送到 smartbits,所以會出現下面的初始化選項,選擇 &quot;是(Y)&quot; 即可開始我們的第一項試驗.

![alt](https://github.com/benjr-tw/linux/blob/main/smart38.png?raw=true)


在每一個埠下面都會有一個 Burst 也就是將我們剛剛設定好的封包傳送出去.封包傳送完畢就會再回到 Burst 的狀態.

![alt](https://github.com/benjr-tw/linux/blob/main/smart17.png?raw=true)


如果剛剛的 Transmit Setup / Transmit Mode 為 Continuous,smartbits 會一直傳送相同的封包出去直到我們按下 &quot;stop&quot; 才會停止.

![alt](https://github.com/benjr-tw/linux/blob/main/smart13.png?raw=true)


傳送完畢要看資料結果有 2 種, SmartCounters 和 SmartCapture 兩種使用時機皆不同.
<ul>
	<li>
		<a href="http://benjr.tw/4313" target="_blank">SmartCounters</a> - 適合看個別的網路阜封包 packages 個數或是訊框 frame 以及整體效能時.
		這裡可以很清楚看到封包的傳送狀況,哪一些網路埠有收到這封包都可以一目了然,其中的 Tx 是傳送的封包,Rx 就是收到的封包, 不過封包的詳細內容就必須透過下面的 smartCapture 來觀看了.
		
		![alt](https://github.com/benjr-tw/linux/blob/main/smart14.png?raw=true)
		</li>
	<li>
		<a href="http://benjr.tw/4321" target="_blank">SmartCapture</a> - 適合看 封包(packages)/訊框(frame) 的詳細內容<br />
		要使用 SmartCapture 必須在按下 Burst 前選擇要紀錄的網路阜並在該網路阜點選右鍵,選擇 &quot;Start Capture&quot; 即可將接下來傳輸和接收到的 封包/訊框 記錄下來.
		
		![alt](https://github.com/benjr-tw/linux/blob/main/smart15_0.png?raw=true)
	</li>
</ul>