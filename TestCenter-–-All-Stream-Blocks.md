前面設定好了
<ul>
	<li><strong>Install / Connect</strong> - <a href="http://benjr.tw/626" target="_blank">http://benjr.tw/626</a>
</li>
	<li><strong>All Devices (Hosts, Routers,...)</strong> - <a href="http://benjr.tw/4733" target="_blank">http://benjr.tw/4733</a></li>
</ul>

我們來設定 All Stream Blocks,在 All Stream Blocks 新增 Add... 設定,主要設定如下:

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks01.png?raw=true)

<ul>
	<li><strong>Ports</strong>
選擇我們要測試的埠,也就是 Project (Port //2/1, Port //2/2).

![al
</li>
	<li><strong>Endpoints</strong>
也就是決定封包流量的方向.

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks03.png?raw=true)

在 All Devices (Hosts, Routers,...) 的連接圖,我採用的是 Port //2/1, Port //2/2 互打,因為 Ethernet 是雙向的,所以建議打雙向的方式

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices.png?raw=true)

所以在 Source and Destination ,Source 選擇 Port //2/1, Destination 選擇 Port //2/2,打雙向所以在 Orientation 選擇 Bidirectional, Endpoints Mapping 選擇 One-to-One(我只有兩個埠) ,最後按新增 Add 即可.
</li>
	<li><strong>Frame Size</strong>
Frame Size(Bytes) (With CRC and signature Field)

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks04.png?raw=true)

可以選擇 Fixed Size 或是 iMIX 同時打不同封包大小.

![alt](https://github.com/benjr-tw/linux/blob/main/frame.png?raw=true)

frame 大小為 64bytes ~ 1518bytes(依據 data 大小來決定大小),標準訊框最大可以為 1518 bytes – 4bytes (FCS:frame check sequence).這 data 大小定義是在10幾年前了,到目前網路環境已經從 10/100M 到 1G/10 G 的環境下,這樣的資料大小實在不符合效益.因為資料最大只能裝 1500 bytes.如果一筆 9000 bytes 大小的資料需要封裝成 6 個 frame.這樣就浪費了 18(frame 大小不包括 data) * 5(需多封裝 5 個 frame) = 90 bytes 的資料.時間長久下來資料就會浪費更多.也因此 Jumbo frame 出現了!!它的資料最大可以到 9000 bytes ,還有一種 Super jumbo frames 可支援到 64000 bytes.雖然 Jumbo frame 可以讓網路效能提昇但

是問題來了,並不是每一個 switch 或是網卡都支援 Jumbo frame.所以到頭來 frame 還是會被切割成較小的 frame.至於你要看 switch 或是網卡有沒有支援 Jumbo
</li>
        <li><strong>Frame</strong>
我都是使用預設值,下次有特別設定再做說明.

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks05.png?raw=true)

</li>
	<li><strong>Traffic Load</strong>
我都是使用預設值,下次有特別設定再做說明.

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks06.png?raw=true)

</li>
	<li><strong>Rx Port</strong>
最後這些測試是哪些埠會接受到,我們要測試的就是 Port //2/1, Port //2/2 .

![alt](https://github.com/benjr-tw/linux/blob/main/All_Stream_blocks07.png?raw=true)

</li>
</ul>

接下來設定 All Traffic Generators

<strong>後續的設定方式</strong>
<ul>
        <li><strong>All Traffic Generators</strong> - <a href="http://benjr.tw/5408" target="_blank">http://benjr.tw/5408</a></li>
	<li><strong>All Traffic Analyzers</strong></li>
        <li><strong>All Ports</strong></li>
	<li><strong>Ports</strong></li>
	<li><strong>Settings</strong></li>
        <li><strong>Performance 網卡效能測試 (Wizards RFC2544)</strong> - <a href="http://benjr.tw/8385" target="_blank">http://benjr.tw/8385</a></li>
</ul>