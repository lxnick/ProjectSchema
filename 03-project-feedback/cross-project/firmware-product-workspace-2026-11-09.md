# Firmware Product Workspace 與 Vendor Resources 回饋

Date: 2026-11-09
Project ID: cross-project firmware governance
Feedback status: accepted into ProjectSchema v0.3.0

## Problem observed

Firmware 專案需要頻繁取用 SoC 廠商 SDK、燒錄／偵錯工具、IC／模組 datasheet、reference manual 與 application note。若所有內容都放入 Firmware Git，會造成 repository 膨脹、授權與再散布風險；若全部移到遠端 artifact storage，又會降低日常查閱與開發效率。

既有 ProjectSchema 以單一 `project-root` 描述專案，未充分區分供人員瀏覽的 Product Root 與實際由 GitHub 管理的 Firmware repository root，也未定義 Git 外 Vendor Resources 工作集如何與本機 build、GitHub Actions 及備存媒體銜接。

## Accepted guidance

1. Firmware 專案可以使用 `product-root` 與 `firmware-repository-root` 兩層根目錄。
2. `vendor-resources/` 位於 Product Root，與 Firmware repository 同層，實體 payload 不進 Firmware Git。
3. Product Root 保存日常工作集，包括展開 SDK、常用工具與 current datasheet；原始壓縮包、installer 與 historical package 移至備存媒體。
4. 工作區原始包移除前，必須在備存目的端重新驗證 SHA-256，並記錄原始檔名、checksum、媒體識別與相對路徑。
5. Firmware repository 以 dependency manifest 記錄資源 ID、版本、checksum、用途與邏輯相對位置，不提交個人絕對路徑。
6. 本機與 CI 透過 `VENDOR_RESOURCES_ROOT` 或等效設定定位資源；GitHub Actions 使用 self-hosted runner、內部 artifact storage 或核准的 private source，cache 不作為唯一備存。

## ProjectSchema impact

本回饋新增 Firmware Product Workspace Profile，並影響 Project intake、artifact 管理、建議目錄結構、整改驗證、完成標準與輸出文件，因此屬於 MINOR 版本變更，納入 `ProjectSchema-v0.3.0.md`。

## Validation status

規則源自既有 Firmware 專案對 Vendor SDK、工具與文件的實務需求。正式發布後仍需由已登記專案逐案確認 Product Root、Firmware repository、Vendor Resources 工作集與備存流程；不適用的專案應記錄理由，不機械式建立空目錄。
