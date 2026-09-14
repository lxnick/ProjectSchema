# ProjectSchema v0.1 Sync Notice

- 日期：2026-09-14
- 新版本：`ProjectSchema-v0.1.md`
- 前一版本：`ProjectSchema-v0.0.md`
- 狀態：已發布，既有專案需逐案檢查後再升版。

## 升版原因

`v0.1` 將近期專案治理回饋正式納入版本化規範，重點是避免在錯誤根目錄或未分類來源資料上直接整改，並明確區分 ProjectSchema governance record 與各專案 artifact。

## 主要變更

1. 新增 ProjectSchema governance repository 的收納邊界。
2. 新增 `project-feedback/` 規則與回饋狀態。
3. 新增正式 audit 前的 `Project intake` 第零階段。
4. 新增 `docs/source/` 與 source evidence / working copy / canonical / superseded / artifact 角色。
5. 擴充分層文件分類：`docs/product/`、`docs/architecture/`、`docs/hardware/`、`docs/protocol/`、`docs/verification/`、`docs/project/`、`docs/engineering-notes/`。
6. 明確規定正式發出報告需和收到的客戶/供應商文件區隔。

## 受影響專案

| Project ID | 目前採用版本 | 同步狀態 | 必要動作 |
|---|---|---|---|
| `ble_6axis_imu` | v0.0 | needs-review | 檢查既有 `docs/hardware/`、`docs/architecture/`、`docs/verification/`、`docs/engineering-notes/` 是否符合 v0.1 文件責任分類；確認 source evidence 是否需要補登。 |
| `gamepad_32f247` | v0.0 | needs-review | 檢查 `docs/source/` 與 artifact boundary 是否需要補強；firmware source 大範圍搬移仍需 Project Owner 驗證後才可升級為 compliant。 |
| `POC_Inductance_KB` | v0.1 | pending | 取代前專案已移除登記；初次 intake / audit 應直接採用 v0.1，先確認真實專案根目錄、source evidence、confidentiality 與 Git eligibility。 |

## 同步完成條件

專案可升級為 `Project Schema : v0.1` 前，至少需完成：

1. 專案 README 標示 `Project Schema : v0.1`。
2. Project Owner 確認專案根目錄與 source evidence 分類。
3. 若存在外部收到資料，已區分 `docs/source/` 與 canonical 文件。
4. Artifact、工具 binary、release package 未被放入 ProjectSchema。
5. `PROJECT-LIST.md` 已更新最後驗證日期、採用版本與驗證狀態。
