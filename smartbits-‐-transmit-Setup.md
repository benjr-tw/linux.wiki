透過 Smartbits 可以得知網卡效能和 封包/訊框 傳送接收的情況,現在先來介紹一下我們要如何設定封包/訊框 的樣式.在 Smartbits 的網路埠(必須已經 Reserve This Module) 設定模式有兩種<br />
<ul>
	<li>
		<strong>Streams Setup</strong><br />
		使用上有點像是精靈模式(wizard mode),我個人比較不喜歡這樣的設定方式.</li>
	<li>
		<strong>Traditional Mode</strong><br />
		SmartBits 預設使用 Streams Setup 必須移除 SmartMetric Mode 才會出現 Traditional Mode.下面介紹會以此模式為主.<br />
		這預設值可以透過 Options / Preferences / User Preferences / General / SmartMetrics Ethernet Cards 來修改, 預設是有勾選 Default to SmartMetrics mode for all SmartMetrics capable-modules.(也就是 SmartMetric Mode) 移除之後預設就變成 Traditional Mode.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/smart36.png?raw=true)


在 Traditional Mode 可以做設定的如下
<strong>Transmit Mode &nbsp;/ &nbsp;Length (bytes) &nbsp;/ &nbsp;Background &nbsp;/ &nbsp;Interpacket Gap &nbsp;/ &nbsp;VFD1 Setup(MAC Destination) &nbsp;/ &nbsp;VFD2 Setup(Mac Source) &nbsp;/ VFD3 Setup(Protocol) &nbsp;/ &nbsp;Error Generation</strong>

![alt](https://github.com/benjr-tw/linux/blob/main/smart37.png?raw=true)

<ul>
	<li>
		<strong>Transmit Mode</strong><br />
		Transmit Mode 有 5 種分別為 Continuous / Single Burst / Multi Burst / Con MultiBurst / Echo</li>
	<li>
		<strong>Length (bytes)</strong><br />
		封包長度可為固定的 60 bytes 或是採用 Random 大小.</li>
	<li>
		<strong>Background</strong><br />
		要傳送封包的資料內容值可以在這邊來決定.</li>
	<li>
		<strong>Interpacket Gap</strong><br />
		網路傳輸速度,取決於你網路裝置的快慢 10 M / 100 M 或是 1G / 10 G</li>
	<li>
		<strong>VFD1 Setup(MAC Destination)</strong><br />
		指定要對方 MAC Address (接受端)</li>
	<li>
		<strong>VFD2 Setup(Mac Source)</strong><br />
		指定自己傳送端的 Mac Address</li>
	<li>
		<strong>VFD3 Setup(Protocol)</strong><br />
		也就是指定 EtherType 請自行參考 wiki 網站 <a href="http://en.wikipedia.org/wiki/EtherType" target="_blank">http://en.wikipedia.org/wiki/EtherType</a> 說明</li>
        <li>	<strong>Error Generation</strong><br />
		產生有 CRC Error 的封包.</li>
</ul>

