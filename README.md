# Jen織小舖

手鉤織品牌的展示網站：首頁、作品列表、商品頁（照片、故事、配色模擬器），以及只有管理者能進的商品後台。

- 技術：ASP.NET Core 9 Razor Pages、EF Core + SQLite、Cookie 驗證、xUnit
- 官網（GitHub Pages 靜態輸出）：https://jhcraftstudio.com
- 目前進度與待辦：`docs/status.md`
- 規格：`openspec/specs/`（網站目前的行為）；設計與決策紀錄：`openspec/changes/archive/`（每個 change 的 proposal / design / specs / tasks）

## 在本機執行

需要 .NET 9 SDK。

```bash
cd JenJenKnits
dotnet run --launch-profile http
```

打開 http://localhost:5178 。第一次啟動會自動建立／升級資料庫（`App_Data/jenjenknits.db`）。

```bash
dotnet test        # 在 repo 根目錄執行全部測試
```

## 商品資料放在哪裡

| 內容 | 位置 | 怎麼改 |
|---|---|---|
| 文字資料（名稱、價格、故事…） | `JenJenKnits/App_Data/jenjenknits.db` | 後台 `/admin` |
| 照片 | `JenJenKnits/wwwroot/products/{slug}/` | 直接放檔案 |

照片檔名規則：`cover.jpg` 封面（必要，沒有封面的商品不會出現在前台）、`01.jpg`、`02.jpg`… gallery、`colors.jpg` 色卡；副檔名可用 jpg / jpeg / png / webp。

## 後台

網址：http://localhost:5178/admin （前台沒有連結到這裡，也不會被搜尋引擎收錄）

### 第一次設定管理員帳號（每台電腦各做一次）

帳號密碼不放在 git 裡，存在本機的 user-secrets：

```bash
cd JenJenKnits
dotnet run -- hash-password                                  # 輸入密碼（至少 12 字），印出雜湊值
dotnet user-secrets set "Admin:UserName" "你的帳號"
dotnet user-secrets set "Admin:PasswordHash" "上一步印出的雜湊值"
```

沒設定時前台照常運作，後台登入一律失敗。

### 上架新商品

1. 後台「新增商品」：輸入名稱與網址代稱（slug，例如 `mustard-tote`），會先存成草稿
2. 照片放進 `wwwroot/products/{slug}/`：`cover.jpg`（封面）、`01.jpg`、`02.jpg`…、`colors.jpg`（色卡），重新整理編輯頁就會在「照片」區看到縮圖
3. 回到後台照「資料完成度」補完資料，打開「發布到前台」並儲存（故事打字時會自動預覽；沒存就離開頁面，瀏覽器會先詢問）

後台的版面樣稿在 `docs/design/admin-redesign/`（瀏覽器直接打開）。

### 兩台電腦之間同步（重要）

資料庫是一個檔案，跟著 git 走：

- **改資料前先 `git pull`**
- **改完立刻 commit 並 push** `JenJenKnits/App_Data/jenjenknits.db`（和新放的照片）
- 不要在兩台電腦上同時改資料：資料庫檔沒辦法自動合併，衝突時只能二選一

後台頁首會顯示資料最後修改的時間（台灣時間），可以用來確認是不是最新的資料。

## 更新展示網站（GitHub Pages）

GitHub Pages 只能放靜態檔案，所以是把本機執行中的網站輸出成 HTML 再推上去（後台不會被輸出）：

```bash
cd JenJenKnits && dotnet run --launch-profile http     # 另開一個終端機讓它一直跑
bash tools/deploy-pages.sh                              # 在 repo 根目錄執行：輸出到 site-export/ 並推到 gh-pages（需要 Node.js）
bash tools/deploy-pages.sh --dry-run                    # 預覽：只輸出並列出會通知 IndexNow 的網址，不推、不送
```

推上去之後會用 [IndexNow](https://www.indexnow.org/) 通知 Bing（也分享給 Yandex 等；Google 不支援）哪些網址新增、更新或刪除：和線上目前的版本比對 sitemap 裡的網址，頁尾版本與 CSS／JS 檔名指紋不算內容，沒有變動就不送；等 GitHub Pages 換成新版才送出。通知失敗不影響部署，會列出網址請你到 Bing Webmaster Tools 的「URL Submission」手動提交。

IndexNow 的金鑰在 `tools/indexnow-key.txt`，輸出時放在網站根目錄（`/{金鑰}.txt`）。金鑰本來就公開，只證明通知是網站擁有者送的，不是密碼；要換金鑰就改這個檔再部署。比對與通知的程式在 `tools/indexnow.mjs`，測試：`node --test tools/indexnow.test.mjs`。

網址由 `appsettings.json` 的 `Site:BaseUrl` 決定：社群分享預覽、canonical、sitemap 的網址，輸出時站內連結的子路徑，以及 GitHub Pages 自訂網域用的 `CNAME` 檔，都從這個設定來。網域 `jhcraftstudio.com` 在 Namecheap，DNS 指向 GitHub Pages（設定步驟見 `openspec/changes/archive/2026-10-16-use-custom-domain/design.md`）。

## 開工、收工

專案內附兩個 Claude Code skill（`.claude/skills/`），兩台電腦切換時使用：

- **開工**（`/start-work`）：同步另一台電腦的進度、檢查管理員帳號等環境、讀 `docs/status.md` 並建議今天的下一步
- **收工**（`/end-work`）：確認後台改的資料庫是真的變更（`tools/db-diff.mjs`）、跑測試、更新 `docs/status.md`、commit 並 push，需要時更新 GitHub Pages
