剛剛設定好連接到我們遠端的 Smart Windows 可以設定封包/訊框的樣式,但是要看個別的網路阜封包 packages 或是訊框 frame 或是效能時則必須透過 smart Counters 這一個視窗,要叫出&nbsp;smart Counters&nbsp;只要在&nbsp;SmartWindow &nbsp;/&nbsp;Actions 選擇 Smart Counters.或是直接按 [F9] 就可以進入到&nbsp;Smart Counters.<br />

![alt](https://github.com/benjr-tw/linux/blob/main/smart07.png?raw=true)


Smart Counters 的視窗可以區分為2主區塊.
<ul>
	<li>
		在左邊 Ports Explorer 可以看到目前剛剛預留 reserve 下來的模組 module.預設我們可以同時監看多個模組 modules 的網路阜的狀態.使用 &quot;Ctrl&quot; 或是 &quot;Shift&quot; 來同時勾選多個網路阜的狀態.</li>
	<li>
		而右邊直是顯示封包 packages 或是訊框 frame&nbsp;接受/傳送的資料狀態.顯示結果可以有兩種一為 Events 會直接顯示所有接受/傳送的資料而 Rates 會顯示目前網路的接受/傳送平均值,我們也可以選擇同時顯示這兩種狀態(在右邊的 Port Statistics 按右鍵即可做選擇).</li>
	<li>
		Tool Bar 可以做紀錄或是清除目前狀態.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/smart08.png?raw=true)

在經過幾次測試後 Smart Counters 會暫存上一次傳送接受的資料,此務必會影響下一次看結果的公正所以在 Tools bar 上面可以看到有一個像是 8 的符號可以用來清除目前 counter 的值.也可以按右鍵勾選 &quot;Clear Counters&quot; 來做清除.

![alt](https://github.com/benjr-tw/linux/blob/main/smart09.png?raw=true)

透過 SmartCounters 的 Port Statistics 可以看到我們跑出來的結果,內容如下,很多這邊暫時不先說明,有遇到最詳加說明.

&quot;Tx Frames&quot; 

&quot; Rx Frames&quot; 

&quot; Tx Bytes&quot; 

&quot; Rx Bytes&quot; 

&quot; Tx Triggers&quot; 

&quot; Rx Triggers&quot; 

&quot; CRC Errors&quot; 

&quot; OverSize&quot; 

&quot; Frag/UnderSize&quot; 

&quot; Tx From Stack&quot; 

&quot; Rx To Stack&quot; 

&quot; ARP Replies Sent&quot; 

&quot; ARP Requests Sent&quot; 

&quot; ARP Replies Received&quot; 

&quot; ARP Requests Received&quot; 

&quot; Gratuitous ARP Received&quot; 

&quot; PING Replies Sent&quot; 

&quot; PING Requests Sent&quot; 

&quot; PING Replies Received&quot; 

&quot; PING Requests Received&quot; 

&quot; Signature Frames Sent&quot; 

&quot; Signature Frames Received&quot; 

&quot; Data Integrity Errors&quot; 

&quot; VLAN Frames Received&quot; 

&quot; Jumbo Frames Received&quot; 

&quot; Pause Frames Received&quot; 

&quot; IPv4 Frames Received&quot; 

&quot; IPv4 Checksum Error&quot; 

&quot; IPv6 - Rx Frames&quot; 

&quot; IPv6 - Payload Length Error&quot; 

&quot; IPv6 - Solicitation Sent&quot; 

&quot; IPv6 - Solicitation Received&quot; 

&quot; IPv6 - Advertisement Sent&quot; 

&quot; IPv6 - Advertisement Received&quot; 

&quot; IPv6 - PING Reply Sent&quot; 

&quot; IPv6 - PING Reply Received&quot; 

&quot; IPv6 - PING Request Sent&quot; 

&quot; IPv6 - PING Request Received&quot; 

&quot; IGMP - TX Frames&quot; 

&quot; IGMP - RX Frames&quot; 

&quot; IGMP - Joined Groups&quot; 

&quot; IGMP - Leave Groups&quot; 

&quot; IGMP - Unknown Type Frames&quot; 

&quot; IGMP - RX IP Checksum Errors&quot; 

&quot; IGMP - RX Checksum Errors&quot; 

&quot; IGMP - RX Length Error Packet&quot; 

&quot; IGMP - RX Group w/Wrong Version&quot;