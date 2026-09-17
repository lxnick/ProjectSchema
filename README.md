# ProjectSchema

ProjectSchema 是專案治理規範中心，用來保存跨專案共用的目錄規劃、整改流程、採用登記、回饋與案例紀錄。

它不是任何單一專案的備份區，也不替各專案保存 artifact。

## 固定入口

目前通用規則檔固定放置於本目錄：

```text
ProjectSchema-v0.2.md
```

所有其他專案進行 intake、audit、整理與整改時，應以此檔案作為通用規則來源，避免誤用 `C:\Project` 根目錄或其他專案中的暫存版本。

歷史版本應保留，不得就地覆寫已發布版本。若規則內容有實質變更，應新增 `ProjectSchema-vX.Y.md`，並在 `PROJECT-LIST.md` 與 `schema-sync/` 中標記受影響專案的同步狀態。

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

```text
ProjectSchema/
|-- README.md
|-- ProjectSchema-v0.2.md
|-- ProjectSchema-v0.1.md
|-- ProjectSchema-v0.0.md
|-- PROJECT-LIST.md
|-- case-studies/
|   `-- <project-id>/
|-- project-feedback/
|   `-- <project-id>/
|-- schema-sync/
`-- templates/
```

| 路徑 | 用途 |
|---|---|
| `ProjectSchema-v0.2.md` | 目前治理規範與整改規則。 |
| `ProjectSchema-v0.1.md` | 歷史發布版，供仍採用 v0.1 的專案追溯。 |
| `ProjectSchema-v0.0.md` | 歷史發布版，供仍採用 v0.0 的專案追溯。 |
| `PROJECT-LIST.md` | 採用 ProjectSchema 的專案登記與驗證狀態。 |
| `project-feedback/` | 從各專案整改、導入或事故中回收的規範修訂建議。 |
| `case-studies/` | 只保存治理案例、audit、整改計畫與決策紀錄；不得放入專案 artifact。 |
| `schema-sync/` | ProjectSchema 升版時給既有專案的同步通知與相容性檢查清單。 |
| `templates/` | 可複用的 intake、feedback、case study 範本。 |

## 修訂循環

1. 專案導入 ProjectSchema。
2. 專案執行 intake、audit 或整改。
3. 將可泛化的問題寫入 `project-feedback/`。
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
Project Schema : v0.2
```

ProjectSchema 的規範定義於：

```text
ProjectSchema-vX.Y.md
```

不同版本間的規範可能不同，專案可依需求逐步升級。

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
