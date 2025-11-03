原來還可以設定封包流量

![alt](https://github.com/benjr-tw/linux/blob/main/smartbits.png?raw=true)

smartbits 預設(IFG)使用 100% 的流量方式去測試,不過我們可以使用 Frame Rate 的方式來設定要使用 #% 的方式去做測試.

note:
Interframe Gap (IFG)這邊指的是封包可傳送的最小間隔時間,速度會因為網卡的速度而不同,通常速度越快的網卡可間隔時間越小,如 10M: 9.6 微秒. 100M: 0.96 微秒. 1G: 0.096 微秒. 微秒( us : 0.000001  10的負6次方)

在 SmartWindow 下 Global Settings 選擇 Frame Rate ,並調整 Requested Utilization(%) 來選擇要測試流量大小.