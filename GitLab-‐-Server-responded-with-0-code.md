測試環境 Ubuntu 22.04.1

因為我的工作環境有兩個網段,其中 192.168.31.0/255.255.255.0 的 IP 透過 NAT( 192.168.31.133 ) Port Forwarding 轉出去.

目前有一台 Gitlab server (IP: 192.168.31.131 ) 放在 192.168.31.0 網段,關於 NAT Port Forwarding 或 DNAT ( Destination Network Address Translation) 請參考 - <a href="https://benjr.tw/103990" rel="noopener" target="_blank">https://benjr.tw/103990</a>

Gitlab Server IP:Port 192.168.31.131:80 NAT Port Forwarding 到 192.168.88.128:80 如下圖.

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_nat.png?raw=true)


使用者透過 192.168.31.0 網段使用 GitLab 192.168.31.131 時都沒問題,但連線 192.168.88.128 時在編輯 wiki 時,卻發現無法插入附件,並會顯示 Server responded with 0 code 

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_wiki001.png?raw=true)


檢視 Gitlab 的訊息,可以看到以下兩個錯誤.

```bash
root@ben-virtual-machine:~# cat /var/log/gitlab/gitlab-rails/production.log
Raven 3.1.2 configured not to capture errors: DSN not set
[ActionDispatch::HostAuthorization::DefaultResponseApp] Blocked host: example.org
```
<ul>
	<li><strong>DNS rebinding attacks</strong>
</li>
	<li><strong>Blocked host: example.org</strong>
上網查詢好像是這一類的錯誤.
<strong>HTTP Host header attacks</strong> - https://portswigger.net/web-security/host-header
<strong>Cross-Origin Resource Sharing (CORS) or cross domain error</strong> - https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#simple_requests</li>
</ul>

透過 Chrome 工具檢視錯誤為 dropzone.js:1371

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_wiki002.png?raw=true)


上網查了半天說是 還是不知道要怎麼辦,目前只知道以下兩種方式來避免這個問題.

<ol>
	<li>變更 external_url 為其他 IP
最後是把 external_url 改成 192.168.88.128

```bash
root@ben-virtual-machine:~# vi /etc/gitlab/gitlab.rb
external_url 'http://192.168.88.128'
```

重新配置運行(gitlab-ctl reconfigure )
```bash
root@ben-virtual-machine:~# gitlab-ctl reconfigure
```

但會變成透過 192.168.31.131 連 Gitlab 時無法插入附件.
</li>
	<li>變更 external_url 為 Hostname
這個要靠 DNS 或是 hosts (Windows : C:\Windows\System32\drivers\etc\hosts 檔案 ) 來幫忙解析.

```bash
root@ben-virtual-machine:~# vi /etc/gitlab/gitlab.rb
external_url 'http://Internal-Gitlab'
```

重新配置運行(gitlab-ctl reconfigure )
```bash
root@ben-virtual-machine:~# gitlab-ctl reconfigure
```
</li>
</ol>

Gitlab 有一個關於 allowed_hosts 設定 - https://docs.gitlab.com/omnibus/settings/configuration.html#configuring-the-external-url-for-gitlab ,但試過沒用.
```bash
root@ben-virtual-machine:~#  /etc/gitlab/gitlab.rb
gitlab_rails['allowed_hosts'] = ['gitlab.example.com']
```