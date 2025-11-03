一般 1G 網卡支援 <span style="color: rgb(0, 0, 0); "><strong>10baseT/Half ,10baseT/Full ,100baseT/Half ,100baseT/Full ,1000baseT/Full</strong></span><strong> </strong>等不同速度和半速 ( half ) 和全速 ( full) 可以選擇.在 Linux 下使用 #ethtool 即可看到.
```bash
[root@benjr ~]# ethtool eth0 
Settings for eth0
          Supported ports: [ TP ]
          Supported link modes: 10baseT/Half 10baseT/Full
          100baseT/Half 100baseT/Full
          1000baseT/Full
          Supports auto-negotiation: Yes
          Advertised link modes: 10baseT/Half 10baseT/Full
          100baseT/Half 100baseT/Full
          1000baseT/Full
          Advertised auto-negotiation: Yes
          Speed: 100Mb/s
          Duplex: Full
          Port: Twisted Pair
          PHYAD: 1
          Transceiver: internal
          Auto-negotiation: on
          Supports Wake-on: pumbag
          Wake-on: g
          Current message level: 0×00000001 (1)
          Link detected: yes
```


那 smartbits 也可以設定成不同的速度 &nbsp;10baseT/Half &nbsp; 10baseT/Full &nbsp; 100baseT/Half &nbsp; 100baseT/Full &nbsp; 1000baseT/Full 來跑嗎??<br />


![alt](https://github.com/benjr-tw/linux/blob/main/smartbit_speed02.png?raw=true)


當然可以在 smartbits 的埠點選,並在 <span style="color: rgb(0, 0, 0); "><strong>MII Advertisement</strong></span><strong> </strong>可以看到目前該埠使用的速度,我們可以直接點選&nbsp;<span style="color: rgb(0, 0, 0); "><strong>Advertise All</strong></span><strong> </strong>讓系統把所有支援的速度勾選,然後再刪除你不要的,你也可以單獨勾選想要測試的速度即可.<br />


再來點選 <span style="color: rgb(0, 0, 0); "><strong>Restart AutoNegotiation</strong></span> 系統會為你剛剛在&nbsp;<strong> <span style="color: rgb(0, 0, 0); ">MII Advertisement</span> </strong>找出最適合的速度來跑接下來的測試.<br />


系統目前使用的速度會顯是在該埠上.如下圖:

![alt](https://github.com/benjr-tw/linux/blob/main/smartbit_speed03.png?raw=true)
