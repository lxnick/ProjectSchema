# ProjectSchema v1.0.1 - Project Audit 與整改規則

## 版本摘要

`v1.0.1` 為 PATCH：依第一個 v1.0 遷移專案（`POC_Inductance_KB`）的回饋，釐清 v1.0.0 的命名例外、Vendor Resources 子目錄、歷史紀錄與遷移盤點範圍，不新增專案義務，也不改變合規判定。已採用 v1.0 的專案不需重新驗證。

PATCH 釐清內容：

1. 第 4.5 節：識別字型檔名包含文件 ID／task ID 檔名，以及被程式、script 或 agent 指示以名稱引用的協作檔名。
2. 第 10.1 節：`04-vendor-resources/` 新增 `toolchains/` 作為跨 vendor 工具的固定位置；`soc/`、`ic/`、`modules/`、`toolchains/` 分層適用於新建工作集，既有路徑契約可保留原子目錄名稱。
3. 第 10.3 節：歷史紀錄維持原寫法；路徑引用盤點包含 repository 外依路徑綁定的狀態；build 驗證須記錄執行環境。

以下為 v1.0.0 的版本摘要。

`v1.0.0` 由 `v0.3.0` 升版而來，為 MAJOR 變更：所有採用專案的一級目錄改為依**內容分類**的固定序號目錄（Project Layout），並要求既有專案遷移。

主要變更：

1. 一級目錄由 v0.3.0 的 `docs/`、`src/`、`tools-src/`、`artifacts-index/` 等建議結構，改為 `01-management/` 至 `09-design/` 固定內容分類；同一序號在所有專案代表同一類資料。
2. v0.3.0 僅適用 Firmware Product Workspace 的 `01` 至 `07`，擴大為所有專案的通用結構，並新增 `08-software/` 與 `09-design/`。
3. 新增完整的資料夾與檔案命名規則（第 4.5 節）。
4. Product Root 與 Git repository 的關係一般化：Project Root 可以本身就是 Git repository，也可以只是工作區、由 `05-firmware/` 或 `08-software/` 承載獨立 repository。
5. 新增舊結構遷移規則與常見舊路徑對照（第 10.3 節）。

本版延續 `v0.3.0` 的 governance repository 收納邊界、Project feedback、Project intake、source evidence／canonical／artifact 分流、`PROJECT-FILE.md`、Vendor Resources、原始包備存與 CI 依賴定位規則。

## 1. 文件定位

`ProjectSchema-v1.0.1.md` 是所有專案進行 audit、整理與整改時的通用規則。任何專案在進行目錄重整、Git 清理、release 整理、文件歸檔、敏感資料隔離或 generated artifacts 清除前，都應先依照本規則完成盤點、分級、確認與執行。

本文件不是單一專案報告，而是整改流程的標準。每個被 audit 的專案應另行產出自己的 `01-management/audit-report-YYYY-MM-DD.md` 或等效報告，並以本規則判定問題等級與整改順序。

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
13. 日常使用的 Vendor SDK、工具、datasheet 與模組文件可以保留在 Project Root 的 `04-vendor-resources/` 工作集（payload 不進 Git），但必須有版本、來源、checksum 與依賴紀錄。
14. 原始 Vendor package 可移至備存媒體釋放作業空間；移除工作區副本前必須在目的端重新驗證 SHA-256 並保留可取回索引。
15. 專案一級目錄依內容分類切分，使用跨專案固定的序號目錄；使用者在任何專案都能用同一序號找到同類資料。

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
3. Agent 與協作入口檔，例如 `CLAUDE.md`、`AGENTS.md`。
4. 第 10 節定義的序號內容分類目錄，例如 `01-management/`、`05-firmware/`。
5. 工具或平台要求必須位於 root 的目錄，例如 `.github/`、`.agents/`。
6. 第 10.1 節允許的非序號支援目錄：`scripts/`、`local-artifacts/`、`temp/`。

Root 不應長期承擔 artifact storage、vendor download cache、工具 binary 工作區、草稿筆記、客戶文件散落目錄等角色。若因歷史、建置或交付需要暫時保留，必須在 README 中標註為 legacy / transition placement，並記錄預計遷移位置。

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

1. `README.md`：第一次進專案的人要看的入口，並列出本專案實際建立的序號目錄。
2. `PROJECT-FILE.md`：人員常用檔案入口索引，提供檔名、用途與專案內可點擊相對連結。
3. 各序號目錄的 `README.md`：該分類的文件導覽與收納邊界，取代 v0.3.0 的 `docs/index.md`。
4. `01-management/`：intake、audit、交付、移轉、決策、時程、治理、往來紀錄與正式發出的報告。
5. `02-requirements/`：使用者可見需求、使用情境、功能行為、產品契約、客戶規格與 compliance 要求。
6. `03-hardware/`：PCBA、pin definition、wiring、power、electrical truth。
7. `06-verification/`：可重複驗證程序、acceptance criteria、regression pattern、測試報告與證據。
8. `07-releases/`：release note、正式手冊等交付文件、artifact index。
9. `09-design/`：跨模組設計、狀態機、系統邊界、架構決策、wire contract、command、frame、descriptor、相容性規則、工程研究與 debug 分析。
10. 收到的原始資料（source evidence）依其內容放入對應分類的 `source/` 子目錄，見第 10.2 節。

文件分類應依「文件負責維護的契約」判斷，而不是依檔名、來源部門、產生的工作階段或模糊的 `product`、`external`、`document` 等目錄名判斷。例如 pin definition 應屬於 `03-hardware/`；feature behavior 屬於 `02-requirements/`；狀態機與 protocol 屬於 `09-design/`；測試步驟與 acceptance criteria 屬於 `06-verification/`。

### 4.4.1 PROJECT-FILE.md 常用檔案索引

`PROJECT-FILE.md` 是人員可直接使用的檔案索引，用於補足文件按 ProjectSchema 歸檔後「知道有檔案但忘記位置」的問題。它不是完整檔案清單，也不取代各序號目錄的 `README.md`、`07-releases/artifacts-index/` 或 source tree。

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

| 對象 | 規則 | 範例 |
|---|---|---|
| 一級內容分類目錄 | `NN-lower-kebab`，序號與名稱依第 10 節固定，不得自創序號或挪用既有序號表示不同分類。 | `03-hardware/`、`08-software/` |
| 二級以下目錄 | `lower-kebab`，不加序號。 | `wiring/`、`evidence/`、`pc-logger/` |
| 以 Project ID 命名的目錄 | 由 Project ID 轉換：全部小寫，`_` 改為 `-`。Project ID 是 GitHub repository 等外部系統的識別字，不因本規則修改。 | `POC_Inductance_KB` → `poc-inductance-kb/` |
| 一般文件 | `lower-kebab.md`。 | `audit-report.md` |
| 有日期的紀錄 | `<topic>-YYYY-MM-DD.md`，日期放在檔名結尾。 | `intake-2026-11-10.md` |
| 依時間排序的證據目錄 | `YYYY-MM-DD-<topic>/`，日期放在開頭。 | `2026-11-10-v1-hub8735/` |
| Root 入口檔 | 全大寫 kebab，限少數固定入口。 | `README.md`、`PROJECT-FILE.md`、`CLAUDE.md`、`AGENTS.md` |
| 識別字型檔名 | 保留原樣，不套用 lower-kebab。包含：版本或格式由外部決定的檔名；以文件 ID 或 task ID 命名、且被程式註解、script、commit 或 agent 指示以名稱引用的文件；agent 或協作者約定的通道檔名。專案應在 README 或 migration record 說明採用的命名慣例。 | ProjectSchema 版本檔、廠商原始檔名、`Cargo.toml`、`KEYBOARD-SPEC-v1.8.md`、`PWR-02-SLEEP-WAKE-TEST-PLAN.md`、`CODEX-HANDOFF.md` |

共通要求：

1. 新增路徑只使用 ASCII 小寫字母、數字與 `-`；不使用空白、底線或中文。
2. 原始碼樹（`05-firmware/` 與 `08-software/<app-name>/` 內部）依語言、框架或工具生態慣例命名，不套用本節。
3. 廠商原始展開內容保留原始檔名與結構。
4. 歷史路徑若短期不能搬，應標註為 legacy，並記錄預計遷移位置。
5. 不為了命名一致性破壞 build 或外部流程；此時依第 4.2 節先驗證再搬移。
6. Project Root 本身的資料夾名稱建議使用 lower-kebab；既有 Project Root 不因本版強制改名。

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

### 4.8 Project Root 與 Git Repository Root

每個專案有一個 `project-root`，承載第 10 節的序號內容分類目錄，供人員瀏覽與跨角色協作。`project-root` 與 Git repository 的關係有兩種，皆合規：

1. **單一 repository**：`project-root` 本身就是 Git repository，`05-firmware/`、`08-software/` 為其中的子目錄。
2. **工作區加獨立 repository**：`project-root` 不是 Git repository 或另有治理 repository；Firmware 或軟體 source 是獨立 Git repository，位於 `05-firmware/`、`08-software/<app-name>/`，或因建置環境（例如 WSL 原生檔案系統）位於其他位置，並在該目錄放入口指引。

v0.3.0 的 `product-root` 等同本版 `project-root`；`firmware-repository-root` 仍指 Firmware Git repository 根目錄。兩者相同時應明確記錄。

不論哪一種，`04-vendor-resources/` 的 payload 都不得進入 Git。單一 repository 專案應以 `.gitignore` 排除 `04-vendor-resources/` 下的 payload，只追蹤 `README.md` 與 `vendor-resources-index.md`。

Firmware 或軟體 repository 不得將 `../04-vendor-resources/` 等父目錄實體路徑寫死為唯一建置方式。應使用邏輯資源 ID、版本、SHA-256、dependency manifest，以及可由本機或 CI 設定的 `VENDOR_RESOURCES_ROOT` 或等效設定定位依賴。個人電腦的絕對路徑不得提交至 Git。

## 5. Audit 必須輸出的內容

每次 audit 至少應產出下列資訊：

1. Project Root、repository root 與 audit 日期；若兩個 root 相同應明示。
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
18. 一級目錄是否符合第 10 節序號內容分類；不符合者列出舊路徑、建議新路徑與引用該路徑的 script、文件及 agent 設定。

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

1. 文件分散於 root、notebook、document、external、release folder，或未依序號內容分類歸檔。
2. 同一份 PDF、Word、PowerPoint 有多個 copy。
3. 檔名含 `(1)`、`copy`、`new`、`old`、`final-final`。
4. 測試 log、校正 log、一次性 CSV 長期堆在 repository。
5. README 未指向實際使用的文件。
6. 缺少 `PROJECT-FILE.md`，或常用 datasheet、manual、工具說明、重要封存包沒有索引。
7. `PROJECT-FILE.md` 連結失效、仍指向 Temp/下載目錄/專案根目錄散落檔案，或未隨歸檔同步更新。

P4 整改規則：

1. 在各序號目錄建立 `README.md` 作為該分類的文件入口。
2. 建立或更新 `PROJECT-FILE.md` 作為常用檔案索引。
3. 文件依第 10 節序號內容分類歸檔；分類內可再依主題建立 lower-kebab 子目錄，例如 `03-hardware/wiring/`、`06-verification/calibration/`。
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

專案 root 應保留最小入口資訊，例如 `README.md`、`PROJECT-FILE.md`、主要設定檔、授權文件與必要的 project manifest。跨分類的純指令型 helper，例如 git remote/subtree 操作、release packing helper、檢查腳本，應放在 root 的 `scripts/`；只服務單一 firmware 或軟體的 build script 應放在 `05-firmware/` 或 `08-software/<app-name>/` 內。Script 應由 README 或 `PROJECT-FILE.md` 指向；避免將一次性批次檔長期散落在 root。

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

若工具仍需維護，採用下列分流：

1. `08-software/<tool-name>/`：專案自製、由本專案或內部團隊維護的工具 source、build script 與 README。
2. 外部提供、upstream fork 或第三方工具：若專案會修改並維護，放在 `08-software/<tool-name>/`，並保留 license、origin 與 local modification note；若只是使用不修改，放在 `04-vendor-resources/` 並由索引記錄版本與 checksum。
3. `07-releases/artifacts-index/`：保存本專案產出的工具 binary 或 release package 的版本、用途、checksum、保存位置。
4. 外部 artifact storage 或 `local-artifacts/`：保存 `.exe`、`.dll`、`.zip`、`.7z` 等工具交付物。
5. 即使工具 source 保留在 Git，編譯後 binary、DLL、package、下載包仍不得放入 `08-software/` 的 tracked 內容。

v0.3.0 的 `tools-src/self-made/` 對應 `08-software/<tool-name>/`；`tools-src/external/` 依上列第 2 點分流。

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
07-releases/
|-- README.md
`-- artifacts-index/
    |-- releases.md
    |-- firmware-binaries.md
    |-- software-binaries.md
    `-- checksums.md
```

本專案產出的 artifact 由 `07-releases/artifacts-index/` 索引；廠商提供的 SDK、工具與原始包由 `04-vendor-resources/vendor-resources-index.md` 索引，不重複登記。

若專案不使用 Git LFS 或 release storage，至少應在 README 或 `07-releases/artifacts-index/` 中清楚描述外部檔案位置。

### 9.1 原始壓縮檔與解壓內容

廠商、客戶或外部來源交付若同時包含原始壓縮檔與解壓內容，應分別管理其角色：

1. 原始壓縮檔應優先視為 source evidence 或 artifact，保存於備存硬碟、artifact storage 或 Project Owner 指定位置，以供來源追溯、checksum 驗證、交付完整性比對與未來重新解壓。
2. Project Root 不需要長期保留原始壓縮包副本。移至備存媒體後，至少應記錄原始檔名、SHA-256、穩定的備存媒體識別及相對路徑；版本、來源、日期、大小與再散布限制在可取得時一併記錄。
3. 解出的文件不應長期留在 Temp、下載目錄、專案 root 或 vendor dump 目錄；應依內容歸入對應序號目錄，例如廠商文件歸 `04-vendor-resources/`、客戶規格歸 `02-requirements/source/`、板件資料歸 `03-hardware/`。
4. 常用的解出文件應加入 `PROJECT-FILE.md`；已移至備存媒體的原始包應由 `04-vendor-resources/vendor-resources-index.md` 或 `07-releases/artifacts-index/` 提供取回入口。
5. 工作區內的原始包只有在目的端重新計算 SHA-256 並與來源一致、索引已完成且展開工作集可用後，才可移除以釋放空間。

## 10. Project Layout：序號內容分類目錄

所有專案的 `project-root` 使用下列一級目錄。分類回答的是「這份資料是什麼」，不是「現在做到哪個工作階段」；例如 intake 或 audit 不論在哪個階段產生，都放 `01-management/`。

```text
<project-root>/
|-- README.md
|-- PROJECT-FILE.md
|-- 01-management/
|-- 02-requirements/
|-- 03-hardware/
|-- 04-vendor-resources/       # payload 不進 Git
|-- 05-firmware/               # Firmware source 或獨立 repository 入口
|-- 06-verification/
|-- 07-releases/
|-- 08-software/
|   `-- <app-name>/
`-- 09-design/
```

| 序號目錄 | 內容分類 | 收納 | 不收納 |
|---|---|---|---|
| `01-management/` | 專案管理與決策 | intake、audit、整改計畫與紀錄、meeting、schedule、decision、handover、往來紀錄、正式發出的報告 | 技術設計、source |
| `02-requirements/` | 需求與規格 | 產品契約、功能行為、使用情境、customer source、canonical requirements、compliance requirements | 實作設計、測試結果 |
| `03-hardware/` | 專案硬體真相 | schematic、PCB source、pin definition、wiring、power、manufacturing note；BOM 僅在存在時建立 | SDK、Firmware binary cache |
| `04-vendor-resources/` | 日常 Vendor 工作集 | 展開 SDK、原廠工具、current datasheet、reference manual、application note、EVB／module 文件與索引 | 專案自行維護的 source、唯一未備存原始包 |
| `05-firmware/` | Firmware source | firmware source、build／flash script、dependency manifest；或獨立 repository 的入口指引 | Vendor payload、release package、個人絕對路徑 |
| `06-verification/` | 驗證與品質證據 | test plan、test case、acceptance criteria、report、calibration 與量測證據 | 唯一 source、未分類 log dump |
| `07-releases/` | 正式版本與交付 | release note、正式手冊、manifest、checksum、`artifacts-index/` | 未確認測試包、散落 build output |
| `08-software/` | 專案自行開發的軟體 | PC logger、量產或測試工具、上位機 UI、mobile app；每個應用程式一個 `<app-name>/` 子目錄 | build output、`dist/`、installer、廠商工具 |
| `09-design/` | 技術設計 | architecture、state machine／FSM、protocol 與 wire contract、介面設計、設計決策、工程研究、debug 與一次性分析 | 需求本身、測試結果 |

規則如下：

1. 目錄依實際需求建立；沒有該類內容的專案不建立對應空目錄，但不得因此重新編號。
2. 每個已建立的序號目錄應提供 `README.md`，說明收納內容與邊界。
3. 序號為固定配號；新增分類須經 ProjectSchema 發布新版本配號，專案不得自行增設序號。已退役的序號不得重複使用。
4. 只描述單一 firmware 或單一軟體、且隨 source 一起演進的文件（例如 build note、API 說明），可放在 `05-firmware/` 或 `08-software/<app-name>/` 內；跨 firmware、軟體與硬體的設計放 `09-design/`。
5. `05-firmware/` 與 `08-software/<app-name>/` 內部依語言或工具生態慣例組織，不要求序號。

### 10.1 非序號支援目錄與 Vendor Resources

Root 除序號目錄外，只允許下列非序號目錄：

| 目錄 | 用途 | Git |
|---|---|---|
| `scripts/` | 跨分類的 helper script，例如檢查、release packing、git subtree 操作。 | 追蹤 |
| `local-artifacts/` | 本機 artifact cache，例如工具 binary、release package、機密交付物。 | 必須 ignore |
| `temp/` | 暫存，不得作為任何資料的正式位置。 | 必須 ignore |
| 工具或平台要求的目錄 | 例如 `.github/`、`.agents/`、`.claude/`。 | 依工具 |

v0.3.0 一般專案結構中的 `third_party/` 應移入使用它的 `05-firmware/` 或 `08-software/<app-name>/`；`artifacts-index/` 移入 `07-releases/artifacts-index/`，廠商類索引併入 `04-vendor-resources/vendor-resources-index.md`。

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
|-- modules/<vendor>/<module-name>/
`-- toolchains/<tool>-<version>/   # 跨 vendor 工具
```

`toolchains/` 收納不屬於單一 SoC、IC 或模組 vendor 的通用工具，例如 ARM GNU Toolchain、通用 OpenOCD、PyOCD、CMake、Ninja。只服務單一 SoC 的工具（例如原廠 ISP／DFU 工具、針對特定 SoC 修改的 OpenOCD）放在 `soc/<vendor>/<soc>/tools/`。

上述分層適用於新建的 Vendor Resources 工作集。既有專案若已在 dependency manifest 與 build script 定義 `VENDOR_RESOURCES_ROOT` 下的路徑契約（例如 `$(VENDOR_RESOURCES_ROOT)/SDK/...`），可保留原子目錄名稱，整體移入 `04-vendor-resources/`，並在 manifest 記錄邏輯路徑；不得為了套用分層而在未驗證 build 前修改契約。

規則如下：

1. `04-vendor-resources/` 與 `05-firmware/` 同層。若 `05-firmware/` 是獨立 Git repository，`04-vendor-resources/` 不得位於其內；若 `project-root` 本身是 Git repository，`04-vendor-resources/` 下的 payload 必須被 ignore。
2. 工作集只保留日常需要的展開 SDK、可攜工具、current datasheet、reference manual 與模組文件。
3. 原始 ZIP、7z、installer 與 historical package 移至備存媒體；Project Root 只保留索引與已驗證的日常工作集。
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

Source evidence 依其內容放入對應分類的 `source/` 子目錄，不另設集中的 source 目錄：

| 來源 | 位置 |
|---|---|
| Email、會議紀錄、往來資料 | `01-management/correspondence/` |
| 客戶提供的規格、RFQ、需求文件 | `02-requirements/source/` |
| 板件原始 pin、wiring、EVB 資料 | `03-hardware/source/` |
| 供應商提供的 datasheet、SDK、EVB 文件 | `04-vendor-resources/`（依 vendor／part 分層） |

### 10.3 既有專案遷移

v1.0.0 為 MAJOR 版本，既有專案應遷移至序號內容分類目錄。遷移規則：

1. 遷移前先完成 path map：列出每個舊路徑、新路徑、分類依據，以及引用該路徑的 build script、CI、文件、`PROJECT-FILE.md`、agent 設定（例如 `AGENTS.md`、`CLAUDE.md`、`.agents/skills/`、`.claude/skills/`）。
   引用盤點也必須包含 repository 外、依路徑綁定的狀態：agent session 工作目錄與依專案路徑保存的 agent 記憶、IDE workspace、捷徑、排程工作，以及其他 repository 以絕對或相對路徑引用本專案的檔案。遷移前應在專案上一層（例如 `C:\Project`）搜尋本專案路徑。
2. Git 追蹤的檔案以 `git mv` 搬移，保留歷史；搬移與引用更新可分開 commit，但同一 milestone 結束時連結必須有效。
3. 遷移前 working tree 應乾淨；未 commit 的變更由 Project Owner 先決定 commit、stash 或保留。
4. Active firmware source root 與軟體 build root 的搬移依第 4.2 節，搬移後必須驗證 build；無法驗證時保留原路徑並標註 legacy。Build 驗證紀錄應包含執行 shell 與必要工具（例如 Git Bash 提供的 `sh`）、每個 target、依賴定位方式與產出 size，避免把環境問題誤判為遷移錯誤。
5. 遷移結果與 path map 保存在專案 `01-management/`；可泛化的問題回饋至 ProjectSchema。
6. Archival log、intake inventory、舊版 migration record、handoff 過去條目等歷史紀錄，維持當時的路徑寫法，不回溯修改；由新的 migration record 提供 path map 對照。現行規則、指引與 Markdown 連結則必須更新，連結依 path map 重新計算以保持有效。

常見舊路徑對照：

| v0.3.0 或既有路徑 | v1.0.0 位置 |
|---|---|
| `docs/project/`、cleanup／audit 紀錄、handover | `01-management/` |
| `docs/outgoing-reports/` | `01-management/outgoing-reports/` |
| `docs/source/correspondence/` | `01-management/correspondence/` |
| `docs/product/`、`docs/specification/`、`docs/customer/` | `02-requirements/` |
| `docs/source/customer/` | `02-requirements/source/` |
| `docs/hardware/`、`docs/source/hardware/` | `03-hardware/`、`03-hardware/source/` |
| `docs/source/vendor/`、vendor SDK、toolchain、原廠工具 | `04-vendor-resources/` |
| `firmware/`、`src/`（firmware）、`include/` | `05-firmware/` |
| `docs/verification/`、test plan、`docs/calibration/` | `06-verification/` |
| `release/`、`artifacts-index/`、`docs/manuals/` | `07-releases/` |
| `tools-src/`、PC 工具、logger、上位機 | `08-software/<app-name>/` |
| `docs/architecture/`、`docs/protocol/`、`docs/fsm/`、`docs/engineering-notes/` | `09-design/` |
| `docs/index.md` | 根目錄 `README.md` 與各序號目錄 `README.md` |

## 11. 標準整改流程

### 第零階段：Project intake

正式 audit 或整改前，必須先完成 Project intake。此階段的目的是確認「正在整理的是正確專案」，並建立來源資料邊界。

1. 分別確認絕對 `project-root` 與 Git repository root（Firmware 專案為 `firmware-repository-root`）；若兩者相同，也應明確記錄。
2. 確認所選路徑不是空目錄、錯誤 workspace、暫存目錄或同名替身。
3. 記錄 Git repository 狀態與遠端狀態，確認 Project Root 是否另有版本控制。
4. 先盤點收到的文件、壓縮包、email、vendor SDK、客戶資料與展開目錄。
5. 區分 source evidence、working copy、canonical 文件、superseded 文件與 artifact。
6. 記錄可讀性、機密性、再散布限制與 Git eligibility。
7. 盤點常用 datasheet、manual、開發板文件、SDK、燒錄／偵錯工具與重要封存包，建立或準備更新 `PROJECT-FILE.md`。
8. 確認 `04-vendor-resources/` payload 不進 Git，並建立備存與 dependency manifest 規劃。
9. 盤點目前一級目錄與第 10 節序號分類的差異，準備第 10.3 節 path map。
10. 無法確認唯一副本、真實根目錄、機密邊界或 canonical role 時，停止整改並請 Project Owner 判斷。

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

1. 依第 10.3 節 path map，將既有目錄遷移至序號內容分類目錄。
2. 將 release package 移到 artifact storage，並登記於 `07-releases/artifacts-index/`。
3. 將工具 binary 移到 artifact storage 或 `local-artifacts/`。
4. 將 vendor SDK、工具與 datasheet 移入 `04-vendor-resources/` 並建立索引。
5. 將文件依內容分類歸入對應序號目錄。
6. 將 log 與一次性測試資料移出 repository 或整理為 `06-verification/` 報告。
7. 更新所有引用舊路徑的 script、文件、`PROJECT-FILE.md` 與 agent 設定。

### 第五階段：驗證

1. 從乾淨 checkout 驗證專案可讀、可建置或可依文件復原環境。
2. 驗證 release artifact 可取得且 checksum 正確。
3. 驗證必要工具可取得。
4. 驗證 README 與各序號目錄 `README.md` 能引導新人。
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
12. Project Root 與 Git repository root 是否相同？若不同，各自的 owner、備份與版本控制方式是什麼？
13. 遷移至序號目錄的 path map 中，哪些路徑因 build、CI 或外部流程暫時保留為 legacy？
14. 哪些 Vendor Resources 必須留在日常工作集，哪些原始包與歷史版本應移至備存媒體？
15. GitHub Actions 或其他 CI 如何取得 Vendor Resources，誰負責維護 runner／storage 與權限？

## 13. 整改完成標準

一個專案完成整改後，應符合下列條件：

1. `git status` 沒有不明大量 untracked / ignored 雜訊。
2. `.gitignore` 與實際追蹤狀態一致。
3. Source tree 不含明顯 build output、runtime cache、browser profile。
4. 敏感資料已移除、隔離或輪替。
5. Release 與 artifact 有索引、版本、checksum 與保存位置。
6. 一級目錄符合第 10 節序號內容分類；legacy 路徑已在 README 記錄原因與預計遷移位置。
7. 文件有入口，README 與各序號目錄 `README.md` 指向正確位置。
8. `PROJECT-FILE.md` 存在，且索引常用文件、工具說明、datasheet、manual、重要封存包或 artifact 入口。
9. README、各序號目錄 `README.md`、`PROJECT-FILE.md` 的相對連結有效。
10. 重複檔案已被移除、合併或標註原因。
11. 新人可根據 README、序號目錄與 `PROJECT-FILE.md` 取得工具、建置、測試或找到 release。
12. Project Owner 已確認保留與移除策略。
13. 已重新產出整改後 audit 報告。
14. 已明確記錄 `project-root` 與 Git repository root，且 Vendor Resources payload 未混入 Git。
15. 日常 SDK、工具與 datasheet 有索引；移出工作區的原始包已在備存目的端通過 SHA-256 驗證並可依索引取回。
16. Firmware repository 的 dependency manifest 不含個人絕對路徑，且本機或 CI 能解析必要 Vendor Resources。

## 14. 建議輸出文件

每個專案整改至少應產出：

1. `01-management/audit-report-YYYY-MM-DD.md`：原始盤點報告。
2. `01-management/cleanup-plan-YYYY-MM-DD.md`：整改計畫、path map 與確認事項。
3. `01-management/cleanup-log.md`：實際執行紀錄。
4. `07-releases/artifacts-index/checksums.md`：本專案產出 artifact 的 checksum。
5. 各序號目錄 `README.md`：分類入口。
6. `PROJECT-FILE.md`：人員常用檔案索引。
7. 更新後的 `README.md`。
8. `04-vendor-resources/vendor-resources-index.md`：日常 Vendor 工作集、原始包 checksum 與備存位置。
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
