<h3><strong>Network performance utilities</strong></h3>
檢視網路效能的工具有區分軟體類的以及硬體類的.
<strong>Software based</strong>
<ul>
        <li><strong>Iperf</strong> - <a href="http://benjr.tw/462" rel="noopener" target="_blank">http://benjr.tw/462</a>
</li>
	<li><strong>IxChariot</strong> - <a href="http://benjr.tw/470" rel="noopener" target="_blank">http://benjr.tw/470</a>
IXIA 專業級的網路效能測試工具,相關系列 IxAutomate , IxExplorer , IxLoad
</li>
	<li><strong>Netperf</strong>
</li>
	<li><strong>NTttcp</strong> - <a href="http://benjr.tw/94564" rel="noopener" target="_blank">http://benjr.tw/94564</a>
</ul>

<strong>Hardware based</strong>
<ul>
	<li><strong>Spirent Smartbits 1G , Test center 10G</strong>
smartbits - <a href="http://benjr.tw/638" rel="noopener" target="_blank">http://benjr.tw/638</a> / TestCenter - <a href="http://benjr.tw/633" rel="noopener" target="_blank">http://benjr.tw/633</a> ,是一套專門用來檢視網路設備的硬體檢測裝置,是由 SPIRENT 這一家公司所提供主要可以用來檢視網卡或是 switch 等網路裝置.
</li>
	<li><strong>Ixia - IxNetwork</strong>
</li>
</ul>

<h3><strong>Impacted Network Performance</strong></h3>
系統裡面哪些會影響到 Network 網路的效能？
<ul>
	<li><strong>System</strong>: OS, CPU , Memory , BIOSe setting, PCI-E
在 Linux 下要如何得知 PCI-E Bus 使用的是 Gen(Generation) 1 還是 Gen2 還是新一代的 Gen 3 .請參考 <a href="http://benjr.tw/10842" target="_blank">http://benjr.tw/10842</a>
簡單的來說 如果是 10G x1 (port 埠) 就要使用 PCI-E Gen2 x4(16Gb/s) 以上的, 10G x2 (port 埠) 就要使用 PCI-E Gen2 x8(32Gb/s) 以上的,但如果是 40Gx1 (port 埠) 就要使用 PCI-E Gen3x8(63Gb/s) 以上的.</li>
	<li><strong>Ethernet</strong> : NVM image , Driver version , Driver configuration</li>
	<li><strong>Switch</strong></li>
	<li><strong>Traffic Generator</strong> : Software traffic generator , HW traffic generator</li>
</ul>

<h3><strong>Performance Tuning</strong></h3>
如何調整系統讓 Network 的效能會更好.
<ul>
	<li><strong>Disable irqbalance</strong>

```bash
# Killall irqbalance
```
或是

```bash
# /etc/init.d/irqbalance stop
```
IRQ (Interrupt request) 是當週邊裝置需要資料的傳輸時會產生一個中斷請求給 CPU ,並請 CPU 停止工作並幫忙處理處理週邊資料的傳輸,不過現在的系統都是多處理器或是多核心的處理器(CPU),所以作業系統透過 irqbalance 這個服務定期強制中斷應用程式(但 CPU 在切換不同的中斷時需要額外的時間處理 新資料的寫入和暫存指令快取),讓每個應用程式能更公平的方式分享 CPU 的資源,但在 realtime 即時環境下,應用程序通常是專用的,並綁定到特定的 CPU,所以不需要 irqbalance 這個服務守護.

所以啦!! 你也可以直接停掉服務試試看效能會不會比較好.

關於中斷 irqbalance 請參考 <a href="http://benjr.tw/93539" target="_blank">http://benjr.tw/93539</a></li>
	<li><strong>To turn off ITR</strong>

```bash
# ethtool -C ethX rx-usecs 0 tx-usecs 0 adaptive-rx off adaptive-tx off
```

ITR (Interrupt Throttle Rate) 不知道是幹嘛的,不過這邊使用了兩個參數 x-usecs , tx-usecs 與 adaptive-rx , adaptive-tx

我們先來看看什麼是 adaptive-rx , adaptive-tx, 查了一下參數資料 <a href="http://www.mellanox.com/related-docs/prod_software/MTNIC_for_XEN_Readme.txt" target="_blank">MTNIC_for_XEN_Readme.txt</a> 相信還是看不懂.

<strong>x-usecs , tx-usecs :</strong> Above an upper limit of packet rate, adaptive moderation will set the moderation time to its highest value. Below a lower limit of packet rate, the moderation time will be set to its lowest value.
<strong>adaptive-rx , adaptive-tx :</strong> By default, the driver uses adaptive interrupt moderation for the receive path, which adjusts the moderation time to the traffic pattern

不過在 Intel 的 <a href="http://www.intel.com/content/dam/doc/application-note/gbe-controllers-interrupt-moderation-appl-note.pdf" target="_blank">gbe-controllers-interrupt-moderation-appl-note.pdf</a> 文件有提到關於 ITR (Interrupt Throttle Rate)

其實概念很簡單 Intel 的網路卡有針對 ITR (Interrupt Throttle Rate) 做限制,也就是我們可以透過設定針對 Ethernet 網卡對系統處理器發出的 interrupt 的頻率.一共有 4 種演算法個針對不同的 I/O 狀況而定的.
<ul>
	<li>Bulk/Intermediate – 適用於大量的一般封包的網路傳輸.</li>
	<li>Low Latency – 流量不大 而且 小的數據封包明顯是多數時</li>
	<li>Lowest Latency – 小流量而且大多是小數據封包</li>
</ul>
除了可以透過 ethtool 來設定,在 Linux 下可以在載入模組時就先設定好.
<ul>
	<li>insmod e1000.ko InterruptThrottleRate=1 (Mode 1)</li>
	<li>insmod e1000.ko InterruptThrottleRate=0 (ITR off)</li>
	<li>insmod e1000.ko InterruptThrottleRate=8000 (Fixed value for all I/O patterns)</li>
</ul>
多個網路裝置時,可以一起設定.
<ul>
	<li>insmod e1000.ko InterruptThrottleRate=1,1,1,1</li>
</ul>
在 Linux 下 Interrupt Throttle Rate 與 Interrupt Rates ,Latency ,CPU Utilization 的數值如下
<head>
<style>
table, th, td {
    border: 1px solid black;
    border-collapse: collapse;
}
</style>
</head>

<table style="width:100%">
  <tr>
    <td>Mode/Value</td>
    <td>Interrupt Rates</td>		
    <td>Latency</td>
    <td>Throughput</td>
    <td>CPU Utilization</td>
  </tr>
 <tr>
    <td>3</td>
    <td>4,000 to 20,000</td>		
    <td>High to Low</td>
    <td>High</td>
    <td>Low to High</td>
  </tr>
 <tr>
    <td>1</td>
    <td>4,000 to 70,000</td>		
    <td>High to Low</td>
    <td>High</td>
    <td>Low to High</td>
  </tr>
 <tr>
    <td>0</td>
    <td>No Limit</td>		
    <td>Lowest</td>
    <td>Varies</td>
    <td>Highest</td>
  </tr>
 <tr>
    <td>Fixed Value</td>
    <td>100 to 100,000</td>		
    <td>High to Low</td>
    <td>Varies</td>
    <td>Low to High</td>
  </tr>
</table>
接下來討論 rx-usecs 與 tx-usecs ,通常封包資料從收到,到處理完然後再處理下一個封包資料的時間被稱為延遲 (latency) 時間.如果延遲時間太短則 cpu overhead (消耗 CPU)就會高.所以通常 kernels 2.6.15 以前的版本是 25us,之後的版本是  75us (單位為 us 10的負6次方,0.000001 秒).
</li>
	<li><strong>Run IRQ affinity</strong>

```bash
# set_irq_affinity ethX
```

IRQ (Interrupt request) 是當週邊裝置需要資料的傳輸時會產生一個中斷請求給 CPU ,並請 CPU 停止工作並幫忙處理處理週邊資料的傳輸,但 CPU 在切換不同的中斷時需要額外的時間處理 新資料的寫入和暫存指令快取),所以為了幫助平衡被中斷所產生的 CPU 負載,irq affinity 可以將特定 irq 的中斷隔離到單一個 CPU,使負載都是在這同一個處理器來處理.
關於 irq affinity 請參考 <a href="http://benjr.tw/99353" target="_blank">http://benjr.tw/99353</a></li>
	<li><strong>To set ring size</strong>
ring size (或是 ring buffer) 是網路卡所需要的一塊記憶體空間,藉由增加網路介面接收信號緩衝區( ring size , ring buffer ) 的容量有助於抑制行程切換次數的增加,我們可透過 ethtool -g ethX 顯示數值,或是透過 ethtool -G ethx 來設定,不過這最大值在編譯驅動程式時就已經決定.
```bash
# ethtool -G ethX rx 4096 tx 4096
```

</li>
	<li><strong>To turn off general receive offload</strong>
GRO (generic receive offload) 他是 LRO(Large Receive Offload) 的增強版,主要是針對TCP的機制，LRO 與 GRO 它將多個 TCP 封包集合在一個大封包才交給上層的其他網絡協議,這樣可以減少上層協議處理的數量.但如果在測試效能時,還是關閉這樣功能,避免效能的降低.

我們可透過 ethtool -k ethX 顯示數值,或是透過 ethtool -K ethx 來設定

```bash
# ethtool -K ethX gro off
```

</li>
	<li><strong>Disable CPU C stat</strong>
ACPI 定義了 C-State 也就是 CPU 的省電模式,其中包含了 C0（CPU 的 Working State）以及 Cx (x >= 1 CPU的睡眠模式).
</li>
	<li><strong>Disable ASPM</strong>
ASPM (Active State Power Management)主動式電源的管理機制是針對 PCI-E 的省電模式管理的新模式.
</li>
	<li><strong>Check PCIe max_payload_size</strong>
最大的資料承載量大小(Max Payload Size) 也就是 PCI-E 重送緩衝器的大小.
</li>
	<li><strong>Hardware Traffice Generator - run with multiple source IP addesses</strong>
</li>
</ul>