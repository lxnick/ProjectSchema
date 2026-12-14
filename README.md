# ProjectSchema

ProjectSchema 是專案治理規範中心，用來保存跨專案共用的目錄規劃、整改流程、採用登記、回饋與案例紀錄。

它不是任何單一專案的備份區，也不替各專案保存 artifact。

## 固定入口

目前通用規則檔固定放置於：

```text
01-releases/ProjectSchema-v1.0.1.md
```

所有其他專案進行 intake、audit、整理與整改時，應以此檔案作為通用規則來源，避免誤用 `C:\Project` 根目錄或其他專案中的暫存版本。

所有已發布版本統一放在 `01-releases/`。2026-12-14 之前，版本檔位於 ProjectSchema 根目錄；其他專案若仍引用 `ProjectSchema\ProjectSchema-vX.Y.md`，應改為 `ProjectSchema\01-releases\ProjectSchema-vX.Y.md`。

歷史版本應保留，不得就地覆寫已發布版本。若正式規則有任何發布後修訂，應依下列版本政策新增 `ProjectSchema-vMAJOR.MINOR.PATCH.md`；若屬 `MAJOR` 或 `MINOR` 變更，並應在 `PROJECT-LIST.md` 與 `06-schema-sync/` 中標記受影響專案的同步狀態。

## 版本政策

ProjectSchema 使用治理用途的 `vMAJOR.MINOR.PATCH` 版本格式：

| 版本欄位 | 使用時機 | 專案同步要求 |
|---|---|---|
| `MAJOR` | 不相容的治理模型變更，例如移除既有規則、改變核心責任邊界或要求大範圍遷移。 | 原則上所有採用專案都必須重新評估；不適用者仍應記錄判斷。 |
| `MINOR` | 新增或實質改變必要文件、完成標準、分類、intake、audit、整改、Git 或 artifact 管理要求。 | 只將實際受影響的專案標記為 `needs-review`，完成相容性檢查後才可升版。 |
| `PATCH` | 錯字、連結、範例或表述釐清；不得新增或移除專案義務，也不得改變合規判定。 | 自動與同一 `MAJOR.MINOR` 系列相容，不要求專案重新驗證或修改採用標示。 |

既有的 `v0.0`、`v0.1`、`v0.2` 分別視為 `v0.0.0`、`v0.1.0`、`v0.2.0` 的歷史簡寫，不回溯改名。未來若發布 patch，應建立新的完整版本檔，例如 `ProjectSchema-v0.2.1.md`；已發布版本仍不得就地覆寫。

專案 README 與 `PROJECT-LIST.md` 使用 `vMAJOR.MINOR` 記錄所採用的相容系列，例如 `Project Schema : v0.2`。需要精確稽核時，應在 audit、驗證證據或同步紀錄中另記實際檢查的完整 revision，例如 `v0.2.1`。

Feedback、case study、登記表或其他治理紀錄的狀態校正，如果沒有修改正式 ProjectSchema 規則，不構成版本發布。是否升版應依變更對專案義務與合規判定的影響決定，而不是依修改檔案數量決定。

### 版本發布與同步判定

1. 先判斷變更是否修改正式 ProjectSchema 規則；若否，只作治理紀錄維護。
2. 若修改正式規則，判斷屬於 `PATCH`、`MINOR` 或 `MAJOR`，並建立新版本檔，不覆寫舊版。
3. `MAJOR` 或 `MINOR` 發布時，必須建立 `06-schema-sync/` 通知，列出變更、適用條件、受影響專案、必要動作與完成證據。
4. `PATCH` 可記錄修訂摘要，但不得將既有專案標記為 `needs-review`。
5. 只有確認受影響且尚未完成相容性檢查的專案，才標記為 `needs-review`；不得因版本發布而機械式標記所有專案。
6. 同步完成後，更新 `PROJECT-LIST.md` 的採用系列、最後驗證日期、驗證狀態與證據連結。

## 收納邊界

ProjectSchema 只保存：

- 治理規範與流程文件。
- ProjectSchema 版本採用登記。
- 跨專案回饋與修訂建議。
- 整改案例、決策紀錄與稽核紀錄。
- 可重複使用的檢查清單與範本。

ProjectSchema 不保存：

- 各專案的工具程式、測試程式、driver、installer、DLL、執行檔。
- 各專案的 release package、firmware binary、壓縮備份、build output。
- 各專案的客戶文件、vendor SDK、外部原始資料。
- 各專案的 log、runtime cache、個人 IDE 狀態或暫存檔。
- 為了整理方便而搬出的專案檔案本體。

上述內容應留在原專案、原專案指定 artifact storage，或 Project Owner 指定的位置。ProjectSchema 只記錄治理判斷、路徑、版本、checksum、用途與決策。

## 目錄配置

ProjectSchema 是治理中心，其內容本身就是治理流程的產出，因此一級目錄依治理流程編號：規範 → 導入範本 → 回饋 → 案例 → 草案 → 同步。一般專案的一級目錄則依內容分類編號，見下節「專案目錄與命名規則」。

```text
ProjectSchema/
|-- README.md
|-- PROJECT-LIST.md
|-- 01-releases/
|   `-- ProjectSchema-vMAJOR.MINOR.PATCH.md
|-- 02-templates/
|-- 03-project-feedback/
|   |-- <project-folder>/
|   `-- cross-project/
|-- 04-case-studies/
|   `-- <project-folder>/
|-- 05-drafts/            (有內容時才建立)
`-- 06-schema-sync/
    `-- vMAJOR.MINOR.PATCH-sync-notice.md
```

| 路徑 | 用途 |
|---|---|
| `PROJECT-LIST.md` | 採用 ProjectSchema 的專案登記與驗證狀態。 |
| `01-releases/` | 正式發布的治理規範。`ProjectSchema-v1.0.1.md` 為目前版本；`v1.0.0`、`v0.3.0`、`v0.2`、`v0.1`、`v0.0` 為歷史發布版，供仍採用該系列的專案追溯。已發布檔案不得覆寫。 |
| `02-templates/` | 可複用的 intake、feedback、`PROJECT-FILE.md`、Vendor Resources 與 migration 範本。 |
| `03-project-feedback/` | 從各專案整改、導入或事故中回收的規範修訂建議；跨專案提案放在 `cross-project/`。 |
| `04-case-studies/` | 只保存治理案例、audit、整改計畫與決策紀錄；不得放入專案 artifact。 |
| `05-drafts/` | 下一版規範草案；草案發布後移入 `01-releases/`。目前無內容，未建立。 |
| `06-schema-sync/` | ProjectSchema 升版時給既有專案的同步通知與相容性檢查清單。 |

## 專案目錄與命名規則

自 v1.0.0 起，所有專案的一級目錄與命名規則為正式規範，以目前版本本文為準：

- 一級目錄：[`ProjectSchema-v1.0.1.md`](01-releases/ProjectSchema-v1.0.1.md) 第 10 節「Project Layout：序號內容分類目錄」。
- 命名規則：同檔第 4.5 節。
- 既有專案遷移：同檔第 10.3 節與 [`02-templates/project-layout-migration.md`](02-templates/project-layout-migration.md)。

一級目錄依**內容分類**切分，同一序號在所有專案代表同一類資料：

| 序號目錄 | 內容分類 |
|---|---|
| `01-management/` | 專案管理與決策 |
| `02-requirements/` | 需求與規格 |
| `03-hardware/` | 專案硬體真相 |
| `04-vendor-resources/` | 日常 Vendor 工作集（payload 不進 Git） |
| `05-firmware/` | Firmware source |
| `06-verification/` | 驗證與品質證據 |
| `07-releases/` | 正式版本與交付 |
| `08-software/` | 專案自行開發的軟體，每個應用程式一個 `<app-name>/` |
| `09-design/` | 技術設計：architecture、FSM、protocol、engineering notes |

ProjectSchema 本身遵循第 4.5 節的命名規則；一級目錄依治理流程編號，是治理中心的特例。

## 修訂循環

1. 專案導入 ProjectSchema。
2. 專案執行 intake、audit 或整改。
3. 將可泛化的問題寫入 `03-project-feedback/`。
4. 檢討後更新 ProjectSchema 規範或產生新版草案。
5. 使用 `PROJECT-LIST.md` 回查受影響專案。
6. 重新驗證相容性並更新採用狀態。

## Design Philosophy

- ProjectSchema 是所有專案共同遵循的治理標準。
- 每個專案應盡可能遵循 ProjectSchema。
- 若專案因特殊需求無法遵循，應提出回饋，而不是自行建立互不相容的新規則。
- ProjectSchema 經檢討後修正，並發行新版本，再由後續專案持續驗證。

## Version

ProjectSchema 採用版本管理。

每個專案應於自己的 `README.md` 中明確標示：

```text
Project Schema : v1.0
```

ProjectSchema 的規範定義於：

```text
01-releases/ProjectSchema-vMAJOR.MINOR.PATCH.md
```

既有 `ProjectSchema-v0.0.md`、`ProjectSchema-v0.1.md`、`ProjectSchema-v0.2.md` 為歷史兩段式檔名；自 `ProjectSchema-v0.3.0.md` 起使用完整三段式檔名。不同 `MAJOR.MINOR` 系列間的規範可能不同，專案可依需求逐步升級；同系列 `PATCH` 不改變採用義務。

## Project Audit

Codex 依據 ProjectSchema 對專案進行 audit。

Audit 包含：

- 不符合 ProjectSchema 的項目。
- 建議調整的專案內容。
- 建議修正的 ProjectSchema。

Audit 不直接修改專案。Project Owner 負責決定修改 Project、修改 ProjectSchema，或維持現有版本。

## Project List

所有完成導入、audit 或整改的專案，均應登錄於 `PROJECT-LIST.md`。

Project List 用於：

- 記錄 Project 所採用的 ProjectSchema 版本。
- 記錄 Project 驗證狀態。
- 作為後續 ProjectSchema 修訂的驗證依據。

ProjectSchema 的每次版本更新，均應以 `PROJECT-LIST.md` 中的專案重新檢視其相容性。
