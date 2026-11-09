# POC_Inductance_KB — ProjectSchema v0.3.0 Pilot Runbook

- Pilot project: `POC_Inductance_KB`
- Current Product Root: `C:\Project\POC_Inductance_KB`
- Target ProjectSchema series: `v0.3`
- Runbook date: 2026-11-09
- Document role: ProjectSchema 執行契約；實際操作、驗證與 commit 由 `POC_Inductance_KB` 專案執行。

## 1. 固定決策

1. 本次不改名 `C:\Project\POC_Inductance_KB`；此路徑以 `legacy` 狀態保留作為 pilot Product Root。
2. 新專案 Product Root 使用 `C:\Project\<lower-kebab-name>`，不增加 `-product-root` 後綴。
3. Product Root 內使用固定的一級入口 `01-management` 至 `07-releases`。
4. `04-vendor-resources` 與 `05-firmware` 同層；Vendor payload 不得進入 Firmware Git。
5. `05-firmware` 是獨立 Firmware repository 的本機入口。
6. 新 GitHub Firmware repository 建議命名 `<lower-kebab-name>-firmware`。Pilot 不得在未確認 remote、CI、submodule、release 與協作者影響前直接改 GitHub repository 名稱。
7. 原始 ZIP、7z、installer 與 historical package 移至備存媒體；Product Root 只保留日常工作集、checksum 與取回索引。

## 2. 目標結構

```text
C:\Project\POC_Inductance_KB\
|-- README.md
|-- PROJECT-FILE.md
|-- 01-management\
|-- 02-requirements\
|-- 03-hardware\
|-- 04-vendor-resources\       # 不屬於 Firmware Git
|-- 05-firmware\               # 獨立 Git repository
|-- 06-verification\
`-- 07-releases\
```

上述七個一級入口應建立。BOM、法規、特定 Vendor 或其他第二層目錄只有在實際有內容時才建立，不產生空的假分類。

## 3. 執行前必備輸出

POC 專案在搬移任何檔案前，必須先產出：

1. `pilot/preflight.md`：目前 Product Root、Git root、branch、HEAD、remote、working tree 與 ignored 狀態。
2. `pilot/path-map.md`：每個現有 top-level path 的目前角色、目標位置、Git disposition、owner 決策及驗證方式。
3. `pilot/inventory.md`：檔案數、容量、大型檔案、archive、SDK、工具、datasheet、release 與重複檔案摘要。
4. `pilot/rollback-plan.md`：備份位置、回復步驟、判定失敗的條件與負責人。
5. 原始 Git repository 的可回復備份，以及所有尚未推送 commit／未提交變更的清單。

`path-map.md` 最低欄位：

| Current path | Role | Target path | Git disposition | Archive / hash action | Owner decision | Validation |
|---|---|---|---|---|---|---|
|  |  |  | tracked / ignored / outside Git |  |  |  |

未完成並確認 path map 前，不得開始實體搬移。

## 4. 分類契約

| Target | 責任 | 典型內容 | 不應放入 |
|---|---|---|---|
| `01-management` | 專案管理與決策 | meeting、schedule、decision、handover | Firmware source、SDK payload |
| `02-requirements` | 需求與規格 | customer source、canonical requirements、interface／compliance requirements | build output、Vendor installer |
| `03-hardware` | 專案硬體真相 | schematic、PCB source、pin definition、manufacturing note；BOM 僅在存在時建立 | SoC SDK、Firmware binary cache |
| `04-vendor-resources` | Git 外日常 Vendor 工作集 | 展開 SDK、常用工具、current datasheet、manual、EVB／module 文件 | 專案自行維護的 source、唯一未備存原始包 |
| `05-firmware` | Firmware Git repository | source、build／flash／test script、必要 docs、dependency manifest | Vendor payload、release package、個人絕對路徑 |
| `06-verification` | 驗證與品質證據 | test plan、test case、report、acceptance、issue evidence | 唯一 Firmware source、未分類 log dump |
| `07-releases` | 正式版本入口 | release note、manifest、checksum、artifact locator | 未確認測試包、散落 build output |

客戶／Vendor 原始證據與專案 canonical 文件不得因搬入同一 top-level 類別而混為同一角色；應由第二層目錄、index 與 metadata 明確區分。

## 5. Vendor Resources 作業

1. 建立 `04-vendor-resources/vendor-resources-index.md`，使用 `templates/vendor-resources-index.md` 欄位。
2. 盤點 OM6627、IQS9332 及其他 SoC／IC／模組的 SDK、工具、datasheet、manual、EVB 文件與原始包。
3. Product Root 只保留日常使用的展開 SDK、可攜工具與 current 文件。
4. 原始包搬至備存媒體前計算來源 SHA-256；複製完成後在目的端重新計算並比對。
5. 只有目的端 hash 一致、媒體識別與相對路徑已記錄、日常工作集可用時，才可移除 Product Root 原始包。
6. 廠商原始展開內容保持唯讀。專案修改放入 `05-firmware/third-party/`、patch 或 wrapper，並記錄 upstream 版本。
7. 不以 Windows 磁碟代號作為唯一取回位置；使用穩定的備存媒體名稱與相對路徑。

## 6. Firmware Repository 與 GitHub 作業

1. 先確認目前 `.git` root、remote、default branch、HEAD、unpublished commits、submodule、Git LFS 與 CI 設定。
2. Repository 邊界遷移必須保留原 Git history；不得以刪除 `.git` 後重新 `git init` 的方式實作。
3. 若目前 repository 位於 Product Root，應先以可回復的暫存路徑或新 clone 建立 `05-firmware`，確認 HEAD、remote 與 history 一致後再進行內容分流。
4. 被移出 Firmware Git 的 tracked 文件必須透過明確 commit 呈現；不得只在工作目錄搬走而留下不明 deletion。
5. Firmware repository 內建立 `dependencies/vendor-resources.yaml`、`.md` 或等效 manifest，至少記錄 resource ID、版本、原始包檔名、SHA-256、用途與 `VENDOR_RESOURCES_ROOT` 下的邏輯相對位置。
6. 個人實體路徑放在 ignored local config；repository 只提供 `.example` 或環境變數說明。
7. GitHub repository rename 是獨立決策。Pilot 先驗證 target name `poc-inductance-kb-firmware` 的影響，不將 rename 與本機目錄搬移綁成同一不可回復步驟。

## 7. 建議執行階段

### Phase 0 — Freeze and inventory

- 完成第 3 節全部輸出。
- 建立可回復備份。
- 確認裝置、燒錄器、必要工具與目前可用 firmware baseline。

### Phase 1 — Target skeleton and indexes

- 建立 Product Root 一級入口、README 與 `PROJECT-FILE.md` 草稿。
- 建立 Vendor Resources index、dependency manifest 與 path map。
- 此階段不搬 Firmware source、不刪除原始包。

### Phase 2 — Vendor working set

- 建立 `04-vendor-resources` 日常工作集。
- 原始包複製至備存媒體並完成目的端 hash 驗證。
- 驗證 SDK、工具、datasheet 與 manual 可由索引找到。

### Phase 3 — Firmware repository boundary

- 將獨立 Firmware Git repository 落在 `05-firmware`。
- 保留 history、remote、branch 與可追溯搬移 commit。
- 更新 dependency resolution，排除 Vendor payload 與個人路徑。

### Phase 4 — Remaining product lifecycle data

- 依核准 path map 分流 management、requirements、hardware、verification 與 release 資料。
- 更新所有入口與相對連結。

### Phase 5 — Device and recovery verification

- Clean checkout 或核准的乾淨工作副本建置。
- 使用實體裝置完成燒錄、啟動與最低功能測試。
- 驗證 Vendor Resources 缺失時能依 manifest 與 archive index 復原。
- 驗證 rollback plan，重新執行 audit。

每一 Phase 必須獨立 review、驗證與 commit；不得一次完成全部搬移後才嘗試 build。

## 8. Stop Conditions

出現下列任一情況立即停止，不進入下一階段：

- Working tree 有無法歸屬的修改或未推送 commit。
- 目前 `.git` root、remote 或 canonical branch 無法確認。
- 發現唯一副本、受限客戶資料、憑證、密碼或授權檔。
- 備存目的端 SHA-256 與來源不一致。
- Build、flash、debug 或 test 依賴尚未辨識的絕對路徑。
- Repository history、tag、submodule、LFS 或 CI 可能因搬移中斷。
- 實體裝置、燒錄器或已知可用 firmware baseline 無法取得。
- Project Owner 尚未核准具有刪除、remote rename 或不可逆影響的步驟。

## 9. 完成條件

Pilot 只有在下列條件全部成立時才算完成：

1. Product Root 保持 `C:\Project\POC_Inductance_KB`，並記錄為 legacy path。
2. 七個固定一級入口存在且責任清楚，沒有為不存在的 BOM 等內容建立空分類。
3. `05-firmware` 是有效 Git root，history、remote、branch 與必要 tag 可追溯。
4. Firmware repository 不追蹤 Vendor SDK、工具 binary、datasheet payload、release package 或個人絕對路徑。
5. `04-vendor-resources` 的日常工作集可用，且能由 `PROJECT-FILE.md` 與 Vendor index 找到。
6. 已移出 Product Root 的原始包在備存目的端通過 SHA-256 驗證並可依索引取回。
7. Firmware dependency manifest 能在本機解析；若已有 CI，CI 也能從核准來源取得依賴。
8. Clean build、實體裝置燒錄與最低功能測試通過。
9. Markdown links、artifact／archive locator 與 checksum 抽查通過。
10. Working tree 乾淨，所有搬移與規則變更已有 reviewable commits。

## 10. 回饋 ProjectSchema 的結果

POC 專案完成或停止 pilot 後，應回傳一份 `pilot-result.md`，至少包含：

- 執行到哪個 Phase。
- 最終目錄樹。
- Git root、GitHub remote 與 repository name 的實際結果。
- Build、flash、device test、dependency restore 的驗證證據。
- 原始包備存與 SHA-256 驗證摘要。
- 未採用、調整或無法執行的規則及原因。
- 發現的命名、權限、工具、CI、備存或文件分類例外。
- 建議 ProjectSchema 保留、修改或取消的規則。

ProjectSchema 應以此回饋決定 Product Root 命名與內部路徑是否進入下一個 MINOR 版本；不得只因 runbook 已發布就宣告規則完成驗證。
