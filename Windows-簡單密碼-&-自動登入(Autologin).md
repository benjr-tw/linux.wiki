測試環境為 Windows server 2012 x64 / Windows server 2016 x64 (虛擬機) ,因為是用來測試的環境,所以登入方面能越簡單越好.

<h3><strong>簡單密碼</strong></h3>
Windows 需使用複雜密碼,要使用簡單密碼需透過 本機群組原則編輯器 來修改.

```bash
c:\Users\Administrator>gpedit
```

路徑如下:
Local Computer Policy \ Computer Configuration \ Windows Setting \ Seccurity settings \ Account Policies \ Passsword Policy \ Password must meet complexity requirements 設定 disable 之後即可以使用簡單密碼.

![alt](https://github.com/benjr-tw/linux/blob/main/PasswordPolicy003.png?raw=true)

<h3><strong>自動登入</strong></h3>
自動登入連密碼都不需要了,需透過 登錄編輯程式 來設定.

```bash
c:\Users\Administrator>Regedt32
```

路徑如下:
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon
<ol>
	<li>在 [DefaultUserName] 輸入欲自動登入的使用者帳號.
</li>
	<li>新增 (Edit / New / String Value) [DefaultPassword] 輸入欲自動登入的使用者帳號密碼.
</li>
	<li>新增 (Edit / New / String Value) [AutoAdminLogon] 輸入 1.
</li>
</ol>

![alt](https://github.com/benjr-tw/linux/blob/main/Autologon004.png?raw=true)

下次電腦重新開機就會自動登入了.

每次都需要再編輯一次很麻煩,可以把設定另存為 .reg 檔,按右鍵 / Merge 來匯入,或是透過 regedit.exe 來匯入(很怪 Regedt32.exe 不支援登錄檔 .reg 的匯出與匯入)

```bash
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon]
"DefaultUserName"="administrator"
"DefaultPassword"="111111"
"AutoAdminLogon"="1"
```