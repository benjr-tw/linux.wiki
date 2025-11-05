測試環境為 Windows10

Windows 的 Task Scheduler (工作排程器) 重複工作間隔時間最小單位只能設定分鐘,可以透過一些技巧設定到秒,參考文章 https://dotblogs.com.tw/supershowwei/2018/10/29/161209

![alt](https://github.com/benjr-tw/linux/blob/main/task02.png?raw=true)

不過可以看到觸發時間是的設定是精細到秒數的,我們可以透過這個特性將建立多個相同的觸發程序,這樣就可以讓觸發程序以秒為單位.

![alt](https://github.com/benjr-tw/linux/blob/main/task03.png?raw=true)