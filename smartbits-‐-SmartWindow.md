SmartBits 是一套專門用來檢視網路設備的裝置,主要可以用來檢視網卡或是 switch 等網路裝置.是由 SPIRENT 這一家公司所提供的硬體檢測裝置.&nbsp;<a href="http://www.spirent.com/Solutions-Directory/Smartbits.aspx" target="_blank">http://www.spirent.com/Solutions-Directory/Smartbits.aspx</a>

![alt](https://github.com/benjr-tw/linux/blob/main/smart01.png?raw=true)

SmartBits 主要可用來檢視在 10/100 MB 1/10G 的網路環境,新一代的產品&nbsp;SPIRENT TestCenter&nbsp;<a href="http://www.spirent.com/Solutions-Directory/Spirent-TestCenter.aspx" style="text-decoration: none; font-weight: bold; color: rgb(178, 31, 136);" target="_blank">http://www.spirent.com/Solutions-Directory/Spirent-TestCenter.aspx</a>&nbsp;除了原有的 smartbits 外還整合Adtech,Avalanche,ThreatEX,Abacus 等網路相關產品.先來看看 Smartbits 的簡易使用方式.

在安裝完 Smartbits 的主程式 SmartWindow (start/program/smartbit/smart Window) 點選屬於自己型號的 smartbits.目前我的型號是 SM-6000(B/C)

此時還沒和 smartbits 連上線,點選 /options/Connection Setup/&hellip;&nbsp;

![alt](https://github.com/benjr-tw/linux/blob/main/smart02.png?raw=true)

輸入你遠端的 Smartbits IP 我的是 172.16.0.21 下面還有個 ping 的指令可以先讓我們試試看在本地端可守連接到遠端的 smartbits.如果遠端 smartbits 系統正常就會回應.

![alt](https://github.com/benjr-tw/linux/blob/main/smart03.png?raw=true)


剛剛只是設定好遠端 smartbits 的 IP 現在按 [F8] 去連接遠端 smartbits 或是在點選 /Actions/Connect&nbsp;

![alt](https://github.com/benjr-tw/linux/blob/main/smart04.png?raw=true)

		
顯示設備數目會依據你實際 smartbits 的裝備來呈現,最重要的一點是如果要使用該模組必須先在該模組按右鍵並點選 &quot;Reserve This Module&quot; &nbsp;之後就可以使用該模組.

![alt](https://github.com/benjr-tw/linux/blob/main/smart05.png?raw=true)

		
這邊切記一點如果使用完畢之後必須將該模組釋放掉 (Release This Module),以避免下次登入時該模組時無法再給其他使用者來使用,如果真的遇到該模組無法使用時最快的方式就必須重新關閉/開啟 smartbits ,如果還有其他使用者在使用其他模組時可以使用 telnet 登入 smartbits 的指令式控制端.登入系統後使用 &quot;su&quot; 轉換使用者為 Superuser,使用 &quot;card&quot; 指令釋放原先的模組.

```bash
SMB-6000 Multiport Controller
Copyright (c) 2000, Spirent Communications
login: xxxx
>>
>>su
Please enter password:
SuperUser mode entered.
SU>>card show
 
    CARD LOCATION       USER IP ADDRESSES
 
         1A         172.16.0.33:2230
         1B         172.16.0.33:2230
         2A         172.16.0.33:2230
         2B             idle
         3A             idle
         3B             idle
         4A             idle
         4B             idle
         5A             idle
         5B             idle
         6A             idle
         6B             not present
 
SU>>card reset 1A
Cannot reset card 1A, it is in use.
Reset complete
```

目前我預留了 3 個模組來使用.

![alt](https://github.com/benjr-tw/linux/blob/main/smart06.png?raw=true)

此時這3個模組就可以供我測試網卡或是 Switch 裝置.