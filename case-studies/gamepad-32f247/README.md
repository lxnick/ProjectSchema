# gamepad-32f247 Case Study

本目錄保存 `gamepad-32f247` 專案依 ProjectSchema 進行 audit、整改與架構重構時產生的治理紀錄。

這些文件是 ProjectSchema 的案例資料，用於回饋規範與驗證流程；本目錄不得放入 `gamepad-32f247` 的工具程式、release package、firmware binary、客戶文件、vendor SDK 或其他專案 artifact。

## 文件清單

| 文件 | 用途 |
|---|---|
| `Audit-Report.md` | 初始 audit 報告。 |
| `P1-Remediation-Plan.md` | P1 Git 邊界整改計畫。 |
| `P1-Decision-List.md` | P1 Project Owner 決策紀錄。 |
| `P1-Git-Boundary-Inventory.md` | P1 Git 邊界盤點。 |
| `P2-Remediation-Plan.md` | P2 release、工具與 artifact 整理計畫。 |
| `P2-Decision-List.md` | P2 Project Owner 決策紀錄。 |
| `Architecture-Review.md` | 專案架構與路徑配置檢討。 |
| `Model-Restructure-Plan.md` | 模範化組織重構計畫。 |
| `Restructure-Workplan.md` | 分階段整改工作計畫。 |
| `Cleanup-Log.md` | 實際執行與驗證紀錄。 |

## 案例狀態

- 主要整改分支：`restructure/model-layout`
- 已完成：文件入口、工具 source 分流、local artifact 邊界、artifact index、Markdown link 與 checksum 檢查。
- 保留限制：firmware source 大範圍搬移需由 Project Owner 驗證後再執行。
- 待回饋：此案例已推動 ProjectSchema 明確區分 governance record、project artifact、tool source 與 external source。
