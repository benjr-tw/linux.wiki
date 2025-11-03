剛剛試過傳送一個最簡單的封包,現在我們來試看看傳送包含 VLAN ID 的封包.開啟我們的 smartbits 連接上 smartWindow 後再要傳送的埠上按右鍵選擇將 Transmit Setup 選為 Traditional Mode. 這邊我們會傳送包含不同 VLAN ID (1 ~ 512) 的封包.這裡適用於測試 switch 對於 VLAN 設定是否有效.裡面要修改的有:
<ul>
	<li>
		<strong>Transmit Mode</strong> ,預設為 Continuous 改為 <strong>Single Burst </strong>,<strong>Count</strong> 也給成為<strong> 512</strong></li>
	<li>
		<strong>VFD1 Setup (MAC Destination)</strong> 的 State 改為 <strong>Static</strong> (當設定成 off 時預設值其實也是 ff ff ff ff ff ff),Start Value: <strong>ff ff ff ff ff ff </strong>也就是廣播封包.</li>
	<li>
		<strong>VFD3 Setup (Protocol)</strong> 的 <strong>State</strong> 改為<strong> Custom VLAN,# of Packets</strong> 為<strong> 512</strong> (這是 VLAN 可以傳送的最大封包量,依據不同的 smartbits module 限制會有所不同) Value: 按 Edit 來為接下來 512 個封包設定 VLAN ID .</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/smart18.png?raw=true)

預設 VLAN ID 都是 1 ,如果要手動設定所有的方式實在不是個很明智的作法在 Edit / Fill Increment 透過這功能系統會幫我們的 VLAN ID 自動加 +1 (1 ~ 512),

![alt](https://github.com/benjr-tw/linux/blob/main/smart23.png?raw=true)

設定完成就可以透過 Burst 將這封包傳送出去來進行驗證.再透過 SmartCounters / SmartCapture 看結果是否符合預期.
