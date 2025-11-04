第一步就是 TestCenter Install / Connect 設定方式請參考 <a href="http://benjr.tw/626" target="_blank">http://benjr.tw/626</a>

接下來設定 All Devices (Hosts, Routers,…) ,所需要的 Server 必須要有兩個網路埠. TestCenter 所需的網路埠也一樣是兩個而實際的連接圖如下:

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices.png?raw=true)

按 Add 新增設定大概需要以列幾步驟:

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices01.png?raw=true)


<h3><strong>All Devices (Hosts, Routers,...)</strong></h3>
<ol>
	<li><strong>Select Ports</strong>
我的 TestCenter 模組也只有兩個,所以全部選擇.Show Port Type 就選擇 Ethernet .除非你要測試其它模式才選擇 POS/SDH , ATM , FC按下一步 Next 繼續

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices02.png?raw=true)

</li>
	<li><strong>Select Protocols</strong> , <strong>Select Encapsulation</strong> , <strong>Configure Devices</strong>
我都是使用預設值,也可以直接按 Finish 之後再設定即可.
</li>
	<li>Preview</li>
</ol>

<h3><strong>Emulated Device Interface</strong></h3>
接下來設定 Emulated Device Interface ,主要的設定只有.
<ul>
	<li>IPv4 Address</li>
	<li>IPv4 Default Gateway</li>
</ul>
<strong>IPv4 Address</strong> 請參考前面的實際的連接圖.
<ul>
	<li>Port//1/1 - 192.168.3.2</li>
	<li>Port//1/2 - 192.168.4.2</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices03.png?raw=true)

<strong>IPv4 Default Gateway</strong>
<ul>
	<li>Port//1/1 - 192.168.3.1</li>
	<li>Port//1/2 - 192.168.4.1</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices04.png?raw=true)

現在要確定連接沒有錯,發出個 ARP 的訊號,ARP (Address Resolution Protocol IP位址轉換成Mac位址的一種通訊協定)
按右鍵選擇 ARP/ND -&gt; Start ARP/ND On All Devices,如果連接無誤你可以看到 IPv4 Gateway Mac Resolve State 會從  Unresolved 顯示為 Resolved,IPv4 Gateway Mac 也會從原先 00:00:01:00:00:01 的變成實際 MAC 位址.

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices05.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices06.png?raw=true)

如果無法解析,會顯示為 Resolve Failed ,此時你可以先確定兩方 ping 可以通,一樣按右鍵 Ping,試著 ping 看看.

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices07.png?raw=true)

一定要確定 IPv4 Gateway Mac Resolve State 能解析才能繼續下一步的動作 All Stream Blocks 
