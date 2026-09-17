# Project Intake Checklist

此清單用於正式 audit 或整改前，確認專案根目錄、來源資料與 Git 邊界。未完成 intake 前，不應移動、刪除或重新分類專案檔案。

## P0 Root Confirmation

- [ ] 已確認絕對專案根路徑。
- [ ] 已確認該路徑不是空目錄、錯誤 workspace、暫存目錄或同名替身。
- [ ] 已記錄目前 git repository 狀態。
- [ ] 已確認是否存在遠端 repository。

## Source Evidence

- [ ] 已區分原始收到資料與專案整理後 canonical 文件。
- [ ] 已標記客戶提供文件。
- [ ] 已標記 vendor 提供文件或 SDK。
- [ ] 已標記 email、對話紀錄、交付壓縮包與展開目錄的關係。
- [ ] 廠商或客戶交付若同時包含壓縮檔與解壓內容，已記錄原始壓縮檔的保存位置與 checksum。
- [ ] 解出的文件已依類型規劃歸檔位置，不長期留在 Temp、下載目錄或專案 root。

## Project File Index

- [ ] 已建立或規劃 `PROJECT-FILE.md`。
- [ ] 已索引常用規格、datasheet、manual、開發板文件與工具說明。
- [ ] 已索引重要封存包、artifact index 或外部 artifact 保存入口。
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
- 同名或相似專案目錄超過一個。
