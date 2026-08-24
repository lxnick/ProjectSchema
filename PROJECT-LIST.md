# Project List — ProjectSchema 採用登記

此檔案登記所有依循本 ProjectSchema 的專案。目的是在 ProjectSchema 改版時，能直接倒查哪些專案可能受影響，並作為後續修訂的驗證依據（見 `README.md` 「Project List」段落）。

## 使用方式

- 專案第一次採用 ProjectSchema 時，在下表新增一列並 commit。
- 專案應於自己的 `README.md` 明確標示 `Project Schema : vX.Y.Z`，此表的『採用版本』應與該標示一致。
- ProjectSchema 改版後，專案重新驗證相容性時更新『最後驗證日期』與『驗證狀態』。
- 專案停用或不再遵循時，狀態改為 `retired`，**保留列**以維持歷史，不要刪除。

## 登記表

| Project ID | 專案名稱 | Repository 路徑 | Owner | 採用版本 | 最後驗證日期 | 驗證狀態 | 備註 |
|---|---|---|---|---|---|---|---|
| ble_6axis_imu | BLE 6-Axis IMU Toolset | `C:\Project\BLE-6axis-Imu` | Nick | v0.0 | 2026-08-24 | partial | README 已標示 Project Schema 版本；docs/artifacts-index 結構已大致符合建議目錄（見第 10 節）。已知落差：root 存在 `product/`、`tmp/`（含 `__pycache__` 與一支腳本 `verify_v03_ble.py`）等不在建議 root 清單內的內容，尚未經 Project Owner 確認搬移，未執行 P0-P4 完整整改流程。 |

## 驗證狀態定義

- `compliant` — 已完成對應版本的完整驗證，符合第 13 節整改完成標準。
- `partial` — 已採用並大致遵循，但仍有已知落差待 Project Owner 決定是否處理。
- `pending` — 已登記但尚未驗證。
- `retired` — 不再遵循本 ProjectSchema，保留列供歷史查詢。
