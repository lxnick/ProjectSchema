# gamepad-32f247 Case Study

本目錄保存 `gamepad-32f247` 專案依 ProjectSchema 進行 audit、整改與架構重構時產生的治理紀錄。

這些文件是 ProjectSchema 的案例資料，用於回饋規範與驗證流程；本目錄不得放入 `gamepad-32f247` 的工具程式、release package、firmware binary、客戶文件、vendor SDK 或其他專案 artifact。

## 文件清單

| 文件 | 用途 |
|---|---|
| `Audit-Report.md` | 初始 audit 報告。 |
| `P1-Remediation-Plan.md` | 已完成；P1 Git 邊界整改歷史計畫。 |
| `P1-Decision-List.md` | 已完成；P1 Project Owner 歷史決策紀錄。 |
| `P1-Git-Boundary-Inventory.md` | 歷史盤點；P1 Git 邊界基準。 |
| `P2-Remediation-Plan.md` | 已完成；P2 release、工具與 artifact 整理歷史計畫。 |
| `P2-Decision-List.md` | 部分待決；P2 Project Owner 決策紀錄與現行未決事項。 |
| `Architecture-Review.md` | 歷史基準；專案架構與路徑配置檢討。 |
| `Model-Restructure-Plan.md` | Phase 1–5 已完成、Phase 6 延後；模範化組織重構計畫。 |
| `Restructure-Workplan.md` | Phase 0–5 已完成、Phase 6 延後；分階段整改工作計畫。 |
| `Cleanup-Log.md` | 現行主要執行與驗證紀錄。 |

## 案例狀態

- 主要整改分支：`restructure/model-layout`
- 已完成：文件入口、工具 source 分流、local artifact 邊界、artifact index、Markdown link 與 checksum 檢查。
- 保留限制：firmware source 大範圍搬移需由 Project Owner 驗證後再執行。
- 待回饋：此案例已推動 ProjectSchema 明確區分 governance record、project artifact、tool source 與 external source。
