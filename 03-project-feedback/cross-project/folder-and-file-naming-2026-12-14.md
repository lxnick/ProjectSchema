# Folder and File Naming Convention Feedback

Date: 2026-12-14
Project ID: cross-project governance
Feedback status: proposed for a future MINOR release
Source: ProjectSchema 自身目錄整改；命名風格參考 AmebaPro2 Product Root（`amebapro2_fw`）

## Problem observed

ProjectSchema 目前沒有定義專案內的資料夾與檔案命名方式，各專案和 ProjectSchema 自己都出現混用：

- 同一專案的 Project ID 與目錄名稱不一致，例如 `gamepad_32f247` 與 `gamepad-32f247/`。
- 目錄名稱大小寫與分隔符號混用，例如 `POC_Inductance_KB/`、`ble_6axis_imu/`。
- 檔名混用 PascalCase 與 lower-kebab，例如 `Audit-Report.md` 與 `document-classification-2026-09-02.md`。
- 一級目錄沒有固定順序，使用者難以依生命週期找到資料。

AmebaPro2 Product Root 採用 `NN-lower-kebab` 一級目錄與 lower-kebab 檔名，Project Owner 回饋此風格最容易查找。

## Proposed guidance

1. 一級目錄使用 `NN-lower-kebab`，兩位數序號依該 workspace 的生命週期排列。
2. 序號代表固定角色。沒有內容的目錄可以不建立，但不得因此重新編號；已退役的序號不得重複使用。
3. 二級以下目錄使用 `lower-kebab`，不加序號。
4. 以 Project ID 為名的目錄，名稱由 Project ID 轉換：全部小寫，`_` 改為 `-`。Project ID 是 GitHub repository 等外部系統的識別字，本規則不要求修改 Project ID。
5. 一般文件使用 `lower-kebab.md`；有日期的紀錄使用 `<topic>-YYYY-MM-DD.md`；依時間排序的證據目錄使用 `YYYY-MM-DD-<topic>/`。
6. 根目錄只保留少數全大寫入口檔：`README.md`、`PROJECT-FILE.md`、`PROJECT-LIST.md`、`CLAUDE.md`、`AGENTS.md`。
7. 識別字型檔名保留原樣：ProjectSchema 版本檔、廠商原始檔名、工具或語言生態要求的檔名。
8. 路徑只使用 ASCII 小寫字母、數字與 `-`。
9. 每個一級目錄提供 `README.md` 說明用途與收納邊界。
10. 原始碼樹依其語言或工具生態慣例命名，不套用本規則。

本提案與 [product-root-path-and-layout-2026-11-09.md](product-root-path-and-layout-2026-11-09.md) 互補：該提案定義 Firmware Product Root 的固定一級入口（`01-management` 至 `07-releases`），本提案定義所有 workspace 通用的命名方式。

## Interim handling

- ProjectSchema 自 2026-12-14 起依本提案整理自身目錄，作為第一個實作範例。
- 在納入正式版本前，本提案對其他專案只是建議，不構成合規義務，也不得據此將專案標記為 `needs-review`。
- 既有專案的不合規路徑可標記為 `legacy`，於後續整改時逐步調整；改名前應先盤點外部引用。

## Validation required

在提升為正式規範前，至少應由以下專案驗證：

- 一個 Firmware Product Root（例如 AmebaPro2）：確認一級序號足以表達產品生命週期。
- 一個非 Firmware 專案：確認同一套命名方式在不同類型專案可用，或需要不同的一級目錄清單。
- 一次既有專案改名：確認外部引用盤點、Git rename 追蹤與回復程序可行。

## ProjectSchema impact

若驗證通過，此提案會新增專案命名要求，屬於 MINOR 版本變更，不得回寫已發布的 v0.3.0。
