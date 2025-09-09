測試環境為 CentOS8 (虛擬機)

Python 的 psutil (python system and process utilities) 套件是一個可以跨平台讀取系統 CPU 與 memory (這邊說明), 其他如 disks 與 network 請參考 - <a href="https://benjr.tw/105296" rel="noopener" target="_blank">https://benjr.tw/105296</a> , sensors 資訊與使用率工具.

安裝 psutil 套件.
```bash
[root@localhost ~]# pip install psutil
``` 

```bash
[root@localhost ~]# python3
Python 3.6.8 (default, Sep 21 2021, 20:17:36)
[GCC 8.4.1 20200928 (Red Hat 8.4.1-1)] on linux
Type "help", "copyright", "credits" or "license" for more information.
``` 
匯入 psutil 套件.
```bash
>>> import psutil
``` 

<h3><strong>CPU</strong></h3>
先來看一下與 CPU 相關資訊,下面指令可以看 CPU 的核心數,核心有分實體與邏輯顆數,透過 logical = True (邏輯 CPU 數量) 或是 False (實體 CPU 數量)來指定.

```bash
>>> psutil.cpu_count()
4
>>> psutil.cpu_count(logical=False)
4
``` 
因為我的是虛擬機所以看到的實體與邏輯 CPU 數量都一樣.

檢視 CPU 的工作頻率,有分 current(目前) , min (最低) 與 max(最高) ,單位為 Mhz.
```bash
>>> psutil.cpu_freq()
``` 
好像我是虛擬機的緣故,所以看不到資訊.

檢視 CPU 在指定時間 interval 的使用率, 透過 percpu = True 來檢視單顆 CPU 或是 False 檢視全部 CPU.
```bash
>>> psutil.cpu_percent(interval=5, percpu=True)
[0.0, 0.0, 0.0, 0.0]
>>> psutil.cpu_percent(interval=5, percpu=False)
0.0
``` 


透過下面可以檢視 CPU 資源在不同使用狀態下 (如 user , system 與 idle) 的個別花費秒數,回傳值會依據不同平台略有不同. 
```bash
>>> psutil.cpu_times()
scputimes(user=253.15, nice=14.22, system=246.0, idle=469523.2, iowait=5.95, irq=247.52, softirq=157.34, steal=0.0, guest=0.0, guest_nice=0.0)
``` 
<ol>
	<li><strong>user</strong>: time spent by normal processes executing in user mode; on Linux this also includes guest time
</li>
	<li><strong>system</strong>: time spent by processes executing in kernel mode
</li>
	<li><strong>idle</strong>: time spent doing nothing</li>
</ol>

以下屬性會因為使用平台而異.
<ol>
	<li><strong>nice (UNIX)</strong>: time spent by niced (prioritized) processes executing in user mode; on Linux this also includes guest_nice time
</li>
	<li><strong>iowait (Linux)</strong>: time spent waiting for I/O to complete. This is not accounted in idle time counter.
</li>
	<li><strong>irq (Linux, BSD)</strong>: time spent for servicing hardware interrupts
</li>
	<li><strong>softirq (Linux)</strong>: time spent for servicing software interrupts
</li>
	<li><strong>steal (Linux 2.6.11+)</strong>: time spent by other operating systems running in a virtualized environment
</li>
	<li><strong>guest (Linux 2.6.24+)</strong>: time spent running a virtual CPU for guest operating systems under the control of the Linux kernel
</li>
	<li><strong>guest_nice (Linux 3.2.0+)</strong>: time spent running a niced guest (virtual CPU for guest operating systems under the control of the Linux kernel)
</li>
	<li><strong>interrupt (Windows)</strong>: time spent for servicing hardware interrupts ( similar to “irq” on UNIX)
</li>
	<li><strong>dpc (Windows)</strong>: time spent servicing deferred procedure calls (DPCs); DPCs are interrupts that run at a lower priority than standard interrupts.</li>
</ol>

預設 percpu=False 可以指定為 True 來檢視單顆 CPU 狀態.
```bash
>>> psutil.cpu_times(percpu=True)
[scputimes(user=37.87, nice=3.28, system=44.2, idle=117496.38, iowait=0.69, irq=56.23, softirq=6.25, steal=0.0, guest=0.0, guest_nice=0.0), scputimes(user=35.9, nice=3.58, system=111.74, idle=117338.95, iowait=4.45, irq=58.53, softirq=11.22, steal=0.0, guest=0.0, guest_nice=0.0), scputimes(user=30.9, nice=3.14, system=42.73, idle=117479.69, iowait=0.32, irq=63.51, softirq=11.42, steal=0.0, guest=0.0, guest_nice=0.0), scputimes(user=148.48, nice=4.22, system=47.35, idle=117246.12, iowait=0.48, irq=69.25, softirq=128.46, steal=0.0, guest=0.0, guest_nice=0.0)]
```

更多關於 CPU 資訊請參考說明文件 https://psutil.readthedocs.io/en/latest/#cpu

<h3><strong>Memory</strong></h3>
檢視記憶體的使用狀況.

```bash
>>> print(psutil.virtual_memory())
svmem(total=8118042624, available=6396657664, percent=21.2, used=1388883968, free=4685815808, active=215633920, inactive=2646134784, buffers=3276800, cached=2040066048, shared=20049920)
```
<ol>
	<li><strong>total:</strong> total physical memory (exclusive swap).
</li>
	<li><strong>available:</strong> the memory that can be given instantly to processes without the system going into swap. This is calculated by summing different memory values depending on the platform and it is supposed to be used to monitor actual memory usage in a cross platform fashion.</li>
</ol>
以下屬性會因為使用平台而異.
<ol>
	<li><strong>used:</strong> memory used, calculated differently depending on the platform and designed for informational purposes only. total - free does not necessarily match used.
</li>
	<li><strong>free:</strong> memory not being used at all (zeroed) that is readily available; note that this doesn’t reflect the actual memory available (use available instead). total - used does not necessarily match free.
</li>
	<li><strong>active (UNIX):</strong> memory currently in use or very recently used, and so it is in RAM.
</li>
	<li><strong>inactive (UNIX):</strong> memory that is marked as not used.
</li>
	<li><strong>buffers (Linux, BSD):</strong> cache for things like file system metadata.
</li>
	<li><strong>cached (Linux, BSD):</strong> cache for various things.
</li>
	<li><strong>shared (Linux, BSD):</strong> memory that may be simultaneously accessed by multiple processes.
</li>
	<li><strong>slab (Linux):</strong> in-kernel data structures cache.
</li>
	<li><strong>wired (BSD, macOS):</strong> memory that is marked to always stay in RAM. It is never moved to disk.</li>
</ol>

檢視 swap memory 虛擬記憶體的使用狀況.
```bash
>>> psutil.swap_memory()
sswap(total=4226805760, used=0, free=4226805760, percent=0.0, sin=0, sout=0)
```
<ol>
	<li><strong>total:</strong> total swap memory in bytes
</li>
	<li><strong>used:</strong> used swap memory in bytes
</li>
	<li><strong>free:</strong> free swap memory in bytes
</li>
	<li><strong>percent:</strong> the percentage usage calculated as (total - available) / total * 100
</li>
	<li><strong>sin:</strong> the number of bytes the system has swapped in from disk (cumulative)
</li>
	<li><strong>sout:</strong> the number of bytes the system has swapped out from disk (cumulative)</li>
</ol>

更多關於 Memory 資訊請參考說明文件 https://psutil.readthedocs.io/en/latest/#memory