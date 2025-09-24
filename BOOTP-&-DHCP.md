BOOTP & DHCP 的差別是??

BOOTP 是 DHCP 的前身,目前 BOOTP 多用於系統尚未進入作業系統前,需要透過網路環境來獲取資源,如無磁碟主機的開機.
<ul>
	<li>通常 BOOTP 客戶端會要求一個 boot image (file) 用來開機.
</li>
	<li>BOOTP 客戶端沒有像是 DHCP 有租約時間的限制,.
DHCP Client (Port 68 , 使用廣播封包 broadcast ) 向 DHCP Server (Port 67) 請求 IP (使用 UDP),透過四個動作 ( DHCPDISCOVER , DHCPOFFER , DHCPREQUEST , DHCPACK ) 來獲得.BOOTP 也是類似的動作,但 BOOTP 客戶端沒有像是 DHCP 有租約時間的限制,所以每一次重新開機獲取的 IP 位址可能都會不一樣.
</li>
</ul>

<h3><strong>allow bootp</strong></h3>
在 Linux 下常用的 ISC DHCP 就可以支援 Bootp 協定,下面設定使用於 PXE 環境 - <a href="http://benjr.tw/83" rel="noopener" target="_blank">http://benjr.tw/83</a> .

```bash
[root@localhost ~]# cat /etc/dhcpd.conf
# ddns-update-style interim
ddns-update-style none;
ignore client-updates;
allow booting;
allow bootp;
class "pxeclients" {
match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
next-server 192.10.0.1;
filename "linux-install/pxelinux.0";
}
subnet 192.10.0.0 netmask 255.255.255.0 {
range 192.10.0.150 192.10.0.180;
option broadcast-address 192.10.0.255;
option routers 192.10.0.1;
option subnet-mask 255.255.255.0;
option domain-name-servers 192.10.0.1;
}
```
主要的設定就是 allow bootp; , bootp 也可以依據需求設定成為 deny bootp; 或是 ignore bootp;

<h3><strong>fixed-address</strong></h3>
因為 BOOTP 每次開機都會需要一個新的 IP Address ,如果是在測試環境中需要常重新開機的話可以利用 MAC Address 對應 IP Address 的方式設定. 

```bash
host name { hardware ethernet MAC Address; fixed-address IP Address;} 
```
新增兩組 Fixed IP (Client1 與 Client2).
```bash
[root@localhost ~]# cat /etc/dhcpd.conf
# ddns-update-style interim
ddns-update-style none;
ignore client-updates;
allow booting;
allow bootp;
class "pxeclients" {
match if substring(option vendor-class-identifier, 0, 9) = "PXEClient";
next-server 192.10.0.1;
filename "linux-install/pxelinux.0";
}
subnet 192.10.0.0 netmask 255.255.255.0 {
range 192.10.0.150 192.10.0.180;
option broadcast-address 192.10.0.255;
option routers 192.10.0.1;
option subnet-mask 255.255.255.0;
option domain-name-servers 192.10.0.1;

group {
  host client1 { hardware ethernet 00:1F:6A:21:71:3F; fixed-address 192.10.0.140; }
  host client2 { hardware ethernet 00:1F:6A:21:71:3F; fixed-address 192.10.0.141; }
  }
}
```

<h3><strong>range dynamic-bootp low-address high-address</strong></h3>
The dynamic-bootp flag may be specified if addresses in the specified range may be dynamically assigned to BOOTP clients as well as DHCP clients.

<h3><strong>dynamic-bootp-lease-cutoff date</strong></h3> 
透過這個參數可以設定 BOOTP 客戶端的租約時間什麼時候到期,時間格式如下:
W YYYY/MM/DD HH:MM:SS

W 星期幾終止租約 0 (Sunday) 到 six (Saturday). 
YYYY/MM/DD 特定某年的時候終止, MM ( 1 到 12 ) , DD ( 從 1 開始). 
HH:MM:SS 從一天的哪一個時間終止,從 0 到  23. 

時間是依據 Universal Time (UTC), 而非當地時間

<h3><strong>dynamic-bootp-lease-length length</strong></h3>
透過這個參數可以設定 BOOTP 客戶端的租約時間多久到期,時間設定週期以秒為單位.如果客戶端在使用設定時間重新啟動,則租約時間將會重置,因此頻繁啟動的 BOOTP 客戶端將永遠不會丟失其租約.

關於 DHCP 參數,請參考 https://www.isc.org/wp-content/uploads/2018/02/dhcp44.html