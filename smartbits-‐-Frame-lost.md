通常在測試 Switch / NIC 都會看它對訊框 (封包)的處理能力,當然不掉任何訊框(封包)是最好的,這次使用了 "<a href="http://benjr.tw/4384" target="_blank">smartbits - Performance 網卡效能測試</a>" 這個案例來試試看1G NIC 對於訊框(封包)的處理能力,也就是看會不會掉訊框 (封包).

![alt](https://github.com/benjr-tw/linux/blob/main/performance11.png?raw=true)

通常 NIC 需要處理不同大小的訊框,所以這邊我使用了  multi Burst  的方式,並採用了 64k, 128k,256k,512k,1024k,1518k 等不同大小的訓框,設定方式請參考 <a href="http://benjr.tw/4336" target="_blank">smartbits - transmit mode</a> 執行結果如下:

<table width="676" border="2" cellspacing="0" cellpadding="0">
<tbody>
<tr>
<td width="1"></td>
<td colspan="2" bgcolor="#999988" width="250"><strong>Events Port 1A-01/02 LAN-3300A</strong></td>

<td colspan="2" bgcolor="#999955" width="250"><strong>Events Port 1B-01/02 LAN-3300A</strong></td>
</tr>
<tr>
<td height="22"><strong>Tx Frames</strong></td>
<td bgcolor="#DDDDDD">640,000,103</td>
<td bgcolor="#DDDDDD">640,000,113</td>

<td bgcolor="#999933">640,000,103</td>
<td bgcolor="#999933">640,000,119</td>
</tr>
<tr>
<td height="22"><strong>Rx Frames</strong></td>
<td bgcolor="#DDDDDD">639,999,942</td>
<td bgcolor="#DDDDDD">639,999,944</td>

<td bgcolor="#999933">640,000,104</td>
<td bgcolor="#999933">640,000,120</td>
</tr>
<tr>
<td height="22"><strong>Tx Bytes</strong></td>
<td bgcolor="#DDDDDD">437,211,433,562</td>
<td bgcolor="#DDDDDD">437,211,434,202</td>

<td bgcolor="#999933">437,211,433,562</td>
<td bgcolor="#999933">437,211,434,586</td>
</tr>
<tr>
<td height="22"><strong>Rx Bytes</strong></td>
<td bgcolor="#DDDDDD">437,211,320,828</td>
<td bgcolor="#DDDDDD">437,211,315,168</td>

<td bgcolor="#999933">437,211,433,648</td>
<td bgcolor="#999933">437,211,434,672</td>
</tr>
<tr>
<td height="22"><strong>Tx From Stack</strong></td>
<td bgcolor="#DDDDDD">103</td>
<td bgcolor="#DDDDDD">113</td>

<td bgcolor="#999933">103</td>
<td bgcolor="#999933">119</td>
</tr>
<tr>
<td height="22"><strong>Rx To Stack</strong></td>
<td bgcolor="#DDDDDD">109</td>
<td bgcolor="#DDDDDD">119</td>

<td bgcolor="#999933">104</td>
<td bgcolor="#999933">120</td>
</tr>
<tr>
<td height="22"><strong>ARP Replies Sent</strong></td>
<td bgcolor="#DDDDDD">103</td>
<td bgcolor="#DDDDDD">113</td>

<td bgcolor="#999933">103</td>
<td bgcolor="#999933">119</td>
</tr>
<tr>
<td height="22"><strong>ARP Requests Received</strong></td>
<td bgcolor="#DDDDDD">103</td>
<td bgcolor="#DDDDDD">113</td>

<td bgcolor="#999933">103</td>
<td bgcolor="#999933">119</td>
</tr>
<tr>
<td height="22"><strong>Signature Frames Sent</strong></td>
<td bgcolor="#DDDDDD">640,000,000</td>
<td bgcolor="#DDDDDD">640,000,000</td>

<td bgcolor="#999933">640,000,000</td>
<td bgcolor="#999933">640,000,000</td>
</tr>
<tr>
<td height="22"><strong>Signature Frames Received</strong></td>
<td bgcolor="#DDDDDD">639,999,833</td>
<td bgcolor="#DDDDDD">639,999,825</td>

<td bgcolor="#999933">640,000,000</td>
<td bgcolor="#999933">640,000,000</td>
</tr>
<tr>
<td height="22"><strong>IPv4 Frames Received</strong></td>
<td bgcolor="#DDDDDD">639,999,839</td>
<td bgcolor="#DDDDDD">639,999,831</td>

<td bgcolor="#999933">640,000,001</td>
<td bgcolor="#999933">640,000,001</td>
</tr>
<tr>
<td height="22"><strong>IGMP - RX Frames</strong></td>
<td bgcolor="#DDDDDD">4</td>
<td bgcolor="#DDDDDD">4</td>

<td bgcolor="#999933">4</td>
<td bgcolor="#999933">4</td>
</tr>
</tbody>
</table>
這是兩次的執行結果,左邊的 Events Port 1A-01/02 LAN-3300A 是有 Frame lost 的現象發生,右邊的則無,怎麼看.我們用的是 routing mode 所以 1A-01 的 Tx Frames 會對應到 1A-02 的 Rx Frames.

首先 Tx Frames 傳送了 640,000,103 frame 但這裡面包含了 Tx From Stack (Tx From Stack 是當傳送了 ARP, Ping, 或是其他管理封包) 所以真正的有效資料量是:
<h3><strong>640,000,103(Tx Frames)-103(Tx From Stack) = 640,000,000(Signature Frames Sent)</strong></h3>
也就是 Signature Frames Sent 的數量,所以我們要看 frame 傳送與接收的數量對不對可以直接看, 1A-01 的 Signature Frames Sent 以及 1A-02 的 Signature Frames Received.
<h3><strong>640,000,000(Send)-639,999,825(Received)=175</strong></h3>
也就是當我打了 640,000,000 在傳送過程中,因為不明原因少了 175 個 Frame
<h3><strong>Lost Rate = (640,000,000-639,999,825)/640,000,000</strong></h3>
我把有數字的提出來說明一下:
<ul>
	<li><strong>Tx / Rx Frames</strong>
傳送與接收的 Frame 個數</li>
	<li><strong>Tx / Rx Bytes</strong>
傳送與接收的 Frame bytes</li>
	<li><strong>Tx / RxFrom Stack</strong>
Tx 與 Rx From Stack 主要來至於ARP, Ping, 或是其他管理封包(management frame) 非資料的訊框.</li>
	<li><strong>ARP Replies Sent / Received</strong>
Address Resolution Protocol (IP位址轉換成Mac位址的一種通訊協定) 傳送與接收的數量</li>
	<li><strong>Signature Frames Sent / Received</strong>
真正有效的 frame 的傳送與接受</li>
	<li><strong>IPv4 Frames Received</strong>
跟 IPV4 相關的 Frame</li>
	<li><strong>IGMP - RX Frames</strong>
Internet Group Management Protocol 多點傳送 multicast 的 frame</li>
</ul>