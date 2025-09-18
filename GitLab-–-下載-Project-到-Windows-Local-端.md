測試環境 Windows 10 ( 虛擬機 )

這邊主要是透過 VSCode ( Visual Studio Code ) 去下載 GitLab (內部建立的) 上的 Project , 之後編輯可上傳 (Commit & push) 回去.需準備以下工作.

<h3><strong>下載 git 套件</strong></h3>
Windows 所需 git 套件可以在 https://git-scm.com/downloads 找到.

安裝完成後須初始化(只需要做一次) , 透過 git config 設定使用者名稱與 Mail .

```bash
PS C:\Users\Ben> git config --global user.name "Ben"
PS C:\Users\Ben> git config --global user.email "ben@gmail.com"
```

<h3><strong>建立 SSH 連線所需公私鑰</strong></h3>
我這邊主要是透過 VSCode (Visual Studio Code) 的 SSH 去下載 GitLab (內部建立的) 上的 Project .

基本上 Windows 跟 Linux 建立 Private / Public cryptography Key 指令是一樣的.

```bash
PS C:\Users\Ben> ssh-keygen -t rsa -C ben@gmail.com
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\Ben/.ssh/id_rsa):
Created directory 'C:\Users\Ben/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\Ben/.ssh/id_rsa.
Your public key has been saved in C:\Users\Ben/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:kr7QjA3zuFB63EfUpbgEp/EX+KegIDtHskOE4vo+gQM ben@gmail.com
The key's randomart image is:
+---[RSA 3072]----+
| .    o ... .    |
|o .    *.o +     |
|o.    . =.+      |
|E.+ o  +.o. .    |
|oo *+.o.S. o     |
|+ *+.%.o  .      |
| oo=* B .        |
|  oo o o         |
| .... .          |
+----[SHA256]-----+
```

這個檔案就是你自己的公鑰.

```bash
PS C:\Users\Ben> type .\.ssh\id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx+X9DG1wkiP5nFP/XIpRG4ArzfT+7DwslMNwC/rxm4TvDe3x90U= ben@gmail.com
```

<h3><strong>上傳公鑰到 Gitlab</strong></h3>
我們還需要把本機端的 SSH 公鑰上傳到 Gitlab 上.

我這邊使用 ben.sun 身分登入 GitLab 網頁,並點選 User Settings / SSH Keys .

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_user001.png?raw=true)

把剛剛的 id_rsa.pub 內容貼到網頁的 Key 裡面 ,並點選 Add Key 儲存起來.

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_user002.png?raw=true)

這樣在使用者端就不再需要帳號密碼了.

<h3><strong>透過 VSCode 從 Gitlab 下載 Project</strong></h3>
沒安裝的可以去下載 VSCode https://code.visualstudio.com/Download

我已經建好一個叫做 Test 的專案,在 克隆 (Clone) 選擇 在你的 IDE 打開 / Visual Studio Code (SSH)

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab011.png?raw=true)

選擇開啟

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab012.png?raw=true)

選擇資料夾來存放專案

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab013.png?raw=true)

第一次與 Gitlab 連線時須 接受他的公鑰,回答 “yes” .

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab014.png?raw=true)

選擇 Open

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab015.png?raw=true)

選擇 Trust

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab016.png?raw=true)

<h3><strong>回傳 Gitlab</strong></h3>
如果我們這邊有修改或是新增程式.

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab021.png?raw=true)

先儲存起來

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab022.png?raw=true)

在左邊的選單 Source Code Control 就可以 commit 與 push

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab024.png?raw=true)

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab025.png?raw=true)

回到 Gitlab 就可以看到變更的程式碼已回傳.

![alt](https://github.com/benjr-tw/linux/blob/main/win_gitlab031.png?raw=true)
