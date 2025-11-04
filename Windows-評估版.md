評估版的 Windows server 可以使用 180天 , 如果到期還不管它就會發生伺服器一直自動關機的問題, 參考文章 - https://itorz324.blogspot.com/2020/03/extend-evaluation-windows-server.html 說明 評估版可以延展五次 180天的.

使用下面指令先查看剩下的天數，以及可延展次數.

```bash
slmgr.vbs -dlv 
```

下面指令去重設延展.

```bash
slmgr.vbs -rearm 
```

下面指令
重開機後再檢查看看.

```bash
slmgr.vbs -dlv
```