WinPE 或是 Windows PE 都是指 Windows Preinstallation Environment , 它就像是 Windows 版本的 LiveCD (可以透過 USB / CD / DVD 或是 PXE 等) 來啟動一個精簡的 Windows 系統.

通常利用 RIS / WDS - <a href="http://benjr.tw/279" rel="noopener noreferrer" target="_blank">http://benjr.tw/279</a> , WDS - <a href="http://benjr.tw/100848" rel="noopener noreferrer" target="_blank">http://benjr.tw/100848</a> 就可以讓 WinPE 透過網路開機,但試過 ARM WinPE 版本卻顯示不支援,這時候可以利用 Linux PXEBoot,以前在 Windows XP 時代做過一次,透過 Linux 環境架設 PXEBoot 讓 Windows PE 來開機,請參考 <a href="http://benjr.tw/275" rel="noopener noreferrer" target="_blank">http://benjr.tw/275</a> .

<h3><strong>WinPE 映像檔</strong></h3>
測試環境為 Windows 10 x86_64 (虛擬機)
<strong>建立 WinPE 映像檔</strong>
這次使用的 WinPE 版本為 10.0.17134.1 ( April 2018 update version) Built from Windows 10 (1803) code base ,可以在 https://docs.microsoft.com/zh-tw/windows-hardware/get-started/adk-install#winADK 下載,參考 https://docs.microsoft.com/zh-tw/windows/deployment/configure-a-pxe-server-to-load-windows-pe 說明步驟來架設.

第一步需要先透過指令 copype 建立一個 WinPE 工作環境 (平台可以選擇 x86 , amd64 , arm , arm64, 路徑 c:\WinPE 自訂),在程式集 Windows kits 點選 Deployment and Imaging Tools Environment .

```bash
C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools>copype amd64 c:\WinPE
...
C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Windows Preinstallation Environment\amd64\Media\zh-tw\bootmgr.efi.mui
155 File(s) copied
        1 file(s) copied.
        1 file(s) copied.
        1 file(s) copied.
Success
```

關於更多客製化 WinPE 的方式,請參考 <a href="http://benjr.tw/170" rel="noopener noreferrer" target="_blank">http://benjr.tw/170</a>

<strong>WinPE 開機映像檔 boot.wim</strong>
DHCP Client 會下載 PXEboot.n12 開始網路開機,並從 TFTP 下載 bootmgr.exe (UEFI 的檔案名稱則是 Bootmgfw.efi) 與 Boot\BCD 檔案,Bootmgr.exe 會依據 BCD 設定位置來下載 Windows PE 映像檔 Boot\boot.wim.也會依據 BCD 設定位置執行 \windows\system32\winload.exe 來啟動 Windows PE.載入 Windows PE 後會執行 wpeinit.exe 來進行初始化.

所需檔案都可以在 boot.wim 找到.
掛載 boot.wim

```bash
C:\Windows\system32>Dism /Mount-Image /ImageFile:"C:\WinPE\media\sources\boot.wim" /index:1 /MountDir:"C:\WinPE\mount"
```

主要檔案位置如下:
<ul>
	<li><strong>PXEboot.n12</strong> - c:\WinPE\mount\Windows\Boot\PXE\
</li>
	<li><strong>bootmgr.exe</strong> - c:\WinPE\mount\Windows\Boot\PXE\
</li>
	<li><strong>BCD</strong> - 需要自行建立(後面介紹).
</li>
	<li><strong>boot.wim</strong> - C:\winpe\media\sources\</li>
</ul>

```bash
C:\Windows\system32>md c:\boot
C:\Windows\system32>copy c:\winpe\mount\windows\boot\pxe\*.* c:\boot
C:\Windows\system32>copy C:\winpe\media\boot\boot.sdi c:\boot
C:\Windows\system32>copy C:\winpe\media\sources\boot.wim c:\boot
C:\Windows\system32>mkdir c:\boot\Fonts
C:\Windows\system32>copy C:\winpe\media\Boot\Fonts\* c:\boot\Fonts\
```

卸載 boot.wim
```bash
C:\Windows\system32>Dism /Unmount-Image /MountDir:"C:\WinPE\mount" /commit
```

<strong>BCD</strong>
boot.wim , winload.exe 檔案相對應位置須參考 BCD 的設定,透過 BCDEdit (Boot Configuration Data Store Editor) 來編輯,關於 BCD 請慘考 - <a href="http://benjr.tw/3599" rel="noopener noreferrer" target="_blank">http://benjr.tw/3599</a> .

```bash
C:\Windows\system32>bcdedit /createstore c:\BCD
The operation completed successfully.
```

新增關於 Setup Ramdisk Options 資料.

```bash
C:\Windows\system32>bcdedit /store c:\BCD /create {ramdiskoptions} /d "Ramdisk options"
The entry {ramdiskoptions} was successfully created.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {ramdiskoptions} ramdisksdidevice boot
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {ramdiskoptions} ramdisksdipath \boot\boot.sdi
The operation completed successfully.
```

新增關於 Windows Boot Loader – winpe boot image 資料,會產生新 Entry 的 GUID ,同一個 Entry 都需要填寫該 GUID.

```bash
C:\Windows\system32>bcdedit /store c:\BCD /create /d "winpe boot image" /application osloader
The entry {5be46902-c1f4-11e8-8b98-005056fc91fb} was successfully created.

C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} device ramdisk=[boot]\boot\boot.wim,{ramdiskoptions}
The operation completed successfully.

C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} path \windows\system32\winload.exe 
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} osdevice ramdisk=[boot]\boot\boot.wim,{ramdiskoptions}
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} systemroot \windows
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} detecthal Yes
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {5be46902-c1f4-11e8-8b98-005056fc91fb} winpe Yes
The operation completed successfully.
```

新增關於 Windows Boot Manager 資料.

```bash
C:\Windows\system32>bcdedit /store c:\BCD /create {bootmgr} /d "boot manager"
The entry {bootmgr} was successfully created.
 
C:\Windows\system32>bcdedit /store c:\BCD /set {bootmgr} timeout 30
The operation completed successfully.
 
C:\Windows\system32>bcdedit /store c:\BCD -displayorder {5be46902-c1f4-11e8-8b98-005056fc91fb} -addlast
The operation completed successfully.
```

```bash
C:\Windows\system32>bcdedit /store C:\BCD /enum all
Windows Boot Manager
--------------------
identifier              {bootmgr}
description             boot manager
displayorder            {5be46902-c1f4-11e8-8b98-005056fc91fb}
timeout                 30

Windows Boot Loader
-------------------
identifier              {5be46902-c1f4-11e8-8b98-005056fc91fb}
device                  ramdisk=[boot]\boot\boot.wim,{ramdiskoptions}
path                    \windows\system32\winload.exe
description             winpe boot image
osdevice                ramdisk=[boot]\boot\boot.wim,{ramdiskoptions}
systemroot              \windows
detecthal               Yes
winpe                   Yes

Setup Ramdisk Options
---------------------
identifier              {ramdiskoptions}
description             Ramdisk options
ramdisksdidevice        boot
ramdisksdipath          \boot\boot.sdi

```

```bash
C:\Windows\system32>copy C:\BCD c:\boot
```

<h3><strong>Linux PXEBoot</strong></h3>
測試環境為 CentOS6.8 x86_64 (虛擬機)
<strong>DHCP</strong>
DHCP Client (Port 68 , 使用廣播封包 broadcast ) 與 DHCP Server (Port 67) 透過四個動作 ( DHCPDISCOVER , DHCPOFFER , DHCPREQUEST , DHCPACK ) 來獲得 IP (使用 UDP),並從 TFTP 下載 PXEboot.n12 來進行網路開機.
```bash
[root@localhost ~]# cat /etc/dhcp/dhcpd.conf
#ddns-update-style interim;
ddns-update-style none;
ignore client-updates;
 
allow booting;
allow bootp;
 
subnet 192.8.1.0 netmask 255.255.255.0 {
        range 192.8.1.50 192.8.1.250;
        option broadcast-address 192.8.1.255;
        option subnet-mask 255.255.255.0;
        option domain-name-servers 192.8.1.1;
 
          class "pxeclients" {
                  match if substring (option vendor-class-identifier, 0, 9) = "PXEClient";
                  next-server 192.8.1.1;
                  filename "linux-install/PXEboot.n12";
          }
}
```

如果要支援 EFI + Legacy 多種環境的 DHCP PXE Boot 請參考 <a href="http://benjr.tw/16194" rel="noopener noreferrer" target="_blank">http://benjr.tw/16194</a>

<strong>TFTP</strong>
Windows 路徑表示方式 (\) 與 Linux (/) 不同,需要設定 tftp remap ,如果採用 SystemD (Ubuntu16.04) 設定請參考 - <a href="http://benjr.tw/98738" rel="noopener noreferrer" target="_blank">http://benjr.tw/98738</a> .

確認一下這個本版的 tftp 有支援 remap.

```bash
[root@localhost ~]# /usr/sbin/in.tftpd -V
tftp-hpa 0.49, with remap, with tcpwrappers
```

預設是沒有啟動 remap 功能,需要自行新增 -m /var/lib/tftpboot/tftpd.remap .並啟動 tftp 服務 disable = no .

```bash
[root@localhost ~]# vi /etc/xinetd.d/tftp 
# default: off
# description: The tftp server serves files using the trivial file transfer \
#       protocol.  The tftp protocol is often used to boot diskless \
#       workstations, download configuration files to network-aware printers, \
#       and to start the installation process for some operating systems.
service tftp
{
        disable = no
        socket_type             = dgram
        protocol                = udp
        wait                    = yes
        user                    = root
        server                  = /usr/sbin/in.tftpd
        server_args             = -s /var/lib/tftpboot -m /var/lib/tftpboot/tftpd.remap -v 
        per_source              = 11
        cps                     = 100 2
        flags                   = IPv4
}
```

參數說明:
<strong>--secure, -s</strong> : Change root directory on startup.
<strong>--verbose, -v</strong> : Increase the logging verbosity of tftpd,最多可以設定到 -vvv .
<strong>--mapfile , -m remap-file</strong> : Specify the use of filename remapping. 

tftp 預設目錄為 /var/lib/tftpboot ,所以 remap 檔案放在 /var/lib/tftpboot/tftpd.remap

```bash
[root@localhost ~]# vi /var/lib/tftpboot/tftpd.remap
rg \\ /
```

參數說明:
<ul>
	<li><strong>r</strong> - Replace the substring matched by regex by the replacement pattern.
</li>
	<li><strong>g</strong> - Repeat this rule until it no longer matches. This is always used with r. 
用 rg 來表示所有的資料都需要修改.</li>
</ul>
<ul>
	<li><strong>\\</strong> - Literal backslash. 
</li>
</ul>
```bash
rg \\ /
```

在 Linux 下路徑的表示方式為 /boot 但是 windows 的路徑表示為 \boot ,\\ / 就是要把 \ 換成 /.

```bash
[root@localhost ~]# service xinetd restart
Stopping xinetd:                                           [  OK  ]
Starting xinetd:                                           [  OK  ]
```

<strong>WinPE 開機所需檔案</strong>
檔案需要複製到 tftp 的根目錄 (/var/lib/tftpboot)

```bash
[root@localhost ~]# mkdir /var/lib/tftpboot/Boot/
[root@localhost ~]# cp /media/usb/boot/* /var/lib/tftpboot/Boot
```

PXEboot.n12 與 bootmgr.exe 需要在 tftpboot 根目錄.

```bash
[root@localhost ~]# mv /var/lib/tftpboot/Boot/PXEboot.n12 /var/lib/tftpboot/
[root@localhost ~]# mv /var/lib/tftpboot/Boot/bootmgr.exe /var/lib/tftpboot/
```

boot.sdi , boot.wim 需要在 boot 目錄有分身.

```bash
[root@localhost ~]# mkdir /var/lib/tftpboot/boot/
[root@localhost ~]# cp /var/lib/tftpboot/Boot/boot.sdi /var/lib/tftpboot/boot/
[root@localhost ~]# cp /var/lib/tftpboot/Boot/boot.wim /var/lib/tftpboot/boot/
```

<h3><strong>支援 UEFI PXE Boot</strong></h3>
<strong>bootx64.efi</strong> - 檔案位於 C:\WinPE\media\EFI\Boot , 用以取代 PXEboot.n12
<strong>bootmgfw.efi</strong> - 檔案位於 C:\WinPE\mount\Windows\Boot\EFI , 用以取代 bootmgr.exe
只需要取代這兩個檔案,其餘不變,但我失敗了,目前還找不出原因.

<h3><strong>PXE Boot from WinPE</strong></h3>
正確就會看到如下的開機畫面.

![alt](https://github.com/benjr-tw/linux/blob/main/winPE001.png?raw=true)

<h3><strong>常見的錯誤:</strong></h3>
PXE 通常會利用 tcpdump - <a href="http://benjr.tw/96904" rel="noopener noreferrer" target="_blank">http://benjr.tw/96904</a> 來檢查哪一個環節出錯了,下面有兩種錯誤發生.

```bash
10:11:33.191880 IP 192.6.1.120.9081 > 192.6.1.1.tftp:  26 RRQ "\Boot\BCD" octet tsize 0 
10:11:33.192593 IP 192.6.1.1.49187 > 192.6.1.120.9081: UDP, length 19
10:11:33.192686 IP 192.6.1.120.9082 > 192.6.1.1.tftp:  42 RRQ "\Boot\Fonts\wgl4_boot.ttf" octet tsize 0 
10:11:33.193248 IP 192.6.1.1.46264 > 192.6.1.120.9082: UDP, length 19
10:11:33.193369 IP 192.6.1.120.9083 > 192.6.1.1.tftp:  42 RRQ "\Boot\Fonts\wgl4_boot.ttf" octet tsize 0 
10:11:33.193925 IP 192.6.1.1.33097 > 192.6.1.120.9083: UDP, length 19
10:11:33.197568 IP 192.6.1.120.aurora > 192.6.1.1.tftp:  57 RRQ "\EFI\Microsoft\Boot\SecureBootPolicy.p7b" octet tsize 0 
```
<ul>
	<li><strong>octet tsize 0</strong>
通常是路徑錯誤 (Windows 不分大小寫),找不到檔案只會顯示 tsize 為 0 .
</li>
	<li><strong>"\Boot\BCD"</strong>
Windows 路徑表示方式 (\) 與 Linux (/) 不同,需要透過 tftp remap 來修正.
</li>
</ul>