測試環境 Ubuntu 22.04 (Hyper-V VM)

如果安裝 Ubuntu 的時候沒使用 LVM 的格式就無法直接擴充 root (/) 磁區,需使用 Ubuntu-Desktop.iso 開機 + gparted 來完成.

先擴充 VM root 磁區的硬碟空間

![alt](https://github.com/benjr-tw/linux/blob/main/001.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/002.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/003.png?raw=true)

選擇從 Ubuntu-Desktop.iso 開機

![alt](https://github.com/benjr-tw/linux/blob/main/004.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/005.png?raw=true)


透過 gparted 開始 resize root(/) 磁區

![alt](https://github.com/benjr-tw/linux/blob/main/006.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/007.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/008.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/009.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/010.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/011.png?raw=true)


重開機,並選擇從 EFI 來開機.

![alt](https://github.com/benjr-tw/linux/blob/main/012.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/013.png?raw=true)

檢查一下,硬碟的確變大了.

![alt](https://github.com/benjr-tw/linux/blob/main/014.png?raw=true)
