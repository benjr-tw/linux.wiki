"Top" 是 Linux 提供的系統監控程式, 我們可以藉這支工具得知目前系統資源的使用狀態,使用方法很簡單直接在 command line 打入 top 即可,不過要怎麼看得懂他提供的資訊才是最重要的關鍵.

```bash
[root@benjr ~]# top
```

來看看每一行所代表的意思
<span style="color: #ff9900;"><strong>top - 14:47:30 up 10 days, 23:24, 2 user, load average: 0.00, 0.00, 0.00</strong></span>
<ul>
	<li>目前的電腦時間 : 14:47:30 up
</li>
	<li>電腦已經開機經過了多少時間 : 10 days, 23:24
</li>
	<li>目前登入系統的使用者有幾位 : 2 user
</li>
	<li>系統平均負載 : load average: 0.00, 0.00, 0.00 這裡有三個數字,各代表了前 1,5,10 分鐘的平均負載.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/top01.png?raw=true)

<span style="color: #ff9900;"><strong>Tasks: 107 total, 1 running, 106 sleeping, 0 stopped, 0 zombie</strong></span>
<ul>
	<li>目前所有的 Processes : <strong>Tasks: 107 total,</strong>
</li>
	<li>目前正在執行的 Processes : <strong>1 running,</strong>
</li>
	<li>目前沒在執行的 Processes : <strong>106 sleeping</strong>, 會睡著的原因大多是這個 process 需要等待某些 event 產生中斷,才會再度把他叫醒.
</li>
	<li>目前已經停止的 Processes : <strong>0 stopped,</strong>
</li>
	<li>目前已經死掉的 Processes : <strong>0 zombie</strong> 造成 zombie 的大多是父程序並不知道其子程序已經死亡,所以才會有這種狀況出現.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/top02.png?raw=true)

<span style="color: #ff9900;"><strong>Cpu(s): 0.0% us, 50.0% sy, 0.0% ni, 50.0% id, 0.0% wa, 0.0% hi, 0.0% si</strong></span>
<ul>
	<li><strong>0.0% us :</strong> User CPU time: 使用者的 Process 所花 CPU 的百分比.
</li>
	<li><strong>50.0% sy :</strong> System CPU time: Kernel 的 Process 所花 CPU 的百分比.
</li>
	<li><strong>0.0% ni :</strong> Nice CPU time: CPU 花在使用者的 process 改變優先順序的百分比.
</li>
	<li><strong>50.0% id :</strong> idle CPU time: 空閑 CPU 的百分比.
</li>
	<li><strong>0.0% wa :</strong> iowait CPU 花在等待 I/O 的百分比.
</li>
	<li><strong>0.0% hi :</strong> Hardware IRQ CPU 處理 hardware interrupts 的百分比.
</li>
	<li><strong>0.0% si :</strong> Software Interrupts CPU 處理 software interrupts 的百分比.</li>
</ul>
系統預設所看到的 CPU 是所有 CPU core 核心效能的平均值,如果要看個別的效能可以在 top 下面按數字 
<strong>"1"</strong> 可看到目前所有 CPU 的使用率.
<strong>"2"</strong> 可以看到依據 NUMA (請參考 <a href="http://benjr.tw/96788" rel="noopener" target="_blank">http://benjr.tw/96788</a> ) 分類的 CPU 使用率.
<strong>"3"</strong> 可以依據 NUMA 來選擇,該 Node 所有的 CPU 使用率.

![alt](https://github.com/benjr-tw/linux/blob/main/top03.png?raw=true)

<span style="color: #ff9900;"><strong>Mem: 1033660k total, 287052k used, 746608k free, 28676k buffers</strong></span>
<ul>
	<li><strong>1033660k total :</strong> 系統上所有的記憶體大小.
</li>
	<li><strong>287052k used :</strong> 目前已經使用的記憶體.可以細分為 1.Application Memory  2.Buffered Memory  3.Cached Memory 不過在這一行下只會看到 buffer 一種, Cached 則是列在 Swap 裡面.雖然列在 Swap 裡但他是實實在在的記憶體所佔的空間.
</li>
	<li><strong>746608k free :</strong> 目前沒有再用的記憶體.
</li>
	<li><strong>28676k buffers :</strong> 當成是 buffer 的記憶體大小,主要是當資料還來不及儲存到硬碟中暫儲在記憶體的資料..
</li>
	<li><strong>160084k cached :</strong> 雖然列在 swap 後面其實它是 記憶體使用的一部分,主要是當資料已經由硬碟中讀取出來,暫存在記憶體提供給應用程式接下來使用,用以提高存取效能.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/top04.png?raw=true)

<span style="color: #ff9900;"><strong>Swap: 2031608k total, 160k used, 2031448k free, 160084k cached</strong></span>
<ul>
	<li><strong>2031608k total :</strong> swap 的大小.
</li>
	<li><strong>160k used :</strong> 目前 swap 使用區塊大小.
</li>
	<li><strong>2031448k free :</strong> 目前沒有在使用的區塊大小.
</li>
	<li><strong>160084k cached :</strong> 雖然列在 swap 後面其實它是 記憶體使用的一部分,主要是當資料已經由硬碟中讀取出來,暫存在記憶體提供給應用程式接下來使用,用以提高存取效能.</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/top05.png?raw=true)

<strong><span style="color: #ff9900;">PID  USER  PR  NI  VIRT  RES  SHR S  %CPU  %MEM  TIME+  COMMAND</span></strong>
<ul>
	<li><strong>PID :</strong> Process ID
</li>
	<li><strong>USER :</strong> Processes 所屬的使用者
</li>
	<li><strong>PR :</strong> Prioary,Processes 優先順序
</li>
	<li><strong>NI :</strong> Nice 值,越低(-20)代表優先順序越高,越高(+20)代表優先順序越低.
</li>
</ul>
下面這三個值寫的很玄,請參考原始網頁.
http://gentoo-wiki.com/FAQ_Linux_Memory_Management#The_difference_among_VIRT.2C_RES.2C_and_SHR_in_top_output
<ul>
        <li><strong>VIRT :</strong>VIRT stands for the virtual size of a process, which is the sum of memory it is actually using.
</li>
	<li><strong>RES :</strong>RES stands for the resident size, which is an accurate representation of how much actual physical memory a process is consuming.
</li>
	<li><strong>SHR :</strong>SHR indicates how much of the VIRT size is actually sharable (memory or libraries). In the case of libraries, it does not necessarily mean that the entire library is resident. 
</li>
	<li><strong>S :</strong> status 狀態值下
        <ul>	
	       <li><strong>D :</strong> Uninterruptible sleep 這個 Process 已經進入 Sleeping 而且在等待 I/O 的結果.
</li>
	       <li><strong>R :</strong> Runnable 目前正在執行的 Process
</li>
	       <li><strong>S :</strong> Sleeping 目前沒在執行的 Process
</li>
	       <li><strong>T :</strong> Stopped 目前已經停止的 Process
</li>
	       <li><strong>Z :</strong> Zombie 造成 zombie 的大多是父程序並不知道其子程序已經死亡,所以才會有這種狀況出現.
</li>
</ul>
</li>
	<li><strong>%CPU :</strong> 目前這個 Process 的 CPU 使用率.
</li>
	<li><strong>%MEM :</strong> 目前這個 Process 的 Memory 使用率.
</li>
	<li><strong>TIME+ :</strong> 目前這個 Process 執行所花的時間.
</li>
	<li><strong>COMMAND :</strong> Process 的名稱</li>
</ul>

![alt](https://github.com/benjr-tw/linux/blob/main/top06.png?raw=true)


top 是個相當老的程式,現在有比較好用的 htop 可以選用,在 Ubuntu 可以透過 #apt-get install htop 即可下載.
<a href="http://benjr.tw/wp-content/uploads/2013/09/htop01.png"><img class="alignnone size-full wp-image-56463" src="http://benjr.tw/wp-content/uploads/2013/09/htop01.png" alt="htop01" width="641" height="387" /></a>