martbits 的 transmit mode 有下列 5 種,不管是在 Traditional Mode(左圖) 或是 Smartmetric Mode(右圖) 都可以做設定.<br />
<ol>
	<li>
		<strong>Continuous</strong></li>
	<li>
		<strong>Single Burst</strong></li>
	<li>
		<strong>Multi Burst</strong></li>
	<li>
		<strong>Cont MultiBurst</strong></li>
	<li>
		<strong>Echo</strong></li>
</ol>

![alt](https://github.com/benjr-tw/linux/blob/main/smartbits_transmit_mode02.png?raw=true)

前面有試過 <a href="http://benjr.tw/4340" target="_blank"><strong>transmit a simple frame</strong></a> 使用的是 Single Burst 就直接指定你要傳送幾個封包,或是你可以選擇 Continuous 無限制的封包傳送.當我們要傳送的封包只有一種選擇時, Sibgle Burst 或是 Continuous 都很適合.如果你想要傳送多種封包時,如封包大小 64k, 128k,256k,512k,1024k,1518k 就可以使用 multi Burst 的方式來設定.只有使用3個參數.<br />

![alt](https://github.com/benjr-tw/linux/blob/main/smartbits_transmit_mode01.png?raw=true)


<ul>
	<li>
		<strong>Packets per Burst</strong><br />
		一次要傳送幾個封包,我設定了6種.</li>
	<li>
		<strong>Multi Burst Count</strong><br />
		上面封包要傳幾次,所以一共會傳送 60 個封包.</li>
	<li>
		<strong>Inter Burst</strong><br />
		系統會自行計算速度.</li>
</ul>
