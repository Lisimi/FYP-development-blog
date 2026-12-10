# Bamboo Vanguard 博客開發計劃

建立日期：2026-11-17  
目前階段：S0–S4 已完成，進入日誌日常維護
交付位置：`G:/test/HKCT/Final Year Project/Project Showcase`  
技術方向：Astro、TypeScript、Markdown、GitHub Pages、Pages CMS。

## 目標與本次範圍

建立供三位組員維護、老師閱讀的英文開發日誌網站。先完成本地可瀏覽版本，遷移現有十月月報及實際模型圖片，待使用者確認效果後再安排遠端倉庫與正式發布。

- 首頁：項目介紹、熊貓模型、最新月報及工作方向。
- 開發日誌：日期、作者、分類、摘要及文章入口，支援查找文章。
- 月報詳情：完整 Markdown 正文、章節導覽、圖片與驗收狀態。
- 模型圖集：實際渲染圖及準確標示的版本與完成程度。
- 團隊：LI Shimin、Chau Chi Chung、Lam Man Ho；不推測未提供的個人貢獻。
- 協作：新增文章範本、維護說明、Pages CMS 欄位設定及本地 Git 階段提交。
- 部署：準備 GitHub Pages workflow 與專案子路徑支援；本次不發布。

## 內容與設計原則

1. 沿用現有十月月報的英文正文，不將較新的項目進度混入歷史月報。
2. 報告中的射擊／換彈整合、熊貓卷縮與真機驗證仍按原文標示待完成。
3. 模型渲染是 Blender 成果，不當作 Unity 遊戲截圖。
4. 將展示圖片複製到網站資產目錄，改為可部署的站內路徑，不引用本機磁碟。
5. 深綠、米白、襯線大標題與簡潔排版；桌面與手機均可閱讀。
6. 文章資料欄位由型別／schema 驗證；不使用 `any`。
7. 草稿不出現在正式文章列表及輸出頁面。來源說明與內部備註留在開發文件。

## 分階段計劃

| 階段 | 工作內容 | 完成標準 | 狀態 |
| --- | --- | --- | --- |
| S0 規劃與倉庫基線 | 檢查來源、建立計劃與忽略規則、確認本地倉庫 | 範圍和驗收條件可追蹤；建立規劃提交 | 已完成 |
| S1 Astro 與內容基線 | 安裝依賴、建立嚴格型別內容集合、遷移月報與模型圖、完成基本路由 | 型別檢查與建置成功；文章內容和圖片可載入 | 已完成 |
| S2 網站介面與本地驗收 | 首頁、日誌搜尋／分類、文章閱讀、圖集、團隊、手機排版 | 瀏覽器檢查導航、文章、互動、圖片和窄屏；保留本地預覽 | 已完成 |
| S3 協作與部署準備 | Pages CMS 設定、GitHub Pages workflow、維護指南、子路徑檢查 | 本地與專案子路徑均可建置；操作文件齊全；本地 Git 乾淨 | 已完成 |
| S4 使用者確認與上線 | 收集本地效果意見；其後確認遠端倉庫及發布安排 | 使用者確認後再接入遠端與 CMS 授權 | 已完成（使用者確認網站與組員 CMS 可用） |

## 每階段維護規則

- 每階段完成後，更新本檔的狀態、變更、驗證結果與未解決事項。
- 每階段建立一個本地 Git commit；將 commit 對應的階段寫入提交訊息，可用 `git log --oneline` 查閱。
- 修改設定前先說明影響；只提交該階段的網站變更，不提交產物、依賴目錄或本地服務日誌。
- 發現驗證失敗時先修復並更新紀錄；不得把檔案存在當作功能或部署成功。
- 本次 S0 至 S3 為本地預覽交付；S4 等待使用者確認效果，不自行建立遠端、推送或發布。

## 執行紀錄

### S0 規劃與倉庫基線

- 已確認目標目錄原為空目錄，使用者已初始化 Git；沿用現有 `master` 分支，不重新初始化。
- 已核對十月英文月報、來源說明與模型渲染路徑。
- 現有月報記錄程式 LI Shimin、模型 Chau Chi Chung；Lam Man Ho 僅列團隊成員，實際月報貢獻未補。
- 本機 Node 為 24.16.0。一般環境連接 npm 遇到 DNS 解析失敗，後續依賴透過核准網絡存取處理。
- 已建立本計劃及 `.gitignore`。下一步：Astro 與內容基線。

### S1 Astro 與內容基線

- 安裝 Astro 7.4.12、TypeScript 與 Astro Check，提交 lockfile 固定依賴。
- Astro 7 預設 Markdown 處理器已改變；採用官方 `@astrojs/markdown-remark` 的 `unified()` 設定，支援 Markdown 圖片／連結的專案子路徑處理。
- 建立內容 schema、草稿過濾、作者資料與首頁／日誌列表／文章路由。
- 原文保留完整九節，移除重複頁面標題，兩個本機圖片引用替換為 `/images/`；另匯入站立與屈肘圖，共四張原圖，未修改圖片內容。
- 月報月份為 2026-10；文章日期為原稿整理日 2026-11-10，避免虛構逐項完成日期。
- 驗證：`npm run check` 零錯誤、零警告；`npm run build` 成功產出三個靜態頁面。最初 Astro telemetry 寫入使用者目錄受限，以執行環境 `ASTRO_TELEMETRY_DISABLED=1` 解決。
- 下一步：正式版面、文章互動與瀏覽器驗收。

### S2 網站介面與本地驗收

- 完成首頁、日誌搜尋與分類／作者篩選、完整月報與章節目錄、四張模型圖集、三人團隊頁及 404 頁。
- 加入圖片放大對話框、Escape 關閉與焦點返回、手機選單、跳至內容、鍵盤焦點及減少動畫偏好。
- 驗證：Astro Check 零錯誤／警告／提示；六個靜態頁面建置成功。
- 瀏覽器實測：搜尋無結果、清除條件、LI Shimin／Lam Man Ho 作者篩選、文章顯示、圖片放大／Escape 均正常。
- 390 × 844 手機視窗下首頁、圖集、選單與月報正常；內容寬度 375px 等於可視寬度，四個寬表格在自身範圍內橫向捲動，文章圖片全部載入。
- 首頁預覽截圖保存在忽略目錄 `.local/preview-desktop.jpg`；本地服務為 `http://127.0.0.1:4321/`。
- 瀏覽器直接驅動橋接不可用，改用已提供的 CUA 瀏覽器檢查；初次沙箱服務無法連接，以核准的本機服務解決，未變更網絡安全設定。
- 下一步：CMS 欄位、手動部署 workflow、內容編輯指南及子路徑驗證。

### S3 協作與部署準備

- 新增 `.pages.yml`：Markdown 正文、作者多選、文章類別、日期、月報月份、封面和草稿；圖片寫入 `public/images`，內容使用 `/images`。
- CMS 可選月份留空時，內容 schema 正規化為未設定，非月報文章可正常建置。
- 新增手動觸發的 GitHub Pages workflow，使用 Node 24、鎖定依賴安裝、型別檢查和靜態建置；網站網址與子路徑由 Pages 設定輸出取得。
- 新增 README、本地維護指南、英文月報範本及資產來源；圖集仍由 `src/data/gallery.ts` 維護，CMS 本次預留範圍是日誌和圖片。
- 驗證：一般根路徑及 `/bamboo-vanguard/` 子路徑各成功建置六頁；HTML 解析核對每次 139 個內部連結、圖片／資產路徑與章節錨點，全部存在。
- 建立臨時草稿（空白月份）實際建置，確認其路由、標題和正文均未出現在輸出頁面；測試後移除測試文章。CMS 和 workflow YAML 可解析，草稿預設值、多選作者及僅手動觸發設定符合預期。
- `npm run check` 零錯誤／警告／提示；恢復一般本地建置。驗證腳本及截圖放在 `.local/`，不納入發布或 Git。
- 尚未驗證：GitHub Actions 遠端執行、Pages 正式網址、Pages CMS 登入／上傳／儲存。這些需要 S4 確定倉庫及授權後才接入，不能把配置完成視為上線成功。

### S4 上線與協作完成（2026-11-17）

- 使用者自行完成 GitHub 倉庫建立、推送、Pages 來源設定及 Pages CMS 授權。
- 遠端倉庫：`https://github.com/Lisimi/FYP-development-blog`；正式網站：`https://lisimi.github.io/FYP-development-blog/`。
- 使用者在提交 `b37903f` 加入 `master` push 觸發，提供的 Actions 截圖顯示部署成功，並確認正式網站可正常開啟。
- 使用者已邀請組員加入同一 Pages CMS 項目，確認可正常使用；依此記錄協作接入完成。本次未由代理逐項重測圖片上傳、草稿和發布流程。
- 本地透過 `git pull --ff-only` 同步自動部署配置，更新本計劃和 README，建立 S4 本地文件提交；遠端操作繼續由使用者執行。
- 日常流程：組員登入 CMS、編輯日誌、儲存至 `master`，由 Actions 建置部署；草稿保持 `draft: true`，正式文章設為 `false`。
- 後續本地開發前先同步 GitHub，避免覆蓋 CMS 更新。獨立圖集項目仍在 `src/data/gallery.ts` 維護。

### 組員操作文件（2026-11-17）

- 新增 `docs/PAGES_CMS_TEAM_GUIDE.md`，以繁體中文說明登入、新增日誌、實際英文欄位、封面與正文圖片、草稿保存、發布及修改已發布文章。
- 對照 `.pages.yml` 核對欄位、分類、作者、圖片格式及 Draft 預設行為；對照 Pages CMS 官方 rich-text、media、collaborators 文件，附來源連結。
- 說明公開倉庫草稿的可見性、已發布文章儲存後會部署，以及圖片上傳不自動更新獨立圖集。
- README 加入組員指南入口。完成 Markdown 相對連結與 diff 格式檢查；僅變更文件，未修改網站功能或部署配置，未重跑應用建置。
- 本階段建立本地 Git 提交，遠端推送由使用者執行。

### Pages CMS 配置相容性

- 依現行 Pages CMS 文件調整作者選項及文章列表排序格式。保留原有作者 ID，文章列表仍按日期由新到舊排列。
- 本地核對 YAML、作者 ID、排序及內容和媒體路徑。正式 CMS 驗證待同步 GitHub 後進行。

### Pando C 版網站展示（2026-12-10）

- 首頁採用 C 版持竹槍站姿，在版面中裁切原始姿勢渲染圖。圖集和首頁美術預覽沿用十一月月報的上色三視圖、四邊面線框圖及卷縮動畫 GIF。
- 圖集說明記錄了 Unity Editor 測試進度，並連到十一月月報的美術章節。十月月報沿用原有素材。
- `npm run check` 零錯誤、警告及提示。以 `/FYP-development-blog` 子路徑建置成功，共輸出八頁。瀏覽器已檢查首頁裁切、GIF 放大及十一月美術章節連結。
- 本階段提交本地 Git，遠端推送由使用者執行。

### 十一月月報補充玩法錄影

- 按中文審閱稿同步英文月報，補上形態切換、球形移動、資源點範圍、營地交戰及移動瞄準五段錄影。更新圖說與圖號，將具體測試日期改用階段描述。
- 五段 GIF 使用英文檔名，保留原始畫質和長度。獨立上傳包位於 `../reports/2026-11/november-report-cms/gameplay-gifs-to-upload/`，同層英文 Markdown 可用於 Pages CMS 正文。
- 核對 23 個圖號、素材路徑及 GitHub Pages 子路徑建置。遠端上傳由使用者執行。

### 整理 GitHub 上傳的玩法 GIF

- 同步 Pages CMS 發布版本。比對 Git 物件後，保留 `public/images/` 中三個內容相同的副本，並補齊只有根目錄版本的球形移動 GIF。移除根目錄的四個 GIF，保留 CMS 正文。

## 來源

- 十月正文：`../reports/2026-10/October_2026_Progress_Report_EN.md`
- 來源與發布準備說明：`../reports/2026-10/Report_Preparation_Notes.md`
- 模型原圖：`../class_assets/demo_art/03_角色/CHR-01_Pando/previews/`
- [Astro Content Collections](https://docs.astro.build/en/guides/content-collections/)
- [Astro GitHub Pages](https://docs.astro.build/en/guides/deploy/github/)
- [Pages CMS Configuration](https://pagescms.org/docs/configuration/)
