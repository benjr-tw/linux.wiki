公司測試環境常常有人不小心把 DHCP Server 連接到主要的 Switch 上,造成其他同事測試上的問題.

可以把非 DHCP Server 的埠,可以透過 Switch ACL (Access Control List) 功能來把 DHCP Server 使用的協定阻擋 ( Deny , Block) 起來即可.

![alt](https://github.com/benjr-tw/linux/blob/main/Blcok_DHCP_67.png?raw=true)


測試環境為 Edge-Core ES4650 (Power by Accton) Layer 3 Switch.

<h3><strong>Firewall configuration</strong></h3>
需先把 Filter 功能打開,透過 Web 在 ES4650 / ACL configuration / Filter configuration / Firewall configuration / Switch firewall configuration / Packet filtering 設定為 Open (Firewall default action 預設為 accept),不然在 Attach ACL to port 會顯示以下的錯誤訊息.

```bash
Warning: firewall is disable, we can't attach ACL for Port
```

<h3><strong>DHCP Server IPv4 UDP package</strong></h3>
設定前先來了解一下 DHCP 與 BOOTP (Bootstrap Protocol) 使用哪一種協定.
DHCP Client 向 DHCP Server 要求 IP 時主要的四個動作 ( DHCPDISCOVER , DHCPOFFER , DHCPREQUEST , DHCPACK ),如果能看到這四個動作,這就代表 Client 已經成功獲得 IP ,下面 Client 是正確透過 DHCP 獲取 IP 的過程.

```bash
15:42:31.013004 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from 00:02:b3:af:b2:82, length 314
15:42:32.013978 IP 192.10.0.2.67 > 192.10.0.20.68: BOOTP/DHCP, Reply, length 300
15:42:32.014176 IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from 00:02:b3:af:b2:82, length 320
15:42:32.039599 IP 192.10.0.2.67 > 192.10.0.20.68: BOOTP/DHCP, Reply, length 300
```

主要 DHCP Client (Port 68 , 使用廣播封包 broadcast ) 與 DHCP Server (Port 67) 透過四個動作 ( DHCPDISCOVER , DHCPOFFER , DHCPREQUEST , DHCPACK ) 來獲得 IP (使用 UDP).

我們只需要把以下的 UDP 阻擋起來即可.
<ol>
	<li>DHCP Server (Source Port 67) 到 DHCP Client (Destination Port 68)</li>
</ol>

<strong>IP extended ACL</strong>
回到 Switch Web 設定 ES4650 / ACL configuration / Name ACL (numeric ACL 一樣可以設定,但名稱須為數字) / Extended name ACL / IP extended ACL.
同一 ALC (name 名稱或是 numeric 數字),可以同時設定多個規則.

DHCP Server (Source Port 67) 到 DHCP Client (Destination Port 68)
<ul>
	<li>Operation type : <strong>UDP</strong>
</li>
	<li>List name : <strong>DHCP</strong>
</li>
	<li>Rule : <strong>Deny</strong> 
</li>
	<li>Source address type : <strong>Any IP</strong>
</li>
	<li>Destination address type : <strong>Any IP</strong>
</li>
	<li>Source port : <strong>67</strong>
</li>
	<li>Source port : 
</li>
	<li>Destination port : 
</li>
	<li>Destination port : </li>
</ul>
```bash
ip access-list extended DHCP (used 1 time(s))
deny udp any-source s-port 67 any-destination 
```

<strong>Attach ACL to port</strong>
回到 Switch Web 設定 ES4650 / ACL configuration / Filter configuration / Attach ACL to port (IP ACL , MAC ACL , MAC-IP ACL 至多只能有一條 ACL ,但一條 ACL 裡面可以有多條規則),依據自行需求的埠來設定.
<ul>
	<li>Port Ethernet : <strong>1/1</strong>
</li>
	<li>ACL type : <strong>IP</strong>
</li>
	<li>List name : <strong>DHCP</strong>
</li>
	<li>ACL attached direction : <strong>in</strong>
</li>
	<li>Operation type : <strong>Add</strong></li>
</ul>

設定完成, Port ethernet 1/1 的 DHCP Server 封包將不會送出去.可以透過 tcpdump - <a href="http://benjr.tw/96904" rel="noopener noreferrer" target="_blank">http://benjr.tw/96904</a> 觀察一下封包,在試過都沒問題之後要記得到 Switch basic Configuration / Switch basic configuration / Save current running-configuration  Apply Save current running-configuration

<h3><strong>DHCP Server IPv6 UDP package</strong></h3>
作法一樣,只是需要阻擋的 UDP Port (埠) 不一樣.來看一下 Client 端是如何透過 DHCPv6 來獲得 IPv6 的.

類似於 IPv4 的 DHCP ,客戶端主要使用 UDP port 546 而服務器端使用 UDP port 547 .雖類似於 DHCPv4 但不同的是 IPv6 已經不使用 Broadcast 的方式.

假如 Server 的 link-local address 是 fe80::0011:22ff:fe33:5566/64
以及 client 的 link-local address 是 fe80::aabb:ccff:fedd:eeff/64

主要會透過下面的步驟讓 Client 得到 IP (v6).
過程中會使用 IPv6 multicast addresses
ff02::1:2 - All DHCP servers and relay agents on the local network segment (defined in RFC 3315)
<table style="border: 2px dotted;" cellpadding="10">
<tbody>
<tr>
<td>
<ol>
 	<li>DHCPv6 client sends a Solicit from [fe80::aabb:ccff:fedd:eeff]:546 for [ff02::1:2]:547.</li>
 	<li>DHCPv6 server replies with an Advertise from [fe80::0011:22ff:fe33:5566]:547 for [fe80::aabb:ccff:fedd:eeff]:546.</li>
 	<li>DHCPv6 client replies with a Request from [fe80::aabb:ccff:fedd:eeff]:546 for [ff02::1:2]:547.</li>
 	<li>DHCPv6 server finishes with an Reply from [fe80::0011:22ff:fe33:5566]:547 for [fe80::aabb:ccff:fedd:eeff]:546.</li>
</ol>
</td>
</tr>
</tbody>
</table>

照上面的設定方式將以下的 UDP 阻擋起來即可.
<ol>
	<li>DHCP Server (Source Port 547) 到 DHCP Client (Destination Port 546)</li>
</ol>

另外一個與 IPv6 位址分配相關的服務是 RADVD (Router Advertisement Daemon) ,詳情請參考 <a href="http://benjr.tw/94906" rel="noopener noreferrer" target="_blank">http://benjr.tw/94906</a> ,該服務使用 ICMPv6 協定,需一併阻擋起來 (但可能會有其他副作用).

<h3><strong>DHCP snooping</strong></h3>
Switch 有一個功能是 DHCP snooping 的功能,還沒試過.