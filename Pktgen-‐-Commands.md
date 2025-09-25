Pktgen 是一個封包產生器, 可以先看一下下面的連結介紹.
<ul>
        <li>Pktgen 簡介 - <a href="http://benjr.tw/93300" target="_blank" rel="noopener noreferrer">http://benjr.tw/93300</a>
</li>
	<li>Pktgen 封包的傳送與接收 - <a href="http://benjr.tw/93394" target="_blank" rel="noopener noreferrer">http://benjr.tw/93394</a>
</li>
        <li>Pktgen 壓力測試 - <a href="http://benjr.tw/93413" target="_blank" rel="noopener noreferrer">http://benjr.tw/93413</a>
</li>
        <li>Pktgen 效能測試 - <a href="http://benjr.tw/93416" target="_blank" rel="noopener noreferrer">http://benjr.tw/93416</a>
</li>
</ul>

<strong>Pgcontrol commands: /proc/net/pktgen/pgctrl</strong>
主要是用來控制 pktgen 的行為
<ul>
	<li>start
</li>
	<li>stop</li>
</ul>
<strong>Thread commands: /proc/net/pktgen/kpktgend_0</strong>
你可能會看到多個 kpktgend ,kpktgend_0, kpktgend_1, kpktgend_2, kpktgend_3 …. ,這跟你的 CPU 的核心數量會一致,在使用 pktgen 的時候可以設定哪一個網路埠使用哪一個 CPU 核心來處理資料,kpktgend_0 就對應到 CPU 0 這個核心,以此類推 kpktgend_1 對應到 CPU 1 , kpktgend_2 對應到 CPU 2, kpktgend_3 對應到 CPU 3 …
<ul>
	<li>add_device
</li>
	<li>rem_device_all
</li>
	<li>max_before_softirq</li>
</ul>
<strong>Device commands: /proc/net/pktgen/eth0</strong>
eth0 這個裝置就是等一下我們要測試的裝置.如果你有多個網路裝置則會多出 eth1 , eth2 …  檔案.
<ul>
	<li>count
</li>
	<li>clone_skb
</li>
	<li>debug
</li>
	<li>frags
</li>
	<li>delay
</li>
	<li>src_mac_count
</li>
	<li>dst_mac_count
</li>
	<li>pkt_size
</li>
	<li>min_pkt_size
</li>
	<li>max_pkt_size
</li>
	<li>udp_src_min
</li>
	<li>udp_src_max
</li>
	<li>udp_dst_min
</li>
	<li>udp_dst_max
</li>
	<li>flag
</li>
	<li>IPSRC_RND
</li>
	<li>TXSIZE_RND
</li>
	<li>IPDST_RND
</li>
	<li>UDPSRC_RND
</li>
	<li>UDPDST_RND
</li>
	<li>MACSRC_RND
</li>
	<li>MACDST_RND
</li>
	<li>dst_min
</li>
	<li>dst_max
</li>
	<li>src_min
</li>
	<li>src_max
</li>
	<li>dst_mac
</li>
	<li>src_mac
</li>
	<li>clear_counters
</li>
	<li>dst6
</li>
	<li>src6
</li>
	<li>flows
</li>
	<li>flowlen</li>
</ul>

參考說明:
https://www.kernel.org/doc/Documentation/networking/pktgen.txt