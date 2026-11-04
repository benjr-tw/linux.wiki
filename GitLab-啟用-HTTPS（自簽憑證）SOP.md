AI 寫的
## 適用範圍與參數

本 SOP 將 Omnibus 安裝的 GitLab 從 HTTP 改為 HTTPS，使用含 IP SAN 的自簽憑證。已於 GitLab 16.5.1（RHEL 系）實測可用。

內網 IP 無法申請 Let's Encrypt，因此改用自簽憑證；若公司有內部 CA，可將 CA 簽發的憑證放在同樣路徑，其餘步驟不變。

所有指令以 root 執行，開始前先設定參數（後續步驟都在同一個 shell 工作階段內執行）：

```bash
export GITLAB_IP=192.8.1.75      # GitLab 主機 IP
export CERT_DAYS=3650            # 憑證效期（天）
export SSL_DIR=/etc/gitlab/ssl   # 憑證存放路徑
```

確認這台主機確實有該 IP：

```bash
ip -4 addr | grep "${GITLAB_IP}"
```

## 步驟一：備份設定檔

```bash
cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab.rb.bak.$(date +%Y%m%d)
```

## 步驟二：產生自簽憑證

憑證必須帶 `subjectAltName`，只寫 CN 會被瀏覽器與 Git 拒絕。檔名用 `<IP>.crt` / `<IP>.key`，GitLab 會自動對應。

```bash
mkdir -p "${SSL_DIR}"
chmod 755 "${SSL_DIR}"

openssl req -x509 -nodes -newkey rsa:4096 -days "${CERT_DAYS}" \
  -keyout "${SSL_DIR}/${GITLAB_IP}.key" \
  -out "${SSL_DIR}/${GITLAB_IP}.crt" \
  -subj "/C=TW/O=ASTL/CN=${GITLAB_IP}" \
  -addext "subjectAltName=IP:${GITLAB_IP}"

chmod 600 "${SSL_DIR}/${GITLAB_IP}.key"

# 確認憑證內容
openssl x509 -in "${SSL_DIR}/${GITLAB_IP}.crt" -noout -subject -enddate -ext subjectAltName
```

## 步驟三：修改 gitlab.rb

最容易漏掉的是 `external_url`：必須改成 `https://`，且整個檔案只能有一行生效。

先檢查目前有幾行 `external_url`（應為 1）：

```bash
grep -nE "^\s*external_url" /etc/gitlab/gitlab.rb
```

將 `external_url` 改為 https：

```bash
sed -i "s|^\s*external_url .*|external_url 'https://${GITLAB_IP}'|" /etc/gitlab/gitlab.rb
```

在檔案末端加入 SSL 設定（Ruby 設定以最後一次指定為準，放檔尾可確保生效）：

```bash
cat >> /etc/gitlab/gitlab.rb <<EOF

### HTTPS settings ($(date +%Y-%m-%d))
letsencrypt['enable'] = false
nginx['redirect_http_to_https'] = true
nginx['ssl_certificate']     = "${SSL_DIR}/${GITLAB_IP}.crt"
nginx['ssl_certificate_key'] = "${SSL_DIR}/${GITLAB_IP}.key"
EOF
```

確認結果：

```bash
grep -nE "^\s*(external_url|letsencrypt|nginx\['(ssl|redirect))" /etc/gitlab/gitlab.rb
```

## 步驟四：套用設定與開放防火牆

```bash
gitlab-ctl reconfigure 2>&1 | tail -30
gitlab-ctl status

firewall-cmd --permanent --add-service=https
firewall-cmd --reload
firewall-cmd --list-services
```

## 步驟五：驗證

```bash
# 443 是否在監聽
ss -tlnp | grep -E ':(80|443)\b'

# 對外提供的憑證與 SAN
openssl s_client -connect "${GITLAB_IP}:443" </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -ext subjectAltName

# API 測試（未帶 token 會回 401，代表 HTTPS 已通）
curl --cacert "${SSL_DIR}/${GITLAB_IP}.crt" "https://${GITLAB_IP}/api/v4/version"

# HTTP 是否轉址到 HTTPS（應看到 301 + Location: https://...）
curl -sI "http://${GITLAB_IP}" | grep -iE '^(HTTP|Location)'

# URL 與 Clone URL 應為 https
gitlab-rake gitlab:env:info | grep -E 'URL'
```

## 步驟六：周邊調整

自簽憑證預設不被信任，且 URL 從 http 變成 https，以下項目都要更新。先把 `${SSL_DIR}/${GITLAB_IP}.crt` 複製到各客戶端。

**Linux 客戶端（信任憑證）**

```bash
# RHEL / Rocky / CentOS
cp ${GITLAB_IP}.crt /etc/pki/ca-trust/source/anchors/gitlab-${GITLAB_IP}.crt
update-ca-trust

# Debian / Ubuntu
cp ${GITLAB_IP}.crt /usr/local/share/ca-certificates/gitlab-${GITLAB_IP}.crt
update-ca-certificates
```

**Windows 客戶端**：將 `.crt` 匯入「受信任的根憑證授權單位」，再讓 Git 使用 Windows 憑證存放區：

```powershell
Import-Certificate -FilePath .\<GITLAB_IP>.crt -CertStoreLocation Cert:\LocalMachine\Root
git config --global http.sslBackend schannel
```

**既有 clone 的 remote**

```bash
git remote set-url origin "https://${GITLAB_IP}/<group>/<project>.git"
git remote -v
```

**GitLab Runner**

```bash
mkdir -p /etc/gitlab-runner/certs
cp ${GITLAB_IP}.crt /etc/gitlab-runner/certs/${GITLAB_IP}.crt
sed -i "s|url = \"http://${GITLAB_IP}|url = \"https://${GITLAB_IP}|" /etc/gitlab-runner/config.toml
gitlab-runner restart
gitlab-runner verify
```

**其他**：Webhook、CI 腳本、備份/同步腳本中寫死 `http://<GITLAB_IP>` 的地方全部改為 https。HTTP 雖會轉址，但 API POST 與 git push 遇到轉址可能失敗。可用以下指令找出待改的檔案：

```bash
grep -rIl "http://${GITLAB_IP}" /etc /opt /root /home 2>/dev/null
```

## 疑難排解

| 症狀 | 常見原因 | 處理方式 |
| --- | --- | --- |
| `curl` 回 `Connection refused`，`openssl` 回 `no start line` | 443 沒有監聽：`external_url` 仍是 `http://`（本次實際遇到的原因） | 確認 `external_url` 為 `https://${GITLAB_IP}`，再 `gitlab-ctl reconfigure` |
| 改了 https 但仍是 http | 檔案中有兩行 `external_url`，後面的舊設定蓋掉新的 | 只保留一行後 reconfigure |
| reconfigure 報錯 | 憑證或金鑰路徑、檔名與 IP 不一致 | `ls -l ${SSL_DIR}` 核對檔名 |
| `gitlab-http.conf` 有 `listen *:443` 但 `ss` 看不到 | nginx 未重新載入 | `gitlab-ctl restart nginx` |
| 本機正常、其他電腦連不上 | 防火牆未開 443 | `firewall-cmd --permanent --add-service=https` |
| 客戶端 `SSL certificate problem` | 憑證未被信任，或缺 SAN | 依步驟六匯入憑證；以步驟二最後一行檢查 SAN |

常用診斷指令：

```bash
grep -n "listen" /var/opt/gitlab/nginx/conf/gitlab-http.conf
gitlab-ctl tail nginx --lines 30
```

## 回復與備份

要回復為 HTTP，還原備份的設定檔後 reconfigure：

```bash
cp /etc/gitlab/gitlab.rb.bak.<YYYYMMDD> /etc/gitlab/gitlab.rb
gitlab-ctl reconfigure
```

`gitlab-backup` 不會備份 `gitlab.rb`、`gitlab-secrets.json` 與憑證，需另外備份：

```bash
tar czf /root/gitlab-config-$(date +%Y%m%d).tgz \
  /etc/gitlab/gitlab.rb /etc/gitlab/gitlab-secrets.json "${SSL_DIR}"
```

憑證到期日可用 `openssl x509 -in "${SSL_DIR}/${GITLAB_IP}.crt" -noout -enddate` 查詢。更換憑證時重跑步驟二，再執行 `gitlab-ctl hup nginx`，並重新派發給客戶端與 Runner。
