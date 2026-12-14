# ProjectSchema v1.0 Layout Migration Feedback

## 基本資訊

- Project ID: `POC_Inductance_KB`
- Project Root: `C:\Project\POC_Inductance_KB`
- Repository Root: 外層 Project Root 為 Git repository；Firmware 為獨立 repository `05-firmware/`
- 回饋日期: 2026-12-14
- ProjectSchema 版本: v1.0.0
- 回饋來源: v1.0 第一個遷移專案的 phase A（文件）與 phase B（Firmware、SDK、Toolchain）
- 相關 migration phase / 規則章節: v1.0.0 第 4.5 節命名規則、第 10.1 節 Vendor Resources、第 10.3 節既有專案遷移；`02-templates/project-layout-migration.md`
- 執行狀態: continuing（phase A、B 完成；實機 flash 待測試台恢復）

## 問題描述

遷移本身可依 v1.0.0 完成，但有五處規範沒有明確說明，執行時需要 Project Owner 臨時決定。這些情況在其他專案也會出現。

### F1. 文件 ID 檔名是否屬於識別字型檔名

原 `TestPlan/` 的文件以 task 或文件 ID 命名，例如 `KEYBOARD-SPEC-v1.8.md`、`PWR-02-SLEEP-WAKE-TEST-PLAN.md`、`REG-01-DTM-RF-TEST-MODE.md`。Firmware 的程式註解、script 註解、commit message 與 agent 指示（`05-firmware/CLAUDE.md`）都以文件名稱引用，並規定「檔名帶版本號，讀版本號最大的那份」。

第 4.5 節要求一般文件使用 `lower-kebab.md`，識別字型檔名只列舉「ProjectSchema 版本檔、廠商原始檔名、`Cargo.toml`」。若照字面改為小寫，會破壞跨 repository 的名稱引用。Codex／Claude 協作通道 `CLAUDE-HANDOFF.md`、`CODEX-HANDOFF.md` 也是同樣情況。

暫行處置：保留原檔名，在遷移紀錄註明理由。

### F2. Vendor Resources 子目錄名稱與既有路徑契約衝突

第 10.1 節建議 `04-vendor-resources/soc/<vendor>/<soc>/sdk/`、`tools/` 等結構。本專案 Firmware 的 build 已經以 `VENDOR_RESOURCES_ROOT` 為契約：`$(VENDOR_RESOURCES_ROOT)/SDK/...`、`%VENDOR_RESOURCES_ROOT%\Toolchain\...`，並寫在 dependency manifest 與 resolver script。

若改成建議結構，需要同時修改 Makefile、`build.bat`、resolver、manifest 的 logical path，而且 ARM GCC toolchain 不屬於任何單一 SoC vendor，無法自然放進 `soc/<vendor>/<soc>/`。

暫行處置：`SDK/`、`Toolchain/` 保留原名，整個移入 `04-vendor-resources/`，讓 `VENDOR_RESOURCES_ROOT` 改指向 `04-vendor-resources`。契約不變，只修改 fallback 路徑。

### F3. 歷史紀錄中的舊路徑是否要更新

Archival log、intake inventory、舊版 migration record 與 handoff 的過去條目記錄了當時的路徑。規範沒有說明遷移時是否要回溯修改。

暫行處置：歷史紀錄維持原寫法，由新的 migration record 提供 path map 對照；只更新現行規則、指引與連結。Markdown 連結一律依 path map 重算，以保持可點擊。

### F4. 路徑引用盤點漏掉「依路徑綁定的外部狀態」

範本的 `Referenced by` 清單涵蓋 build script、CI、文件與 agent 設定檔，但沒有涵蓋不在 repository 內、以目錄路徑為鍵的外部狀態，例如：

- agent session 的工作目錄，以及依專案路徑保存的 agent 記憶；
- IDE workspace、捷徑、排程工作；
- 其他 repository 以絕對路徑引用本專案檔案（本次實際發生於 `FirmwareFramework/tools/README.md`）。

Firmware repository 改名為 `05-firmware/` 後，這些項目不會報錯，但會靜默失效。

### F5. Build 驗證環境需要記錄

Firmware build 依賴 Git Bash 提供的 `sh`、`cat`。在未載入這些工具的 shell 中執行會在 SDK `rules.mk` 失敗，症狀看起來像路徑遷移錯誤。第 10.3 節要求搬移後驗證 build，但沒有要求記錄驗證時的執行環境，後續專案容易誤判。

## 預期與實際結果

- 預期行為: 依 v1.0.0 條文即可判定上述情況，不需臨時決策。
- 實際結果: F1、F2、F3 需要 Project Owner 決定；F4 在實作中才發現外部 repository 引用；F5 第一次 build 失敗後才確認是環境問題。
- 是否可安全繼續: 是；暫行處置已記錄並驗證。
- 繼續執行的風險: 低。若其他專案照字面套用 F1、F2，可能破壞 build 或跨 repository 引用。

## 證據與可回復狀態

- 已完成的安全檢查: 遷移前後 Markdown 壞連結皆為 0；4 個 target 在 fallback 與 `VENDOR_RESOURCES_ROOT` 兩種定位下 clean build 通過，size 一致；resolver `Show-ExternalResources` 全部可解析。
- 備份 / rollback 狀態: 文件以 `git mv` 搬移；Firmware 為資料夾改名，history 與 remote 不變；所有變更皆為獨立 commit，尚未 push。
- 專案內證據路徑或精簡摘要: POC `01-management/projectschema-v1.0-migration.md`；POC commit `ab08c71`、`95e5606`；Firmware commit `726e809`、`137001b`。
- 不得附加或複製的 artifact / restricted payload: SDK、Toolchain、`local-artifacts/` 內容未複製。

## 可泛化規則

五點都可形成跨專案規則。凡是有 task ID 文件、既有 vendor 路徑契約、跨 repository 引用或特殊 build shell 的專案都會遇到。BLE-6axis-Imu（`pc-logger`、agent skills）與 gamepad-32f247（`tools-src/`、多個工具目錄）預期會再遇到 F1、F3、F4。

## 建議修訂

1. **第 4.5 節**：識別字型檔名增列「文件 ID 或 task ID 檔名，以及被程式、script、agent 指示以名稱引用的協作檔名」。條件是專案在 README 或 migration record 說明命名慣例。
2. **第 10.1 節**：`04-vendor-resources/` 的 `soc/`、`ic/`、`modules/` 結構改為「新建專案的建議」。既有專案若已有以 `VENDOR_RESOURCES_ROOT` 定義的路徑契約，可保留原有子目錄名稱，前提是 dependency manifest 記錄邏輯路徑。另外為跨 vendor 的通用工具（例如 ARM GCC）提供位置，例如 `toolchains/`。
3. **第 10.3 節**：新增「歷史紀錄維持原寫法，由 migration record 的 path map 對照；Markdown 連結依 path map 重算」。
4. **`project-layout-migration.md` 第 5 節**：`Referenced by` 增列 agent session 工作目錄與記憶、IDE workspace、捷徑、排程，以及其他 repository 的絕對路徑引用。遷移前應以 `C:\Project` 層級搜尋專案路徑。
5. **`project-layout-migration.md` 第 8、10 節**：build 驗證紀錄須註明執行 shell 與必要工具（例如 Git Bash），並保存 target、定位方式與產出 size。

## 需要治理回覆的決策

1. 上述修訂屬於 PATCH（只釐清既有規則，不增加義務）還是 MINOR？建議第 1、3、4、5 點以 PATCH `v1.0.1` 發布；第 2 點若只放寬既有建議，也可列 PATCH。
2. 跨 vendor 工具的位置，要在 `04-vendor-resources/` 下正式配一個子目錄名稱，還是交由專案決定並記錄在 manifest？

## 影響範圍

- 專案: `ble_6axis_imu`、`gamepad_32f247`、`amebapro2_fw`（尚未遷移，可直接受益）；`POC_Inductance_KB`（暫行處置需與最終決策一致）。
- 流程: v1.0 遷移、path map、build 驗證。
- 目錄慣例: `04-vendor-resources/` 子目錄、文件 ID 檔名。

## 決策狀態

- 狀態: accepted
- 決策人: Nick（Project Owner）
- 決策日期: 2026-12-14
- 對應 ProjectSchema 版本: 回饋基於 v1.0.0；納入 v1.0.1（PATCH）
- 暫行處置: 依上方 F1–F5 暫行處置執行；其他專案遷移時可比照，並在各自 migration record 註明。
- 受影響專案: `ble_6axis_imu`、`gamepad_32f247`、`amebapro2_fw`、`POC_Inductance_KB`
- 後續同步要求: PATCH 發布，不需重新驗證；POC 的暫行處置已符合 v1.0.1。

## 治理回覆（2026-12-14）

1. 五點全部接受，以 PATCH `v1.0.1` 發布；不新增專案義務，不將任何專案標記為 `needs-review`。
2. 跨 vendor 工具正式配置為 `04-vendor-resources/toolchains/<tool>-<version>/`。只服務單一 SoC 的工具仍放 `soc/<vendor>/<soc>/tools/`。
3. `soc/`、`ic/`、`modules/`、`toolchains/` 分層維持為新建工作集的建議；既有路徑契約可保留原子目錄名稱（POC 的 `04-vendor-resources/SDK/`、`Toolchain/` 符合）。
4. `02-templates/project-layout-migration.md` 已同步更新 `Referenced by` 盤點範圍、識別字型檔名、歷史紀錄與 build 紀錄要求。
