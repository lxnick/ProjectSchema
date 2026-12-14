# Folder and File Naming Convention Feedback

Date: 2026-12-14
Project ID: cross-project governance
Feedback status: accepted — incorporated into ProjectSchema v1.0.0 (MAJOR)
Source: ProjectSchema 自身目錄整改；命名風格參考 AmebaPro2 Product Root（`amebapro2_fw`）

## Problem observed

ProjectSchema 目前沒有定義專案內的資料夾與檔案命名方式，各專案和 ProjectSchema 自己都出現混用：

- 同一專案的 Project ID 與目錄名稱不一致，例如 `gamepad_32f247` 與 `gamepad-32f247/`。
- 目錄名稱大小寫與分隔符號混用，例如 `POC_Inductance_KB/`、`ble_6axis_imu/`。
- 檔名混用 PascalCase 與 lower-kebab，例如 `Audit-Report.md` 與 `document-classification-2026-09-02.md`。
- 一級目錄的切分方式與序號意義沒有跨專案一致，使用者換一個專案就要重新找資料。

AmebaPro2 Product Root 採用 `NN-lower-kebab` 一級目錄與 lower-kebab 檔名，Project Owner 回饋此風格最容易查找。

## Proposed guidance

1. 一級目錄使用 `NN-lower-kebab`，依**內容分類**切分，而非依專案生命週期或工作階段。分類回答「這份資料是什麼」，例如 audit 不論在哪個階段產生都歸 management。
2. 同一序號在所有專案代表同一內容分類，沿用 v0.3.0 Firmware Product Workspace 的 `01-management` 至 `07-releases`。沒有該類內容的專案不建立該目錄，但不得因此重新編號；已退役的序號不得重複使用，也不得挪用既有序號表示不同分類。
3. 二級以下目錄使用 `lower-kebab`，不加序號。
4. 以 Project ID 為名的目錄，名稱由 Project ID 轉換：全部小寫，`_` 改為 `-`。Project ID 是 GitHub repository 等外部系統的識別字，本規則不要求修改 Project ID。
5. 一般文件使用 `lower-kebab.md`；有日期的紀錄使用 `<topic>-YYYY-MM-DD.md`；依時間排序的證據目錄使用 `YYYY-MM-DD-<topic>/`。
6. 根目錄只保留少數全大寫入口檔：`README.md`、`PROJECT-FILE.md`、`PROJECT-LIST.md`、`CLAUDE.md`、`AGENTS.md`。
7. 識別字型檔名保留原樣：ProjectSchema 版本檔、廠商原始檔名、工具或語言生態要求的檔名。
8. 路徑只使用 ASCII 小寫字母、數字與 `-`。
9. 每個一級目錄提供 `README.md` 說明用途與收納邊界。
10. 原始碼樹依其語言或工具生態慣例命名，不套用本規則。

本提案與 [product-root-path-and-layout-2026-11-09.md](product-root-path-and-layout-2026-11-09.md) 互補：該提案定義 Firmware Product Root 的路徑與固定一級入口，本提案定義命名方式，並明確一級目錄的意義是內容分類（Project Owner 2026-12-14 確認），不是生命週期階段。

### 08-software（Project Owner 2026-12-14 確定配號）

v0.3.0 只定義 `01` 至 `07`。專案自行開發的 PC／host／mobile 軟體統一放在 `08-software/`，每個應用程式一個子目錄，例如 `08-software/pc-logger/`。build output、installer 與 release package 不放在這裡；廠商工具放 `04-vendor-resources/`。軟體若是獨立且不在本機路徑下的 Git repository，比照 `05-firmware/` 放入口指引。

已知遷移對象：BLE-6axis-Imu 的 `pc-logger/`（目前在專案根目錄）。

ProjectSchema 自身是治理中心，一級目錄依治理流程編號（`01-releases` 至 `06-schema-sync`），屬於 ProjectSchema 的特例，不作為一般專案的分類範本。

## Interim handling

- ProjectSchema 自 2026-12-14 起依本提案整理自身目錄，作為第一個實作範例。
- 在納入正式版本前，本提案對其他專案只是建議，不構成合規義務，也不得據此將專案標記為 `needs-review`。
- 既有專案的不合規路徑可標記為 `legacy`，於後續整改時逐步調整；改名前應先盤點外部引用。

## Validation required

在提升為正式規範前，至少應由以下專案驗證：

- 一個 Firmware Product Root（例如 AmebaPro2）：確認 `01` 至 `07` 內容分類足以涵蓋實際資料，沒有無處可放的檔案。
- 一個有自行開發軟體的專案（例如 BLE-6axis-Imu 的 `pc-logger/` 遷入 `08-software/pc-logger/`）：確認 `08-software/` 的收納與排除邊界可行，並驗證 agent skill、腳本與文件中的路徑引用都已更新。
- 其他尚未配號的分類（例如 documentation）由第一個需要的專案提出。
- 一個非 Firmware 專案：確認同一套命名方式在不同類型專案可用，或需要不同的一級目錄清單。
- 一次既有專案改名：確認外部引用盤點、Git rename 追蹤與回復程序可行。

## ProjectSchema impact

原評估為 MINOR；最終因要求既有專案遷移，於 v1.0.0（MAJOR）發布，未回寫已發布的 v0.3.0。

## Decision（2026-12-14）

Project Owner 決定不等待其他專案先行驗證，直接將本提案與 `08-software/`、新增的 `09-design/` 納入 ProjectSchema v1.0.0。因要求所有專案遷移，依版本政策列為 MAJOR。上方 Validation required 改由 v1.0.0 同步過程驗證，第一個遷移專案為 `POC_Inductance_KB`；遷移中發現的問題以新 feedback 回報，必要時發布 v1.0.x PATCH 或 v1.1.0。
