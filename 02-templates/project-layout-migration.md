# Project Layout Migration Template

本範本供既有專案依 ProjectSchema v1.0.1 第 10 節，遷移至序號內容分類目錄（Project Layout）。它只定義通用步驟、證據與驗收條件；每個專案必須在自己的 `01-management/` 產生 project-specific migration plan、path map、決策與執行紀錄。

v0.3.0 的 Firmware Product Workspace Migration Template 已併入本範本。

## 1. 基本資訊

- Project ID:
- Product name:
- Project Root:
- Git repository root（與 Project Root 相同時註明）:
- 獨立 repository（firmware／software，若有）:
- Git remote:
- Owner:
- ProjectSchema version（遷移前 → 遷移後）:
- Path status: canonical / legacy / transition

## 2. 路徑命名

新 Project Root 建議使用：

```text
C:\Project\<lower-kebab-name>\
```

規則：

1. 使用小寫 ASCII、數字與短橫線。
2. 不增加 `-product-root` 後綴。
3. 不使用空白、底線、個人姓名、`new`、`final`、`test2` 等暫時性名稱。
4. Project ID 是 GitHub repository 等外部系統的識別字，不因命名規則修改。以 Project ID 命名的目錄，名稱由 Project ID 轉換：全部小寫，`_` 改為 `-`。
5. 既有 Project Root 不因 v1.0.0 強制改名；不符合格式的路徑標記為 `legacy`。

## 3. 序號內容分類目錄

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

一級目錄依內容分類，不依工作階段。只建立有實際內容的目錄；未建立的序號保留，不重新編號。第二層目錄只有在實際有內容時才建立。

Root 只允許序號目錄、入口檔（`README.md`、`PROJECT-FILE.md`、`CLAUDE.md`、`AGENTS.md`）、工具要求的目錄（`.github/`、`.agents/`、`.claude/`），以及 `scripts/`、`local-artifacts/`（ignored）、`temp/`（ignored）。

## 4. 目錄責任

| Target | 責任 | 典型內容 | 排除內容 |
|---|---|---|---|
| `01-management` | 專案管理與決策 | intake、audit、整改紀錄、meeting、schedule、decision、handover、correspondence、outgoing reports | 技術設計、source |
| `02-requirements` | 需求與規格 | 產品契約、功能行為、customer source、canonical requirements、compliance requirements | 實作設計、測試結果 |
| `03-hardware` | 專案硬體真相 | schematic、PCB source、pin definition、wiring、manufacturing note；BOM 僅在存在時建立 | SDK、Firmware binary cache |
| `04-vendor-resources` | 日常 Vendor 工作集 | 展開 SDK、原廠工具、toolchain、current datasheet、manual、EVB／module 文件 | 專案自行維護的 source、唯一未備存原始包 |
| `05-firmware` | Firmware source | source、build／flash／test script、隨 source 演進的文件、dependency manifest | Vendor payload、release package、個人絕對路徑 |
| `06-verification` | 驗證與品質證據 | test plan、test case、report、acceptance、calibration、issue evidence | 唯一 source、未分類 log dump |
| `07-releases` | 正式版本與交付 | release note、正式手冊、manifest、checksum、`artifacts-index/` | 未確認測試包、散落 build output |
| `08-software` | 專案自行開發的軟體 | 每個應用程式一個 `<app-name>/`：source、tests、build script、該軟體文件 | build output、`dist/`、installer、廠商工具 |
| `09-design` | 技術設計 | architecture、FSM、protocol、介面設計、設計決策、engineering notes、debug 分析 | 需求本身、測試結果 |

客戶／Vendor 原始證據與專案 canonical 文件即使位於同一分類，仍必須由 `source/` 子目錄、index 與 metadata 區分角色。

## 5. 搬移前 Path Map

任何實體搬移前，專案必須自行完成並核准：

| Current path | Role | Target path | Git disposition | Referenced by | Archive / hash action | Owner decision | Validation |
|---|---|---|---|---|---|---|---|
|  |  |  | tracked / ignored / outside Git |  |  |  |  |

`Referenced by` 至少檢查：

- Repository 內：build script、CI、`README.md`、`PROJECT-FILE.md`、Markdown 連結、`AGENTS.md`、`CLAUDE.md`、`.agents/skills/`、`.claude/skills/`、IDE project file、批次檔、dependency manifest。
- Repository 外、依路徑綁定的狀態：agent session 工作目錄與依專案路徑保存的 agent 記憶、IDE workspace、捷徑、排程工作。
- 其他 repository：在專案上一層（例如 `C:\Project`）搜尋本專案路徑，找出以絕對或相對路徑引用本專案的檔案。

檔名不變更的情況：以文件 ID 或 task ID 命名、且被程式註解、script、commit 或 agent 指示以名稱引用的文件，以及 agent 或協作者約定的通道檔名，屬於識別字型檔名，搬移時保留原檔名（規範第 4.5 節）。

歷史紀錄（archival log、intake inventory、舊版 migration record、handoff 過去條目）維持原路徑寫法，不回溯修改；Markdown 連結則依 path map 重算。

同時保存：

- Git root、branch、HEAD、remote、working tree 與 ignored 狀態。
- 檔案數、容量、大型檔案、archive、SDK、工具、datasheet 與 release 摘要。
- 未推送 commit、submodule、Git LFS、CI 與個人絕對路徑盤點。
- 備份位置、rollback 步驟、失敗條件與負責人。

## 6. Vendor Resources 規則

1. `04-vendor-resources` 的 payload 不得進 Git：獨立 firmware repository 時位於其外；Project Root 本身是 Git repository 時以 `.gitignore` 排除，只追蹤 `README.md` 與 `vendor-resources-index.md`。
2. 只保留日常需要的展開 SDK、可攜工具、current datasheet 與 manual。
3. 原始 ZIP、7z、installer 與 historical package 移至備存媒體。
4. 原始包移出工作區前，在來源計算 SHA-256，並於備存目的端重新計算及比對。
5. 備存索引至少記錄原始檔名、SHA-256、穩定媒體識別與相對路徑。
6. 廠商原始展開內容保持唯讀；專案修改放入 firmware 或軟體 source 的 `third-party/`、patch 或 wrapper。
7. 新建工作集建議分層 `soc/<vendor>/<soc>/`、`ic/<vendor>/<part-number>/`、`modules/<vendor>/<module-name>/`；不屬於單一 vendor 的通用工具（ARM GNU Toolchain、通用 OpenOCD、PyOCD 等）放 `toolchains/<tool>-<version>/`。
8. 既有 build 若已以 `VENDOR_RESOURCES_ROOT` 定義路徑契約（例如 `$(VENDOR_RESOURCES_ROOT)/SDK/...`），可保留原子目錄名稱整體移入 `04-vendor-resources/`，讓 `VENDOR_RESOURCES_ROOT` 指向 `04-vendor-resources`；manifest 記錄邏輯路徑。
9. Firmware repository 以 dependency manifest 記錄 resource ID、版本、checksum、用途與 `VENDOR_RESOURCES_ROOT` 下的邏輯位置。

## 7. Repository 邊界與 GitHub

1. Project Root 本身是 Git repository 時，以 `git mv` 搬移 tracked 檔案，保留歷史。
2. Firmware 或軟體是獨立 repository 時，本機入口為 `05-firmware/` 或 `08-software/<app-name>/`；若因建置環境位於他處，在入口放指引。
3. 新 GitHub Firmware repository 可命名為 `<lower-kebab-name>-firmware`；既有 repository 名稱不因本範本改名。
4. Repository 邊界遷移必須保留原 Git history；不得刪除 `.git` 後重新初始化來取代 migration。
5. Remote rename 與本機路徑調整是兩個獨立決策，不綁成同一不可回復步驟。
6. 個人實體路徑只存在 ignored local config；Git 保存 `.example`、環境變數說明與 dependency manifest。
7. CI 使用 self-hosted runner、內部 artifact storage 或核准的 private source 取得 Vendor Resources，並驗證 checksum。

## 8. 建議執行階段

1. **Freeze and inventory**：確認 working tree 乾淨、建立備份、完成 inventory、path map 與 rollback plan。
2. **Skeleton and indexes**：建立需要的序號目錄、各目錄 `README.md`、`PROJECT-FILE.md`、Vendor index，不搬 source。
3. **Documents**：依 path map 將文件分流至 `01`、`02`、`03`、`06`、`07`、`09`，更新 Markdown 連結。
4. **Vendor working set**：建立 `04-vendor-resources` 工作集與 ignore 規則，完成原始包目的端 hash 驗證。
5. **Source roots**：搬移 firmware 至 `05-firmware`、軟體至 `08-software/<app-name>`，更新 build script、CI 與 agent 設定，立即驗證 build。Build 紀錄註明執行 shell 與必要工具、每個 target、依賴定位方式（fallback／環境變數）與產出 size。
6. **Verification**：執行 clean build、最低功能測試（Firmware 專案含實體裝置 flash）、依賴復原及 rollback 驗證。

每一階段獨立 review、驗證與 commit；不得完成所有搬移後才第一次嘗試 build。

## 9. Stop Conditions

出現下列任一情況立即停止：

- Working tree 有無法歸屬的修改或未推送 commit。
- Git root、remote 或 canonical branch 無法確認。
- 發現唯一副本、受限資料、憑證、密碼或授權檔。
- 備存目的端 SHA-256 與來源不一致。
- Build、flash、debug 或 test 依賴尚未辨識的絕對路徑。
- History、tag、submodule、LFS 或 CI 可能因搬移中斷。
- Firmware 專案的實體裝置、燒錄器或已知可用 firmware baseline 無法取得。
- 檔案無法歸入任何序號分類，或可同時歸入兩個分類而無法判斷。
- Owner 尚未核准刪除、remote rename 或其他不可逆步驟。

若停止原因涉及 ProjectSchema 規則不清、通用範本無法套用、分類衝突或完成標準不合理，專案不得自行創造互不相容的新規則或自行增設序號；應依第 11 節提交 Project feedback，等待治理回覆後再繼續。

## 10. 完成條件

- Project Root 路徑及 canonical／legacy／transition 狀態已記錄。
- 一級目錄只包含序號內容分類目錄與允許的支援目錄；legacy 路徑已在 README 記錄原因與預計遷移位置。
- 每個已建立的序號目錄有 `README.md`。
- Git history、remote、branch 與 tag 可追溯。
- Git 不追蹤 Vendor payload、release package 或個人絕對路徑。
- `04-vendor-resources` 工作集可由 `PROJECT-FILE.md` 與 Vendor index 找到。
- 備存原始包通過目的端 SHA-256 驗證並可依索引取回。
- Dependency manifest 能在本機解析；既有 CI 也能從核准來源取得依賴。
- Clean build 與最低功能測試通過；Firmware 專案含實體裝置 flash。Build 紀錄包含執行環境。
- Repository 外依路徑綁定的狀態與其他 repository 的引用已更新或列出待辦。
- Markdown links、agent 設定路徑、archive locator 與 checksum 抽查通過。
- Working tree 乾淨，所有變更已有 reviewable commits。

## 11. 回饋 ProjectSchema

專案應在自己的 `01-management/` 保存完整 migration result，包括：

- 最終目錄樹與實際 Git boundary。
- Build、flash、device test 與 dependency restore 證據。
- 無法採用或需要調整的通用規則。
- 命名、權限、工具、CI、備存與文件分類例外。
- 建議 ProjectSchema 保留、修改或取消的規則。

若執行中發現可能影響其他專案的問題，應另外提交精簡 feedback 至：

```text
ProjectSchema/03-project-feedback/<project-folder>/<topic>-<YYYY-MM-DD>.md
```

Feedback 使用 `02-templates/project-feedback.md`，至少說明：

1. 發生問題的 migration phase 與適用規則。
2. 預期行為與實際結果。
3. 是否已停止操作，以及繼續執行的風險。
4. 已完成的安全檢查與可回復狀態。
5. 必要的精簡證據或專案內證據路徑，不複製 artifact payload。
6. 希望 ProjectSchema 回覆的決策問題。
7. 建議的通用修訂；若尚無建議可明確寫 `needs-governance-decision`。

新 feedback 初始狀態為 `proposed`。ProjectSchema review 後必須回覆：

- 決策狀態：`accepted`、`rejected`、`superseded`，或維持 `proposed` 並列出缺少證據。
- 專案可立即採用的暫行處置。
- 是否需要更新通用範本、發布 PATCH／MINOR／MAJOR，或只修正治理紀錄。
- 受影響專案與後續同步要求。

專案收到治理回覆後，應在自己的 migration result 記錄 feedback 路徑、決策與實際採取措施。ProjectSchema 根據多個專案的回饋決定是否升版，不保存單一專案的完整工作單、操作 log 或 artifact 本體。
