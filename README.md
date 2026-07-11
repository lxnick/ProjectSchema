# ProjectSchema

## ProjectSchema Rule File

目前專案整改規則檔固定放置於本目錄：

```text
ProjectSchema-v0.0.md
```

所有其他專案進行 audit、整理與整改時，應以此檔案作為通用規則來源，避免誤用 `C:\Project` 根目錄或其他專案中的暫存版本。

注意：`ProjectSchema` 只保存規則、audit 報告、整改計畫、決策清單與執行紀錄；不得存放被整改專案的工具程式、壓縮備份、release、artifact、客戶文件或其他專案檔案本體。

ProjectSchema 定義專案的組織方式、文件結構與基本規範。

目的為建立一致的 Project Standard，使 Project Owner 與 AI（Codex、Claude、ChatGPT...）能快速理解專案、取得所需資訊，並協助專案長期維護。

## Design Philosophy
- ProjectSchema 是所有專案共同遵循的標準。
- 每個專案應盡可能遵循 ProjectSchema。
- 若專案因特殊需求無法遵循，應提出 Issue，而不是自行建立新的規則。
- ProjectSchema 經檢討後修正，並發行新版本，再由後續專案持續驗證。

## Version

ProjectSchema 採用版本管理。

每個專案應於 `README.md` 中明確標示：

```text
Project Schema : v0.1.0
```

ProjectSchema 的規範定義於：

```text
ProjectSchema-vX.Y.md
```

不同版本間的規範可能不同，專案可依需求逐步升級。

## Project Audit

Codex 依據 ProjectSchema 對專案進行 Audit。

Audit 包含：

- 不符合 ProjectSchema 的項目
- 建議調整的專案內容
- 建議修正的 ProjectSchema

Audit 不直接修改專案。

Project Owner 負責決定：

- 修改 Project。
- 修改 ProjectSchema。
- 或維持現有版本。

## Project List

所有完成 Audit 的專案，均應登錄於 `PROJECT-LIST.md`。

Project List 用於：

- 記錄 Project 所採用的 ProjectSchema 版本。
- 記錄 Project 驗證狀態。
- 作為後續 ProjectSchema 修訂的驗證依據。

ProjectSchema 的每次版本更新，均應以 `PROJECT-LIST.md` 中的專案重新檢視其相容性。
