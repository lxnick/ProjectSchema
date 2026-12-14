# Project Intake Checklist

此清單用於正式 audit 或整改前，確認 Project Root、repository root、來源資料、Git 邊界與目錄分類差異。未完成 intake 前，不應移動、刪除或重新分類專案檔案。

## P0 Root Confirmation

- [ ] 已分別確認絕對 `project-root` 與 Git repository root（Firmware 專案為 `firmware-repository-root`）；若兩者相同也已記錄。
- [ ] 已確認該路徑不是空目錄、錯誤 workspace、暫存目錄或同名替身。
- [ ] 已記錄 Git repository 狀態（branch、HEAD、working tree 是否乾淨），並確認 Project Root 是否另有版本控制。
- [ ] 已確認是否存在遠端 repository。

## Project Layout

- [ ] 已列出目前一級目錄，並對照 ProjectSchema 第 10 節序號內容分類（`01-management` 至 `09-design`）。
- [ ] 已為每個不符合的一級目錄提出目標序號目錄；無法歸類者已列為待決。
- [ ] 已盤點引用舊路徑的 build script、CI、文件、`PROJECT-FILE.md` 與 agent 設定（`AGENTS.md`、`CLAUDE.md`、`.agents/skills/`、`.claude/skills/`）。
- [ ] 已依 `02-templates/project-layout-migration.md` 建立 path map。

## Vendor Resources

- [ ] 已盤點日常使用的 SoC SDK、燒錄／偵錯工具、IC／模組 datasheet、reference manual 與 application note。
- [ ] `04-vendor-resources/` 的 payload 不進 Git（位於獨立 firmware repository 外，或在 Project Root repository 中被 ignore）；沒有透過 tracked payload、junction 或個人絕對路徑混入 Git。
- [ ] Firmware repository 已建立 dependency manifest，記錄資源 ID、版本、SHA-256、用途與邏輯相對位置。
- [ ] 原始 ZIP、7z、installer 與 historical package 已規劃移至備存媒體，Project Root 只保留日常工作集。
- [ ] 原始包移除工作區副本前，已在備存目的端重新驗證 SHA-256。
- [ ] 備存索引至少記錄原始檔名、SHA-256、備存媒體識別與相對路徑。
- [ ] 本機與 CI 透過 `VENDOR_RESOURCES_ROOT` 或等效設定定位資源，不依賴提交至 Git 的個人絕對路徑。

## Source Evidence

- [ ] 已區分原始收到資料與專案整理後 canonical 文件。
- [ ] 已標記客戶提供文件。
- [ ] 已標記 vendor 提供文件或 SDK。
- [ ] 已標記 email、對話紀錄、交付壓縮包與展開目錄的關係。
- [ ] 廠商或客戶交付若同時包含壓縮檔與解壓內容，已記錄原始壓縮檔的保存位置與 checksum。
- [ ] 解出的文件已依內容規劃歸入對應序號目錄，不長期留在 Temp、下載目錄或專案 root。

## Project File Index

- [ ] 已建立或規劃 `PROJECT-FILE.md`。
- [ ] 已索引常用規格、datasheet、manual、開發板文件與工具說明。
- [ ] 已索引重要封存包、artifact index 或外部 artifact 保存入口。
- [ ] 已索引常用 Vendor Resources 與原始包備存入口。
- [ ] `PROJECT-FILE.md` 使用專案內相對連結。
- [ ] 文件搬移、改名、移出 Git 或改由 artifact 管理後，已同步更新 `PROJECT-FILE.md`。

## File Metadata

每個待判斷檔案至少應記錄：

- 原始路徑與目前路徑。
- 檔案類型。
- 來源與 owner。
- 版本或日期。
- SHA-256。
- 可讀性狀態: readable / partial / protected / corrupt / unsupported。
- 機密性與再散布限制。
- Git eligibility。
- canonical role: source evidence / working copy / canonical / superseded / artifact。
- archive relationship。

## Stop Conditions

遇到下列情況應暫停整改並請 Project Owner 確認：

- 專案根目錄與使用者描述不一致。
- 檔案可能是唯一副本。
- 檔案含客戶、供應商或機密資料，但尚未判斷可否進 Git。
- 壓縮包與展開目錄無法判斷何者為 canonical。
- 常用文件或工具入口已歸檔但無法建立有效相對連結。
- 備存目的端 checksum 尚未驗證，或原始包無法由索引定位取回。
- 同名或相似專案目錄超過一個。
