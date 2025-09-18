上傳到 GitLab 的程式有辦法自行進行測試嗎? 可以透過 CI/CD 的功能. 我們須編輯 .gitlab-ci.yml 檔案來指定整個流程

下面的範例使用 Windows 當作 Runner , 須先建立好 Gitlab Runner – Windows shell ( PowerShell) - <a href="https://benjr.tw/106161" rel="noopener" target="_blank">https://benjr.tw/106161</a>

將我們的專案 .gitlab-ci.yml 設定如下( 範例是 參考文章 https://editor.leonh.space/2022/gitlab-ci/ ).
```bash
stages:
  - build
  - test
  - deploy

default:
  tags:
    - windows
  before_script:
    - Set-Variable -Name "time" -Value (date -Format "%H:%m")
    - echo ${time}
    - echo "started by ${GITLAB_USER_NAME}"

build-job:
  stage: build
  script:
    - echo "running scripts in the build job"

test-job1:
  stage: test
  script:
    - echo "running scripts in the test job 1"

test-job2:
  stage: test
  script:
    - echo "running scripts in the test job 2"

deploy-job:
  stage: deploy
  script:
    - echo "running scripts in the deploy job"
```
詳細說明請參考 - <a href="https://benjr.tw/106230" rel="noopener" target="_blank">https://benjr.tw/106230</a>


但這邊有個問題是預設只要 Project 內的程式有更新就會建立 pipeline 來進行測試,如果需要指定狀況才執行 pipeline 可以透過定義 workflow 來避免太頻繁的 pipelines 工作.

在原先 .gitlab-ci.yml 新增加 workflow 區塊.
```bash
stages:
  - build
  - test
  - deploy

default:
  tags:
    - windows
  before_script:
    - Set-Variable -Name "time" -Value (date -Format "%H:%m")
    - echo ${time}
    - echo "started by ${GITLAB_USER_NAME}"

build-job:
  stage: build
  script:
    - echo "running scripts in the build job"

test-job1:
  stage: test
  script:
    - echo "running scripts in the test job 1"

test-job2:
  stage: test
  script:
    - echo "running scripts in the test job 2"

deploy-job:
  stage: deploy
  script:
    - echo "running scripts in the deploy job"

workflow:
  rules:
    - exists:
        - Image23.img
```

在 workflow 區塊指定在什麼情況下會產生新 pipeline 來執行所有的 Jobs (用來避免太頻繁的 pipelines 工作).
```bash
workflow:
  rules:
    - exists:
        - Image23.img
```
有以下參數可用,詳細請參考 - https://docs.gitlab.com/ee/ci/yaml/index.html#rules
<ul>
	<li><strong>rules: if</strong>
需搭配 Variables 來做條件式判斷.
</li>
	<li><strong>rules: changes</strong>
該檔案有被變更時才會產生 pipeline .
</li>
	<li><strong>rules: exists</strong>
在 Project 根目錄下有這個檔案才會產生 pipeline .
</li>
	<li><strong>when</strong>
Can only be always or never when used with workflow.
</li>
	<li><strong>variables</strong></li>
</ul>

這些關鍵字也都可以定義在 Job 上做更精細的控制. 詳細請參考 Job Rules – <a href="https://benjr.tw/106258" rel="noopener" target="_blank">https://benjr.tw/106258</a>