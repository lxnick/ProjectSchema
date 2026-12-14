# Firmware Product Workspace Migration Template

本範本供 Firmware 專案依 ProjectSchema 規劃 Product Root。它只定義通用步驟、證據與驗收條件；每個專案必須在自己的 repository 或治理空間產生 project-specific migration plan、決策與執行紀錄。

## 1. 基本資訊

- Project ID:
- Product name:
- Current Product Root:
- Filesystem slug:
- Firmware Repository Root:
- Git remote:
- Owner:
- ProjectSchema version:
- Path status: canonical / legacy / transition

## 2. 路徑命名

新 Product Root 應使用：

```text
C:\Project\<lower-kebab-name>\
```

規則：

1. 使用小寫 ASCII、數字與短橫線。
2. 不增加 `-product-root` 後綴。
3. 不使用空白、底線、個人姓名、`new`、`final`、`test2` 等暫時性名稱。
4. Project ID 與 filesystem slug 可以不同，但必須在 `PROJECT-LIST.md` 或專案 README 明確映射。
5. 既有不符合格式的路徑標記為 `legacy`；未完成 build、flash、debug、CI 與外部工具驗證前，不為命名一致性強制改名。

## 3. Product Root 固定入口

```text
<product-root>/
|-- README.md
|-- PROJECT-FILE.md
|-- 01-management/
|-- 02-requirements/
|-- 03-hardware/
|-- 04-vendor-resources/       # Firmware Git 外日常工作集
|-- 05-firmware/               # 獨立 Firmware Git repository
|-- 06-verification/
`-- 07-releases/
```

七個一級入口用於建立一致的產品生命週期導航。BOM、法規、特定 Vendor、特定測試類型等第二層目錄只有在實際有內容時才建立。

## 4. 目錄責任

| Target | 責任 | 典型內容 | 排除內容 |
|---|---|---|---|
| `01-management` | 專案管理與決策 | meeting、schedule、decision、handover | Firmware source、SDK payload |
| `02-requirements` | 需求與規格 | customer source、canonical requirements、interface／compliance requirements | build output、Vendor installer |
| `03-hardware` | 專案硬體真相 | schematic、PCB source、pin definition、manufacturing note；BOM 僅在存在時建立 | SDK、Firmware binary cache |
| `04-vendor-resources` | Git 外日常 Vendor 工作集 | 展開 SDK、常用工具、current datasheet、manual、EVB／module 文件 | 專案自行維護的 source、唯一未備存原始包 |
| `05-firmware` | Firmware Git repository | source、build／flash／test script、必要 docs、dependency manifest | Vendor payload、release package、個人絕對路徑 |
| `06-verification` | 驗證與品質證據 | test plan、test case、report、acceptance、issue evidence | 唯一 Firmware source、未分類 log dump |
| `07-releases` | 正式版本入口 | release note、manifest、checksum、artifact locator | 未確認測試包、散落 build output |

客戶／Vendor 原始證據與專案 canonical 文件即使位於同一 top-level 類別，仍必須由第二層目錄、index 與 metadata 區分角色。

## 5. 搬移前 Path Map

任何實體搬移前，專案必須自行完成並核准：

| Current path | Role | Target path | Git disposition | Archive / hash action | Owner decision | Validation |
|---|---|---|---|---|---|---|
|  |  |  | tracked / ignored / outside Git |  |  |  |

同時保存：

- Git root、branch、HEAD、remote、working tree 與 ignored 狀態。
- 檔案數、容量、大型檔案、archive、SDK、工具、datasheet 與 release 摘要。
- 未推送 commit、submodule、Git LFS、CI 與個人絕對路徑盤點。
- 備份位置、rollback 步驟、失敗條件與負責人。

## 6. Vendor Resources 規則

1. `04-vendor-resources` 與 `05-firmware` 同層，payload 不得進 Firmware Git。
2. Product Root 只保留日常需要的展開 SDK、可攜工具、current datasheet 與 manual。
3. 原始 ZIP、7z、installer 與 historical package 移至備存媒體。
4. 原始包移出工作區前，在來源計算 SHA-256，並於備存目的端重新計算及比對。
5. 備存索引至少記錄原始檔名、SHA-256、穩定媒體識別與相對路徑。
6. 廠商原始展開內容保持唯讀；專案修改放入 Firmware repository 的 `third-party/`、patch 或 wrapper。
7. Firmware repository 以 dependency manifest 記錄 resource ID、版本、checksum、用途與 `VENDOR_RESOURCES_ROOT` 下的邏輯位置。

## 7. Firmware Repository 與 GitHub

1. 本機固定入口為 `<product-root>/05-firmware/`。
2. 新 GitHub Firmware repository 建議命名 `<lower-kebab-name>-firmware`。
3. Repository 邊界遷移必須保留原 Git history；不得刪除 `.git` 後重新初始化來取代 migration。
4. Remote rename 與本機路徑調整是兩個獨立決策，不綁成同一不可回復步驟。
5. 個人實體路徑只存在 ignored local config；Git 保存 `.example`、環境變數說明與 dependency manifest。
6. CI 使用 self-hosted runner、內部 artifact storage 或核准的 private source 取得 Vendor Resources，並驗證 checksum。

## 8. 建議執行階段

1. **Freeze and inventory**：凍結變更、建立備份、完成 inventory、path map 與 rollback plan。
2. **Target skeleton and indexes**：建立固定入口、README、`PROJECT-FILE.md`、Vendor index 與 dependency manifest，不搬 Firmware source。
3. **Vendor working set**：建立日常工作集，完成原始包目的端 hash 驗證。
4. **Firmware repository boundary**：建立 `05-firmware` Git 邊界並保留 history、remote 與 reviewable commit。
5. **Lifecycle data migration**：依 path map 分流 management、requirements、hardware、verification 與 release。
6. **Device and recovery verification**：執行 clean build、flash、最低功能測試、依賴復原及 rollback 驗證。

每一階段獨立 review、驗證與 commit；不得完成所有搬移後才第一次嘗試 build。

## 9. Stop Conditions

出現下列任一情況立即停止：

- Working tree 有無法歸屬的修改或未推送 commit。
- Git root、remote 或 canonical branch 無法確認。
- 發現唯一副本、受限資料、憑證、密碼或授權檔。
- 備存目的端 SHA-256 與來源不一致。
- Build、flash、debug 或 test 依賴尚未辨識的絕對路徑。
- History、tag、submodule、LFS 或 CI 可能因搬移中斷。
- 實體裝置、燒錄器或已知可用 firmware baseline 無法取得。
- Owner 尚未核准刪除、remote rename 或其他不可逆步驟。

若停止原因涉及 ProjectSchema 規則不清、通用範本無法套用、分類衝突或完成標準不合理，專案不得自行創造互不相容的新規則；應依第 11 節提交 Project feedback，等待治理回覆後再繼續。

## 10. 完成條件

- Product Root 路徑及 canonical／legacy／transition 狀態已記錄。
- 七個固定入口責任清楚，沒有虛構的第二層分類。
- `05-firmware` 是有效 Git root，history、remote、branch 與 tag 可追溯。
- Firmware Git 不追蹤 Vendor payload、release package 或個人絕對路徑。
- `04-vendor-resources` 工作集可由 `PROJECT-FILE.md` 與 Vendor index 找到。
- 備存原始包通過目的端 SHA-256 驗證並可依索引取回。
- Dependency manifest 能在本機解析；既有 CI 也能從核准來源取得依賴。
- Clean build、實體裝置 flash 與最低功能測試通過。
- Markdown links、archive locator 與 checksum 抽查通過。
- Working tree 乾淨，所有變更已有 reviewable commits。

## 11. 回饋 ProjectSchema

專案應在自己的治理空間保存完整 migration result，包括：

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
