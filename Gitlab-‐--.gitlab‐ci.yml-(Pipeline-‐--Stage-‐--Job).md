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

整個架構流程為
<h3><strong>Pipeline -> Stage -> Job</strong></h3>
<ul>
	<li><strong>Pipeline</strong>
整個 Pipeline 是由 不同的 Stage ( 上面範例為 : build , test , deploy) 所組成 ( 當前面 Stage 失敗之後,後面的 Stage 就會暫停 ).
</li>
	<li><strong>Stage</strong>
不同的 Stage 包含不同的 Job (如: test stage 就包含 test-job1 與 test-job2 ),同一個 Stage 所執行的時間點是依序的 ( 在 build stage 結束後會依序執行 test stage 的 test-job1 與 test-job2 )
</li>
	<li><strong>Job</strong>
每個 script 所定義的實際工作內容 ,可以定義多個 script 來依序執行 , 也可以使用 before_script 或是 after_script 在執行這些 script 的前後來執行.
</li>
</ul>

執行結果:

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_wrunner001.png?raw=true)

各別點進去可以看到詳細執行內容.

![alt](https://github.com/benjr-tw/linux/blob/main/gitlab_wrunner002.png?raw=true)

來看一下 .gitlab-ci.yml 設定檔案寫了什麼, 詳細參數使用方式請參考 - https://docs.gitlab.com/ee/ci/yaml/#keywords 

Stage 指定我們要依序執行那些 pipeline (流水線),這邊定義了 build , test , deploy 3個流水線.
```bash
stages:
  - build
  - test
  - deploy
```

每個 Job 共用的工作可以定義在 預設 default 區塊.
```bash
default:
  tags:
    - windows
  before_script:
    - Set-Variable -Name "time" -Value (date -Format "%H:%m")
    - echo ${time}
    - echo "started by ${GITLAB_USER_NAME}"
```
可用以下關鍵字作定義:
<ul>
	<li><strong>after_script</strong>
每個 Job 執行後須做的動作.
</li>
	<li><strong>artifacts</strong>
</li>
	<li><strong>before_script</strong>
每個 Job 執行前須做的動作.
</li>
	<li><strong>cache</strong>
</li>
	<li><strong>hooks</strong>
</li>
	<li><strong>id_tokens</strong>
</li>
	<li><strong>image</strong>
</li>
	<li><strong>interruptible</strong>
</li>
	<li><strong>retry</strong>
</li>
	<li><strong>services</strong>
</li>
	<li><strong>tags</strong>
指定要執行哪一個 runner .
</li>
	<li><strong>timeout</strong></li>
</ul>

接下來就是定義 不同的 Stage 與其執行的 Job 內容.

```bash
build-job:
  stage: build
  script:
    - echo "running scripts in the build job"
```
```bash
test-job1:
  stage: test
  script:
    - echo "running scripts in the test job 1"

test-job2:
  stage: test
  script:
    - echo "running scripts in the test job 2"
```
```bash
deploy-job:
  stage: deploy
  script:
    - echo "running scripts in the deploy job"
```

預設只要 Project 內的程式有更新就會建立 pipeline 來進行測試,如果需要指定狀況才執行 pipeline 可以透過定義 workflow 來避免太頻繁的 pipelines 工作,詳細請參考.
<ul>
	<li><strong>Job Rules</strong> – <a href="https://benjr.tw/106258" rel="noopener" target="_blank">https://benjr.tw/106258</a>
</li>
	<li><strong>Workflow Rules</strong> – <a href="https://benjr.tw/106251" rel="noopener" target="_blank">https://benjr.tw/106251</a></li>
</ul>