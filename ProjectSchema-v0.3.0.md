# ProjectSchema v0.3.0 - Project Audit 與整改規則

## 版本摘要

`v0.3.0` 由 `v0.2` 升版而來，主要新增 Firmware 產品工作區（Product Workspace Profile）、`product-root`／`firmware-repository-root` 邊界、Git 外 Vendor Resources 工作集、原始包備存與 GitHub／CI 依賴定位規則。

本版延續 `v0.2` 的 governance repository 收納邊界、Project feedback、Project intake、source evidence／canonical／artifact 分流及 `PROJECT-FILE.md` 規則。新增內容允許 Product Root 作為人員可瀏覽的產品生命週期工作區，而 Firmware source 維持獨立 Git repository；日常使用的 SDK、工具與 datasheet 可置於同層 `vendor-resources/`，但不得混入 Firmware Git。

## 1. 文件定位

`ProjectSchema-v0.3.0.md` 是所有專案進行 audit、整理與整改時的通用規則。任何專案在進行目錄重整、Git 清理、release 整理、文件歸檔、敏感資料隔離或 generated artifacts 清除前，都應先依照本規則完成盤點、分級、確認與執行。

本文件不是單一專案報告，而是整改流程的標準。每個被 audit 的專案應另行產出自己的 `Audit-Report.md` 或等效報告，並以本規則判定問題等級與整改順序。

## 2. ProjectSchema 工作目錄注意事項

`ProjectSchema` 專案只保存整改規則、流程文件、audit 報告、整改計畫、決策清單與執行紀錄等治理文件。除整改中的暫存報告與清單外，不得存放任何被整改專案的實際資產。

不得放入 `ProjectSchema` 的內容包含：

1. 被整改專案的工具程式、測試程式、driver、installer、executable、DLL。
2. 被整改專案的 release package、壓縮備份、firmware binary、artifact。
3. 被整改專案的客戶文件、vendor SDK、外部資料、量產或維修工具。
4. 被整改專案的 log、runtime cache、WebView profile、build output。
5. 任何為了整理方便而暫時搬出的專案檔案本體。

若整改需要保存工具、壓縮備份或 artifact，應放在被整改專案自己的 artifact 區、指定的外部儲存位置，或由 Project Owner 指定的專案歸屬位置。`ProjectSchema` 只記錄其路徑、版本、checksum、用途與處理決策。

### 2.1 ProjectSchema 可保存的治理資料

`ProjectSchema` 可以保存下列資料，前提是內容本身不包含被整改專案的 artifact 或受限制原始資料：

1. 通用治理規範與流程文件。
2. 專案採用版本、驗證狀態與相容性登記。
3. Project feedback、修訂建議、決策紀錄。
4. Case study、audit 摘要、整改計畫、執行紀錄。
5. 可複用的 intake、audit、feedback、case study 範本。

Case study 是治理紀錄，不是專案資料鏡像。若 case study 需要引用專案 artifact，應只記錄 artifact 在原專案或外部 storage 的位置、版本、checksum、用途與決策，不得複製 artifact 本體到 `ProjectSchema`。

### 2.2 Project feedback 規則

各專案整改過程中發現的可泛化問題，應回饋到 `ProjectSchema`，而不是只留在單一專案。

回饋至少應描述：

1. 問題發生的專案與日期。
2. 觸發問題的目錄、文件分類、Git 邊界或 artifact 管理情境。
3. 問題是否能形成跨專案規則。
4. 建議新增、修改或廢止的 ProjectSchema 條文。
5. 可能受影響的既有專案。

回饋狀態應區分為 `proposed`、`accepted`、`rejected` 或 `superseded`。被接受的回饋應進入下一版 ProjectSchema 或目前版本的明確補充條文。

## 3. 核心原則

1. 先盤點，再整改。
2. 先備份，再搬移或刪除。
3. 先定義 Git 邊界，再整理實體目錄。
4. 先處理安全與資料外洩風險，再處理美觀與命名問題。
5. 不把 runtime cache、build output、log、個人 IDE 狀態、私鑰、暫存檔視為專案資產。
6. Repository 應保存可維護的原始碼、核心文件、建置腳本、版本索引與可重建資訊。
7. Binary release、第三方工具、vendor SDK、歷史封包應用 artifact storage 管理，不應無限制混入 source tree。
8. 每個整改動作都應可追溯、可回復、可驗證。
9. 正式 audit 前必須先確認真實專案根目錄，避免在錯誤 workspace、空目錄或同名替身上執行整改。
10. 原始收到資料、source evidence、working copy、canonical 文件與 artifact 必須先分清楚，再決定是否進 Git。
11. 每個專案應提供 `PROJECT-FILE.md` 作為人員可直接使用的常用檔案索引，避免文件依規範分散歸檔後失去可找性。
12. Firmware 專案必須分別辨識產品工作區根目錄與 Firmware Git repository 根目錄；兩者不得因名稱相近而混為同一治理邊界。
13. 日常使用的 Vendor SDK、工具、datasheet 與模組文件可以保留在 Product Root 的 Git 外工作集，但必須有版本、來源、checksum 與依賴紀錄。
14. 原始 Vendor package 可移至備存媒體釋放作業空間；移除工作區副本前必須在目的端重新驗證 SHA-256 並保留可取回索引。

## 4. 高層次組織重構原則

當專案已完成 P0 到 P2 的基本清理，且短期沒有急迫功能開發壓力時，可以進入高層次組織重構。此階段的目的不是單純美化目錄，而是讓專案成為可交接、可審查、可重建、可複製為其他專案樣板的產品專案。

高層次重構必須回答五個問題：

1. 這個專案是什麼？
2. 可維護 source 在哪裡？
3. 交付物與 artifact 在哪裡？
4. 如何重建、測試、release 與交付？
5. 哪些內容是歷史資料，哪些內容是目前工作入口？

### 4.1 Root 是入口，不是倉庫

Root 目錄應保留最小、穩定、可預測的入口資訊。一般只應保留：

1. `README.md`、`.gitignore`、license 或必要 manifest。
2. `PROJECT-FILE.md`，作為常用文件、工具說明、datasheet、manual、封存包與重要入口的索引。
3. 主要 source 入口，例如 `src/`、`firmware/`、`include/`。
4. 正式文件入口，例如 `docs/`。
5. 可重複執行的腳本入口，例如 `scripts/`。
6. 工具 source，例如 `tools-src/`。
7. artifact index，例如 `artifacts-index/`。

Root 不應長期承擔 artifact storage、vendor download cache、工具 binary 工作區、草稿筆記、客戶文件散落目錄等角色。若因歷史或交付需要暫時保留，必須在 README 或 index 中標註為 legacy / transition placement。

### 4.2 可建置性高於目錄美觀

任何會影響 build、release、subtree、CI、Keil/uVision、vendor SDK、relative include path、內部發布腳本的搬移，都不得只因目錄比較漂亮就直接執行。

對 firmware、embedded、hardware-bound 專案尤其適用：

1. Active firmware source root 未經驗證不得搬移或改名。
2. 如需搬移，必須先由 Project Owner 或負責工程師驗證 build、release packaging、debug/download、subtree publish 等流程。
3. 未驗證前，優先補 README、build note、architecture note，而不是改 source path。
4. 若搬移後無法建立乾淨驗證流程，應保留原路徑並以文件解釋 legacy 命名。

### 4.3 Source 是核心，artifact 是可追溯資產

Source 應清楚、可 review、可 build。Artifact 應可取得、可驗證、可追溯，但不應干擾 source tree。

判斷準則：

1. 可修改、可維護、可 review 的內容進 Git。
2. 可重建或外部提供的 binary/package 進 artifact 管理。
3. Artifact 不靠「放在 root 看得到」來保存，而靠 index、checksum、保存位置、用途、責任歸屬保存。
4. 若 artifact 仍需留在專案 working tree，建議集中在 `local-artifacts/` 或等效的 ignored artifact cache。

### 4.4 文件要有層級

文件整改不是把 Markdown 集中在一起，而是建立知識層級。

建議分工：

1. `README.md`：第一次進專案的人要看的入口。
2. `PROJECT-FILE.md`：人員常用檔案入口索引，提供檔名、用途與專案內可點擊相對連結。
3. `docs/index.md`：所有文件的導覽。
4. `docs/product/`：使用者可見需求、使用情境、功能行為與產品契約。
5. `docs/architecture/`：跨模組設計、狀態機、系統邊界與架構決策。
6. `docs/hardware/`：PCBA、pin definition、wiring、power、electrical truth。
7. `docs/protocol/`：wire contract、command、frame、descriptor、相容性規則。
8. `docs/verification/`：可重複驗證程序、acceptance criteria、regression pattern。
9. `docs/project/`：交付、移轉、決策、時程、治理與專案管理紀錄。
10. `docs/engineering-notes/`：工程研究、歷史調查、debug、一次性分析。
11. `docs/source/`：原始收到資料與 source evidence 的登記或受控副本。
12. `docs/customer/`：若專案需要保留客戶相關 canonical 文件，可作為 `docs/source/customer/` 或 `docs/product/` 的補充分區。
13. `docs/manuals/`：本專案產出的正式手冊。
14. `docs/outgoing-reports/`：正式發出報告，需和收到的客戶/供應商文件區隔。
15. `artifacts-index/`：artifact inventory，不取代文件內容。

文件分類應依「文件負責維護的契約」判斷，而不是依檔名、來源部門或模糊的 `product`、`external`、`document` 等目錄名判斷。例如 pin definition 應屬於 hardware truth；feature behavior 才屬於 product contract；測試步驟與 acceptance criteria 應屬於 verification。

### 4.4.1 PROJECT-FILE.md 常用檔案索引

`PROJECT-FILE.md` 是人員可直接使用的檔案索引，用於補足文件按 ProjectSchema 歸檔後「知道有檔案但忘記位置」的問題。它不是完整檔案清單，也不取代 `docs/index.md`、`artifacts-index/` 或 source tree。

`PROJECT-FILE.md` 最低欄位應包含：

1. 檔名或入口名稱。
2. 內容標題或一句話用途。
3. 專案內可點擊的相對連結。

必要時可補充來源、版本、日期、狀態、checksum 或保管位置。

`PROJECT-FILE.md` 應優先索引：

1. 規格書、datasheet、application note。
2. 使用手冊、開發板文件、pinout、schematic/PCB 說明。
3. 工具說明、量產/測試/下載工具入口。
4. 重要封存包、原始交付壓縮檔、artifact index。
5. 常用報告、正式輸出文件、交接入口。

`PROJECT-FILE.md` 不需要機械式列出所有 source code、header、build output 或 generated files。文件完成歸檔、改名、移出 Git 或改由 artifact 管理後，必須同步更新 `PROJECT-FILE.md`。

### 4.5 命名要穩定、可預測、可 script

新增路徑建議採用 lower-kebab-case。歷史路徑若短期不能搬，應標註為 legacy。命名取捨順序如下：

1. 清楚表達用途。
2. 避免空白。
3. 避免大小寫混用。
4. 避免 vendor、project、tool、artifact 類型混在同一層。
5. 不為了命名一致性破壞 build 或外部流程。

### 4.6 每一步都要可回復、可驗收

高層次重構必須分階段。每階段應具備：

1. 明確目的。
2. 明確搬移/新增/刪除清單。
3. 獨立 commit。
4. 驗收指令。
5. rollback 邊界。
6. Project Owner 決策紀錄。

每階段至少檢查：

1. `git status --short`
2. `git status --short --ignored`
3. `git diff --check`
4. `git ls-files -ci --exclude-standard`
5. Markdown 相對連結。
6. artifact index path 與 checksum 抽查。
7. 常見敏感字串，例如 password、token、secret、private key、pfx、pem、key。

### 4.7 ProjectSchema 不作為 artifact storage

`ProjectSchema` 只保存規則、診斷、計畫、決策與紀錄。即使進行高層次重構，也不得把被整改專案的工具、文件、release package、vendor downloads、firmware archive 或 artifact 本體放入 `ProjectSchema`。

### 4.8 Product Root 與 Firmware Repository Root

Firmware 產品可使用兩層根目錄：

1. `product-root`：供人員瀏覽與跨角色協作的產品工作區，承載管理、需求、硬體、Vendor Resources、驗證與 release 入口。
2. `firmware-repository-root`：Firmware Git repository，承載可維護 source、建置腳本、必要文件、依賴 manifest 與測試程式。

`firmware-repository-root` 可以是 `product-root` 的子目錄。GitHub 只管理 Firmware repository，不要求 Product Root 本身成為 Git repository。若 Product Root 另有治理 repository，Firmware repository 可採獨立 repository 或 submodule，但不得因此把 Vendor Resources payload 納入 Git。

Firmware repository 不得將 `../vendor-resources/` 等父目錄實體路徑寫死為唯一建置方式。應使用邏輯資源 ID、版本、SHA-256、dependency manifest，以及可由本機或 CI 設定的 `VENDOR_RESOURCES_ROOT` 或等效設定定位依賴。個人電腦的絕對路徑不得提交至 Git。

## 5. Audit 必須輸出的內容

每次 audit 至少應產出下列資訊：

1. Product Root、repository root 與 audit 日期；若兩個 root 相同應明示。
2. 目錄樹，必要時可省略 `.git`、`node_modules`、大型 cache 內部細節，但需明確標註。
3. 檔案總數、目錄總數、總容量。
4. 各副檔名統計。
5. 各類型檔案統計，例如 source、document、binary、archive、generated artifact、runtime data。
6. Top-level directory 的檔案數與容量。
7. 最大檔案清單。
8. 重複檔案清單，建議使用 hash 比對。
9. Git 狀態：tracked、untracked、ignored、tracked-but-ignored。
10. 可能過期、重複、無用途或 generated 的檔案。
11. 可能敏感資料。
12. 目前目錄存在的問題。
13. 依重要性排序的整改建議。
14. 待 Project Owner 確認事項。
15. 建議整改後的目標目錄結構。
16. `PROJECT-FILE.md` 是否存在、是否索引常用文件與 artifact 入口、相對連結是否有效。
17. Vendor Resources 工作集、dependency manifest、備存索引及 Git／CI 邊界是否一致。

## 6. 嚴禁直接執行的行為

在 Project Owner 尚未確認前，不得直接執行下列動作：

1. 刪除檔案或目錄。
2. 改寫 Git history。
3. 執行 `git reset --hard`、強制 checkout、強制 clean。
4. 移除 release package、firmware binary、測試工具或 vendor SDK 的唯一副本。
5. 移除可能仍具法律、量產、維修或客訴追蹤價值的歷史資料。
6. 將敏感資料推送到遠端 repository。
7. 將大型 binary、cache、log 直接加入 Git 追蹤。

若必須進行刪除或不可逆操作，應先完成備份、列出清單、取得 Project Owner 明確同意，並保留執行紀錄。

## 7. 問題分級規則

### P0：立即阻止風險擴大

P0 是最高優先級。只要涉及安全、外洩、私密資料、不可回復風險，就應先處理。

常見 P0 項目：

1. `.pfx`、private key、token、password、credential、license key。
2. Browser profile、WebView2 profile、Login Data、Cookies、History、Local Storage。
3. 包含使用者個資、客戶資料、內部機密的 log 或資料檔。
4. 已被推送到遠端的敏感檔案。
5. 可能影響量產或客戶交付的唯一 release 資料未備份。

P0 整改規則：

1. 先隔離與標記，不急著刪除。
2. 確認是否已進入 Git history 或遠端。
3. 若 credential 已外流，需輪替或作廢。
4. 新增 ignore 規則，阻止同類資料再次進入 repository。
5. 建立 incident note，記錄發現位置、風險、處理方式與後續責任人。

### P1：建立版本控管邊界

P1 是 repository 可維護性的核心。若 Git 追蹤邊界不清，後續任何整理都容易反覆失控。

常見 P1 項目：

1. `.gitignore` 已忽略但仍被 Git 追蹤的檔案。
2. 大量 untracked 或 ignored 檔案長期堆在專案目錄。
3. source code、release binary、cache、log、vendor package 混放。
4. build output 被提交到 Git。
5. 個人 IDE 狀態或機器路徑被提交。

P1 整改規則：

1. 定義哪些檔案應被 Git 追蹤。
2. 定義哪些檔案只應存在本機 workspace。
3. 定義哪些檔案應移到 artifact storage。
4. 對不該追蹤但已追蹤的檔案，優先使用 `git rm --cached`，避免直接刪本機資料。
5. 補強 `.gitignore`，但要理解 `.gitignore` 不會自動停止追蹤既有檔案。

### P2：整理 release、package 與工具交付物

P2 目標是讓 release 可追溯、可下載、可驗證，而不是在 repository 內複製多份。

常見 P2 項目：

1. 多版 release folder 與 `.zip`、`.7z`、`.rar` 同時存在。
2. 壓縮包與解壓後目錄並存。
3. 測試工具 executable 與 source code 混放。
4. release 命名混亂，例如 `final`、`new`、`test`、`update`、`copy`、`(1)`、`(2)`。
5. 不知道哪個版本是 canonical release。

P2 整改規則：

1. 每個 release 必須有版本號、日期、內容說明、checksum、來源或 artifact 路徑。
2. 每個版本只保留一種 canonical 交付型態。
3. 歷史 release 應移到 artifact storage 或封存區。
4. Git 中只保留 release index、release note、checksum 與取得方式。
5. 命名應使用一致格式，例如 `product-vX.Y.Z` 或 `product-YYYYMMDD-vX.Y.Z`。
6. Release package password、解壓密碼、下載 credential 不應以明文寫入公開或可能推送遠端的 repository；release index 可記錄「credential stored in release email / artifact system」等取得方式。

### P3：整理 source tree 與 generated artifacts

P3 目標是讓 source tree 可乾淨 checkout、可重建、可 review。

常見 P3 項目：

1. `obj/`、`build/`、`dist/`、`out/`、`Debug/`、`Release/` build output。
2. `.o`、`.d`、`.crf`、`.axf`、`.map`、`.lnp`、`.dep`、`.pdb`、build log。
3. firmware `.hex`、`.bin` 混在 source build output 中。
4. IDE user state，例如 `.uvguix.*`、`.user`、`.suo`、`.vcxproj.user`。
5. temporary file、backup file、cache file。

P3 整改規則：

1. Generated artifacts 原則上不進 Git。
2. 若 binary 是正式交付物，應移到 release artifact 流程，而不是保留在 build output 目錄。
3. 保留可重建 generated output 的 script、project file、toolchain version 說明。
4. IDE project file 可保留；個人 user state 應排除。
5. 清理後必須驗證 clean checkout 可建置或至少可依文件取得必要工具。

### P4：整理文件、log 與知識庫

P4 目標是讓新人能理解專案，讓文件有 canonical 入口。

常見 P4 項目：

1. 文件分散於 root、notebook、document、external、release folder。
2. 同一份 PDF、Word、PowerPoint 有多個 copy。
3. 檔名含 `(1)`、`copy`、`new`、`old`、`final-final`。
4. 測試 log、校正 log、一次性 CSV 長期堆在 repository。
5. README 未指向實際使用的文件。
6. 缺少 `PROJECT-FILE.md`，或常用 datasheet、manual、工具說明、重要封存包沒有索引。
7. `PROJECT-FILE.md` 連結失效、仍指向 Temp/下載目錄/專案根目錄散落檔案，或未隨歸檔同步更新。

P4 整改規則：

1. 建立 `docs/index.md` 作為文件入口。
2. 建立或更新 `PROJECT-FILE.md` 作為常用檔案索引。
3. 文件依主題分類，例如 hardware、firmware、calibration、manufacturing、test-tools、vendor。
4. 重複文件只保留 canonical copy，其餘移到 archive 或刪除前先備份。
5. log 若是證據，整理成報告；若只是 runtime output，移出 Git。
6. README 應簡潔說明專案用途、建置方式、release 取得方式與文件入口。
7. 整改後應檢查 README、`PROJECT-FILE.md` 與 Markdown 文件中的相對連結，確保不再指向已移除、改名或改分類的 artifact。
8. 同 hash 文件仍需確認角色：若一份是 canonical 文件，另一份是工具包或客戶交付包的隨附文件，不得只因內容相同就直接刪除，應先決定正本與隨附副本策略。

## 8. Repository 保留與排除準則

### 建議保留在 Git

1. Source code。
2. Header、interface、schema、configuration source。
3. Build script、release script、automation script。
4. 小型且必要的 project file。
5. README、`PROJECT-FILE.md`、architecture、design note、operation guide。
6. Release history、checksum list、artifact index。
7. 必要且可審查的小型 sample data。
8. Third-party dependency 的版本與來源說明。
9. 自製工具程式的 source code、Makefile、script 與必要說明文件。

### Root 目錄與 scripts 規則

專案 root 應保留最小入口資訊，例如 `README.md`、`PROJECT-FILE.md`、主要設定檔、授權文件與必要的 project manifest。純指令型 helper，例如 git remote/subtree 操作、release packing helper、build helper、檢查腳本，應放在 `scripts/`，並由 README、`PROJECT-FILE.md` 或 docs index 指向；避免將一次性批次檔長期散落在 root。

`PROJECT-FILE.md` 可保留於 root，因為它是人員入口索引而非文件本體；索引應使用專案內相對連結，不應指向使用者下載目錄、Temp 或個人機器專屬路徑。

### 原則上不保留在 Git

1. Build output。
2. Runtime cache。
3. Browser/WebView profile。
4. Log 與一次性測試輸出。
5. 壓縮包與解壓後 folder 的重複副本。
6. 大型 binary installer 或 executable。
7. Vendor SDK 原始下載包與完整展開目錄的重複副本。
8. Credential、private key、certificate private key。
9. 個人 IDE 狀態與機器專屬設定。
10. 自製工具程式編譯後產生的 `.exe`、`.dll`、runtime package；這些應由工具所屬專案的 artifact 區或外部儲存位置管理。
11. 長期留在 `Temp`、下載目錄、桌面暫存區或專案 root 的未歸檔文件。

### 自製工具程式規則

自製工具程式屬於其原專案資產，不屬於 `ProjectSchema`。整改時應保留可維護的 source/script，並將編譯後 binary、DLL、壓縮封包、工具 release 視為 artifact 管理。

若工具仍需維護，建議採用下列分流：

1. `tools-src/`：保存工具 source code、Makefile、build script、README。
2. `artifacts-index/`：保存工具 binary 或 release package 的版本、用途、checksum、保存位置。
3. 外部 artifact storage 或專案指定工具區：保存 `.exe`、`.dll`、`.zip`、`.7z` 等工具交付物。

`tools-src/` 應再依 ownership 分層，避免自製工具 source 與外部/upstream source 混放：

1. `tools-src/self-made/`：專案自製、由本專案或內部團隊維護的工具 source、Makefile、script 與 README。
2. `tools-src/external/`：外部提供、upstream fork、vendor-adjacent 或第三方工具 source snapshot；應保留 license、origin、local modification note。
3. `tools-src/README.md` 應列出 ownership 分層與 artifact 邊界。
4. 分層後應同步更新 `artifacts-index/tools.md` 與文件索引，避免 artifact path、source path 與 build note 互相混淆。
5. 即使 external source 保留在 Git，外部工具 binary、DLL、package、下載包仍不得放入 `tools-src/`，應由 artifact storage 或 ignored artifact 區管理。

## 9. Artifact 管理規則

任何不適合放入 Git、但仍有保存價值的檔案，應納入 artifact 管理。

Artifact 至少應記錄：

1. 檔名。
2. 版本。
3. 日期。
4. 用途。
5. 來源。
6. SHA-256 checksum。
7. 保存位置。
8. 責任人。
9. 是否為正式交付物。
10. 是否可公開或只能內部使用。

建議建立下列索引：

```text
artifacts-index/
|-- releases.md
|-- vendor-tools.md
|-- test-tools.md
|-- firmware-binaries.md
`-- checksums.md
```

若專案不使用 Git LFS 或 release storage，至少應在 README 或 `artifacts-index/` 中清楚描述外部檔案位置。

### 9.1 原始壓縮檔與解壓內容

廠商、客戶或外部來源交付若同時包含原始壓縮檔與解壓內容，應分別管理其角色：

1. 原始壓縮檔應優先視為 source evidence 或 artifact，保存於備存硬碟、artifact storage 或 Project Owner 指定位置，以供來源追溯、checksum 驗證、交付完整性比對與未來重新解壓。
2. Product Root 不需要長期保留原始壓縮包副本。移至備存媒體後，至少應記錄原始檔名、SHA-256、穩定的備存媒體識別及相對路徑；版本、來源、日期、大小與再散布限制在可取得時一併記錄。
3. 解出的文件不應長期留在 Temp、下載目錄、專案 root 或 vendor dump 目錄；應依文件類型歸入 `docs/source/`、`docs/hardware/`、`docs/manuals/`、`docs/verification/` 等位置。
4. 常用的解出文件應加入 `PROJECT-FILE.md`；已移至備存媒體的原始包應由 `vendor-resources-index.md` 或 `artifacts-index/` 提供取回入口。
5. 工作區內的原始包只有在目的端重新計算 SHA-256 並與來源一致、索引已完成且展開工作集可用後，才可移除以釋放空間。

## 10. 建議目標目錄結構

一般專案可參考下列結構，並依語言、平台或產品型態調整：

```text
project-root/
|-- README.md
|-- PROJECT-FILE.md
|-- docs/
|   |-- index.md
|   |-- architecture/
|   |-- hardware/
|   |-- product/
|   |-- protocol/
|   |-- verification/
|   |-- project/
|   |-- engineering-notes/
|   |-- source/
|   |   |-- correspondence/
|   |   |-- customer/
|   |   |-- vendor/
|   |   `-- hardware/
|   |-- firmware/
|   |-- software/
|   |-- manufacturing/
|   |-- calibration/
|   `-- test-tools/
|-- src/
|-- include/
|-- firmware/
|-- scripts/
|-- tools-src/
|-- tests/
|-- third_party/
|   `-- README.md
|-- artifacts-index/
|   |-- releases.md
|   |-- vendor-tools.md
|   `-- checksums.md
`-- .gitignore
```

原則：

1. `src/`、`firmware/`、`include/` 放可維護原始碼。
2. `PROJECT-FILE.md` 放常用檔案入口索引，不放文件本體。
3. `docs/` 放 canonical 文件。
4. `scripts/` 放可重複執行的建置、檢查、release script。
5. `tools-src/` 放工具原始碼，不放大型工具 binary。
6. `third_party/` 放必要 vendor source 或版本說明，不放無限制下載包。
7. `artifacts-index/` 放外部 artifact 索引，不放 artifact 本體，除非專案明確採用 Git LFS。
8. `docs/source/` 用於標記與管理 source evidence，不應和專案自行整理後的 canonical 文件混在一起。
9. `docs/source/correspondence/` 放 email、會議紀錄、客戶往返資料的登記或受控副本。
10. `docs/source/customer/` 放客戶提供原始文件的登記或受控副本。
11. `docs/source/vendor/<vendor>/<part>/` 放供應商提供原始資料、datasheet、EVB 文件或 SDK 來源說明。
12. `docs/source/hardware/<board>/` 放硬體板件相關來源證據、原始 pin/wiring/EVB 資料。

### 10.1 Firmware Product Workspace Profile

Firmware 產品若需要經常取用 SoC SDK、燒錄工具、IC／模組 datasheet 與 Vendor 文件，建議採用下列上層工作區：

```text
<project>-product-root/
|-- README.md
|-- PROJECT-FILE.md
|-- 01-management/
|-- 02-requirements/
|-- 03-hardware/
|-- 04-vendor-resources/       # Git 外日常工作集
|-- 05-firmware/               # 獨立 Firmware Git repository
|-- 06-verification/
`-- 07-releases/
```

目錄皆依實際需求建立；沒有 BOM、法規、硬體 source 或其他資料時，不建立對應空目錄。Product Root 的編號目錄用於固定人員瀏覽順序，不要求 Firmware repository 內部採用編號。

`04-vendor-resources/` 建議依下列責任分類：

```text
04-vendor-resources/
|-- vendor-resources-index.md
|-- soc/<vendor>/<soc>/
|   |-- sdk/
|   |-- tools/
|   |-- datasheets/
|   |-- reference-manuals/
|   `-- application-notes/
|-- ic/<vendor>/<part-number>/
`-- modules/<vendor>/<module-name>/
```

規則如下：

1. `04-vendor-resources/` 與 `05-firmware/` 同層，不得位於 Firmware Git repository 內。
2. 工作集只保留日常需要的展開 SDK、可攜工具、current datasheet、reference manual 與模組文件。
3. 原始 ZIP、7z、installer 與 historical package 移至備存媒體；Product Root 只保留索引與已驗證的日常工作集。
4. 廠商原始展開內容不得直接修改。需要專案維護的修改應進 Firmware repository 的 `third-party/`、patch 或 wrapper，並保留來源版本。
5. Current 與 historical datasheet 必須可區分；被取代版本可移至備存媒體，但索引應指出替代關係。
6. Vendor license、redistribution、機密性與帳號限制必須遵守；不得因方便取用而把受限 payload 推送到 GitHub。

Firmware repository 應保存 `dependencies/vendor-resources.yaml`、`dependencies/vendor-resources.md` 或等效 manifest，至少記錄資源 ID、版本、原始包檔名、SHA-256、用途及在 `VENDOR_RESOURCES_ROOT` 下的邏輯相對位置。實際磁碟代號、使用者名稱或個人絕對路徑只存在本機 ignored 設定。

GitHub Actions 若需要 Vendor Resources，應採 self-hosted runner、內部 artifact storage 或經授權的 private package source 取得依賴，並在建置前驗證 SHA-256。GitHub Actions cache 不是永久備存位置，不得作為原始包唯一副本。

### 10.2 Source evidence 與 canonical 文件

收到的外部資料不應直接等同於專案 canonical 文件。正式整理前應先判斷其角色：

1. `source evidence`：原始收到資料，用於追溯來源，不一定適合直接作為專案文件。
2. `working copy`：整理中的中間版本。
3. `canonical`：專案採用並維護的正式文件。
4. `superseded`：已被新版本取代，但仍需追溯。
5. `artifact`：不適合進 Git，應由 artifact 管理保存。

每個 source evidence 至少應記錄：

1. 原始路徑與目前路徑。
2. 檔案類型。
3. 來源、owner、版本或日期。
4. SHA-256 checksum。
5. 可讀性狀態：`readable`、`partial`、`protected`、`corrupt`、`unsupported`。
6. 機密性與再散布限制。
7. Git eligibility。
8. canonical role。
9. archive relationship，例如 zip 與展開目錄、email 與附件、供應商包與局部引用文件。

## 11. 標準整改流程

### 第零階段：Project intake

正式 audit 或整改前，必須先完成 Project intake。此階段的目的是確認「正在整理的是正確專案」，並建立來源資料邊界。

1. 分別確認絕對 `product-root` 與 `firmware-repository-root`；若兩者相同，也應明確記錄。
2. 確認所選路徑不是空目錄、錯誤 workspace、暫存目錄或同名替身。
3. 記錄 Firmware Git repository 狀態與遠端狀態，確認 Product Root 是否另有版本控制。
4. 先盤點收到的文件、壓縮包、email、vendor SDK、客戶資料與展開目錄。
5. 區分 source evidence、working copy、canonical 文件、superseded 文件與 artifact。
6. 記錄可讀性、機密性、再散布限制與 Git eligibility。
7. 盤點常用 datasheet、manual、開發板文件、SDK、燒錄／偵錯工具與重要封存包，建立或準備更新 `PROJECT-FILE.md`。
8. 若採 Product Workspace Profile，確認 `vendor-resources/` 位於 Firmware Git 外，並建立備存與 dependency manifest 規劃。
9. 無法確認唯一副本、真實根目錄、機密邊界或 canonical role 時，停止整改並請 Project Owner 判斷。

### 第一階段：凍結與備份

1. 暫停新增 binary、package、cache、log 到 repository。
2. 建立完整備份。
3. 匯出 tracked、untracked、ignored、tracked-but-ignored 清單。
4. 匯出大型檔案與重複檔案清單。
5. 確認遠端 repository 狀態。

### 第二階段：分類與決策

1. 將問題依 P0 到 P4 分級。
2. 找出 canonical release 與 canonical 文件。
3. 找出必須長期保存的歷史資料。
4. 找出可重建、可丟棄、可移出 Git 的 generated artifacts。
5. 列出待 Project Owner 確認事項。

### 第三階段：修正 Git 邊界

1. 更新 `.gitignore`。
2. 使用 `git rm --cached` 移除不該追蹤的檔案。
3. 不直接刪除本機副本，除非已確認備份與責任歸屬。
4. 確認 `git status` 變乾淨且合理。

### 第四階段：實體目錄重整

1. 將 release package 移到 artifact storage。
2. 將工具 binary 移到 artifact storage 或本機工具區。
3. 將 vendor SDK 轉為 third-party index 或受控 vendor source。
4. 將文件集中到 `docs/`。
5. 將 log 與一次性測試資料移出 repository 或整理為報告。

### 第五階段：驗證

1. 從乾淨 checkout 驗證專案可讀、可建置或可依文件復原環境。
2. 驗證 release artifact 可取得且 checksum 正確。
3. 驗證必要工具可取得。
4. 驗證 README 與 docs index 能引導新人。
5. 驗證 `PROJECT-FILE.md` 的相對連結可用，且常用文件與重要 artifact 入口已更新。
6. 驗證 Vendor Resources manifest 可解析所需版本，原始包的備存位置與 SHA-256 可核對。
7. 若有 CI，驗證 CI 不依賴個人絕對路徑，且能從核准來源取得或掛載 Vendor Resources。
8. 重新執行 audit，確認檔案數、容量、重複檔案與 Git 狀態改善。

## 12. Project Owner 必須確認的事項

整改前至少確認：

1. 目前正式版本是什麼？
2. 哪些 release 必須保存？保存多久？
3. 哪些工具是量產、維修、測試必要工具？
4. Vendor SDK 是否要完整保存？保存位置在哪？
5. 是否存在敏感資料？是否曾推送遠端？
6. Artifact storage 使用哪個位置或系統？
7. Clean checkout 是否必須能直接 build？還是允許依文件下載工具後 build？
8. 哪些文件是 canonical 文件？
9. 哪些歷史資料有法務、客戶、維修或量產追溯需求？
10. 哪些檔案應列入 `PROJECT-FILE.md` 作為人員常用入口？
11. 誰負責核准刪除、移動與 release 策略？
12. Product Root 與 Firmware repository root 是否相同？若不同，各自的 owner、備份與版本控制方式是什麼？
13. 哪些 Vendor Resources 必須留在日常工作集，哪些原始包與歷史版本應移至備存媒體？
14. GitHub Actions 或其他 CI 如何取得 Vendor Resources，誰負責維護 runner／storage 與權限？

## 13. 整改完成標準

一個專案完成整改後，應符合下列條件：

1. `git status` 沒有不明大量 untracked / ignored 雜訊。
2. `.gitignore` 與實際追蹤狀態一致。
3. Source tree 不含明顯 build output、runtime cache、browser profile。
4. 敏感資料已移除、隔離或輪替。
5. Release 與 artifact 有索引、版本、checksum 與保存位置。
6. 文件有入口，README 指向正確位置。
7. `PROJECT-FILE.md` 存在，且索引常用文件、工具說明、datasheet、manual、重要封存包或 artifact 入口。
8. README、docs index、`PROJECT-FILE.md` 的相對連結有效。
9. 重複檔案已被移除、合併或標註原因。
10. 新人可根據 README/docs/`PROJECT-FILE.md` 取得工具、建置、測試或找到 release。
11. Project Owner 已確認保留與移除策略。
12. 已重新產出整改後 audit 報告。
13. Firmware 專案已明確記錄 `product-root` 與 `firmware-repository-root`，且 Vendor Resources payload 未混入 Firmware Git。
14. 日常 SDK、工具與 datasheet 有索引；移出工作區的原始包已在備存目的端通過 SHA-256 驗證並可依索引取回。
15. Firmware repository 的 dependency manifest 不含個人絕對路徑，且本機或 CI 能解析必要 Vendor Resources。

## 14. 建議輸出文件

每個專案整改至少應產出：

1. `Audit-Report.md`：原始盤點報告。
2. `Cleanup-Plan.md`：整改計畫與確認事項。
3. `Cleanup-Log.md`：實際執行紀錄。
4. `artifacts-index/checksums.md`：外部 artifact checksum。
5. `docs/index.md`：文件入口。
6. `PROJECT-FILE.md`：人員常用檔案索引。
7. 更新後的 `README.md`。
8. `vendor-resources-index.md` 或等效索引：日常 Vendor 工作集、原始包 checksum 與備存位置。
9. Firmware dependency manifest：資源 ID、版本、checksum、用途與邏輯相對位置。

## 15. 預設採納策略

若 Project Owner 沒有額外要求，預設採用「保守分階段清理」：

1. 不在第一輪刪檔。
2. 先備份與 inventory。
3. 先處理 P0 與 P1。
4. Release、vendor SDK、工具 binary 先移到 artifact 管理，不直接捨棄。
5. Git repository 回歸 source、docs、script、metadata 的角色。
6. 每階段完成後重新檢查，再進下一階段。

此策略風險最低，適合多數已有歷史包袱、交付資料混雜、責任歸屬尚未完全清楚的專案。
