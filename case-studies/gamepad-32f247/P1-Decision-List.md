# P1 決策清單 - gamepad-32f247

- 目標專案：`C:\Project\gamepad-32f247`
- 更新時間：2026-07-09 18:52:05 +08:00
- 狀態：已依 Project Owner 決策完成 P1 實作並 staging。

## 已確認並執行

| 項目 | 決策 | 執行狀態 |
|---|---|---|
| `Release/release-history.md` | 正式 release 紀錄，保留原路徑並加 ignore 例外 | 已 staging |
| 自製工具 | source/script 分流至 `tools-src/`，binary/runtime 轉 artifact index | 已 staging |
| 外部測試工具 | 工具檔不進 Git，由 `.gitignore` 排除並以 `artifacts-index/tools.md` 記錄 | 已 staging |
| `F7H Manual/` | 客戶操作文件，External 重複內容已整合移除 | 已 staging |
| `document/outgoing-reports/` | 正式發出報告，和接收文件區隔 | 已 staging |
| logs / 重複檔 | 可刪除項目已清理 | 已執行 |

## P1 尚無待確認項

- 後續未決事項移入 P2：artifact storage 位置、release package 管理、是否建立更多 artifact index。
