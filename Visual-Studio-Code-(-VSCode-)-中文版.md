測試環境 Windows 10 ( 虛擬機 )

主要在使用 Gitlab 時會使用 VSCode 當作主要編輯器,找半天找不到可以設定成中文介面,原來是要在 Extensions 安裝中文版的套件.

<h3><strong>安裝中文版</strong></h3>
在左方功能列表點選 Extensions 並輸入 Chinese 選擇中文（繁體）按下 "Install" 來安裝中文語系套件.

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab001.png?raw=true)

需重新啟動 VSCode

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab002.png?raw=true)

<h3><strong>遇到的問題</strong></h3>
但遇到一個問題,第一次要下載 Gitlab 的 Project 須接受對方的公鑰卻一直卡在這邊, 我猜應該是 SSH 連線時須回答 "yes" 而不是 "是" 所造成的影響.

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab008.png?raw=true)

<h3><strong>切換英文版</strong></h3>
要切換為英文版時,需按下 ctrl + shift + P , 輸入 display 並選擇 "Configure Display Language" , 切換成成所需版本.

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab009.png?raw=true)
