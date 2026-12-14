# Product Root Path Naming and Layout Feedback

Date: 2026-11-09
Project ID: cross-project firmware governance
Feedback status: accepted (partially) — incorporated into ProjectSchema v1.0.0

## Problem observed

ProjectSchema v0.3.0 定義了 Product Root、Firmware repository 與 Vendor Resources 的責任邊界，但沒有完整定義 Product Root filesystem name，也沒有提供從既有單一 repository root 遷移至固定產品生命週期入口的通用作法。

若 ProjectSchema 保存特定專案的 runbook，規範會混入單一專案路徑、狀態與決策，違反治理標準應保持可泛化的精神。ProjectSchema 應提供通用 migration template，由各專案在自己的治理空間產生 project-specific plan 與結果。

## Proposed guidance

1. 新 Product Root 使用 `C:\Project\<lower-kebab-name>`，不增加 `-product-root` 後綴。
2. Product Root 固定提供 `01-management`、`02-requirements`、`03-hardware`、`04-vendor-resources`、`05-firmware`、`06-verification`、`07-releases`。
3. `05-firmware` 是本機固定 Git 入口；新 GitHub repository 建議命名 `<lower-kebab-name>-firmware`。
4. Project ID 與 filesystem slug 可以不同，但必須明確映射。
5. 既有不合規路徑標記為 `legacy`；驗證完成前不為命名一致強制改名。
6. ProjectSchema 保存通用 migration template、完成條件與回饋格式；特定專案保存自己的 inventory、path map、rollback、決策、執行 log 與驗證結果。

## Validation required

在提升為正式規範前，至少應由一個仍有實體裝置、可執行 build／flash／最低功能測試的 Firmware 專案驗證：

- 固定一級入口是否足以表達實際資料。
- Firmware Git history、remote 與 CI 能否在 `05-firmware` 邊界保持可用。
- Vendor Resources 工作集、備存索引與 dependency manifest 是否能復原環境。
- Product Root metadata 位於 Git 外時的備份、責任與版本控制方式。

## ProjectSchema impact

若驗證通過，此提案會新增 Product Root 命名與固定內部路徑要求，屬於 MINOR 版本變更，不得回寫已發布的 v0.3.0。

## Decision（2026-12-14）

納入 v1.0.0：固定一級入口（擴充為 `01`–`09` 並適用所有專案）、Project ID 與目錄名稱映射、legacy 標記、通用 migration template（`02-templates/project-layout-migration.md`）、新 Project Root 建議 lower-kebab 且不加 `-product-root` 後綴。

未納入正式規範：GitHub Firmware repository 命名 `<lower-kebab-name>-firmware` 僅保留為範本建議；Project ID 與 GitHub repository 名稱相關，既有 repository 不改名。`05-firmware` 不強制為獨立 Git repository，Project Root 本身是 Git repository 也合規。
