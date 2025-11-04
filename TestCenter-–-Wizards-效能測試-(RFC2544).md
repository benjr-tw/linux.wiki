TestCenter 所需的網路埠也一樣是兩個而實際的連接圖如下:

![alt](https://github.com/benjr-tw/linux/blob/main/TestCenter_AllDevices.png?raw=true)

<h3>IP Forwarding</h3>
這兩個網路埠必須同屬一台 Server 上,為了讓這兩個埠相通,在 Linux 下必須開啟 IP Forwarding 的功能.要讓 IP Forwarding 生效最快的方式就是直接更改 /proc/sys/net/ipv4/ip_forward 的值,但這方式在下次開機後會失效.

```bash
[root@benjr ~]# echo 1 > /proc/sys/net/ipv4/ip_forward
```

還是要更改設定檔,這樣下次開機一樣有效,並使用指令 sysctl -p 讓他立即生效.

```bash
[root@benjr ~]# vi /etc/sysctl.conf
net.ipv4.ip_forward = 1
[root@benjr ~]# sysctl –p
```

這一次的效能測試主要是透過 TCP/IP Layer 3 的方式去測試,所以需要將剛剛那兩個埠設定固定 IP 並將他們啟動.

```bash
[root@benjr ~]# ifconfig eth0 192.168.3.1
[root@benjr ~]# ifconfig eth1 192.168.4.1
```

<h3>Select Wizard</h3>
TestCenter 有提供 Wizards 的測試方式,我們來試試看 RFC2544 網路效能檢測的方式,在 Tool bar 左上方有一個 Wizards 的選項.

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_01.png?raw=true)

選擇這次要測試的項目 Benchmarking RFC2544 - http://tools.ietf.org/html/rfc2544
Note:
This document discusses and defines a number of tests that may be used to describe the performance characteristics of a network interconnecting device.

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_02.png?raw=true)

<h3>Select Test</h3>
RFC2544 有
<ul>
	<li>Back-to-Back Test
</li>
	<li>Frame Loss Test
</li>
	<li>Latency Test
</li>
	<li>Throughput Test</li>
</ul>
這次的目的是 Throughput Test

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_03.png?raw=true)

<h3>Select Ports</h3>
我的 TestCenter 模組也只有兩個,所以全部選擇.按下一步 Next 繼續

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_04.png?raw=true)

<h3>Configure Endpoint</h3>
按 Add 新增裝置,按 Add 新增設定大概需要以列幾步驟:
<ul>
	<li>Select Ports
我的 TestCenter 模組也只有兩個,所以全部選擇.Show Port Type 就選擇 Ethernet .除非你要測試其它模式才選擇 POS/SDH , ATM , FC按下一步 Next 繼續
</li>
	<li>Select Protocols
</li>
	<li>Select Encapsulation
</li>
	<li>Configure Devices
</li>
	<li>Preview
我都是使用預設值,也可以直接按 Finish 之後再設定即可.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_05.png?raw=true)

主要的設定也只有

IPv4 Address
IPv4 Default Gateway
IP 請參考前面的實際的連接圖

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_06.png?raw=true)

IPv4 Address

Port//1/1 – 192.168.3.2
Port//1/2 – 192.168.4.2

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_07.png?raw=true)

IPv4 Default Gateway

Port//1/1 – 192.168.3.1
Port//1/2 – 192.168.4.1

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_08.png?raw=true)

<h3>Configure Traffic</h3>
Configure Traffic 也就是決定封包流量的方向.依據之前的連接圖,我採用的是 Port //2/1, Port //2/2 互打,因為 Ethernet 是雙向的,所以建議打雙向的方式
所以在 Source and Destination ,Source 選擇 Port //2/1, Destination 選擇 Port //2/2,打雙向所以在 Orientation 選擇 Bidirectional, Endpoints Mapping 選擇 One-to-One(我只有兩個埠) ,最後按新增 Add 即可.

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_09.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_10.png?raw=true)

<h3>Configure Test Options</h3>
Configure Test Options,我沒特別改設定值.

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_11.png?raw=true)

<h3>Throughput Parameters</h3>
Trial Duration 設定為 60s(秒)

Frame Size (bytres) 設定為 Custom 多種封包 從 64,128,256,512,1024,1280,1518 等不同的封包.

![alt](https://github.com/benjr-tw/linux/blob/main/frame.png?raw=true)

frame 大小為 64bytes ~ 1518bytes(依據 data 大小來決定大小),標準訊框最大可以為 1518 bytes – 4bytes (FCS:frame check sequence).這 data 大小定義是在10幾年前了,到目前網路環境已經從 10/100M 到 1G/10 G 的環境下,這樣的資料大小實在不符合效益.因為資料最大只能裝 1500 bytes.如果一筆 9000 bytes 大小的資料需要封裝成 6 個 frame.這樣就浪費了 18(frame 大小不包括 data) * 5(需多封裝 5 個 frame) = 90 bytes 的資料.時間長久下來資料就會浪費更多.也因此 Jumbo frame 出現了!!它的資料最大可以到 9000 bytes ,還有一種 Super jumbo frames 可支援到 64000 bytes.雖然 Jumbo frame 可以讓網路效能提昇但

是問題來了,並不是每一個 switch 或是網卡都支援 Jumbo frame.所以到頭來 frame 還是會被切割成較小的 frame.至於你要看 switch 或是網卡有沒有支援 Jumbo

![alt](https://github.com/benjr-tw/linux/blob/main/RFC2544_12.png?raw=true)

按 Finish 即完成設定.或是 Run 開始執行.

<h3>測試報告</h3>
下面是 10G NIC TestCenter 的部分測試結果,你可以看到一開始 offered Load 為 10  , Min Frame Loss 的掉包率為 0 ,所以系統加重 Offered Load 至 55% 發現會掉包,所以 Offered Load 降至 32.5,發現不會掉包,所以在 55 跟 32.5 中間娶個中間值 43.75 再測試.依序最後得到的值是 40.219,這個 10G Ethernet 的能力只到如此(算是很差).
<table border="1">
<tbody>
<tr>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Frame Size (bytes)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Intended Load (%)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Offered Load (%)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Min Frame Loss (%)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Min Latency (uSec)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Avg Latency (uSec)</td>
<td rowspan="1" colspan="1" align="center" bgcolor="#eeeeee">Max Latency (uSec)</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">10</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">10</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">65.611</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">151.28</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">55</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">54.977</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">24.03</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">2314.382</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">3371.16</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">32.5</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">32.493</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">52.215</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">150.96</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">43.75</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">43.742</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">5.13</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">2311.332</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">3382.53</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">38.125</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">38.106</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">48.89</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">174.53</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">40.938</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">40.906</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0.039</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">197.629</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">3005.87</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">39.531</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">39.516</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">48.113</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#ffffff">170.82</td>
</tr>
<tr>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">1518</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">40.234</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">40.219</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">0</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">47.883</td>
<td rowspan="1" colspan="1" align="right" bgcolor="#40ff40">181.86</td>
</tr>
</tbody>
</table>