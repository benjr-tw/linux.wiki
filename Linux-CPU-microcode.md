microcode（微碼－通常被用來修復小的處理器錯誤，並且經常可以在主機板的BIOS中找的到)
Intel 的 CPU 使用一種叫做 microcode 的技術來更正 CPU 在出貨以後可能會發現的一些錯誤,這技術就是就是 CPU 會預留一些空間來存放 CPU 的更正錯誤指令.而這些資料都會放在 BIOS 的 ROM 裡面,等系統開機後 CPU 就從 BIOS 的 ROM 來載入.
你可以在下面的網站更新 microcode 的資料
<a href="http://www.urbanmyth.org/microcode/" target="_blank">http://www.urbanmyth.org/microcode/</a>
更新方式如下

```bash
[root@benjr ~]# mkdir -p /dev/cpu
[root@benjr ~]# mkdir /dev/cpu/microcode c 10 184
[root@benjr ~]# tar microcode_ctl-xxx.tar.gz
[root@benjr ~]# cd microcode_ctl-xxx
[root@benjr ~]# make all
```