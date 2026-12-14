# Project List — ProjectSchema 採用登記

此檔案登記所有依循本 ProjectSchema 的專案。目的是在 ProjectSchema 改版時，能直接倒查哪些專案可能受影響，並作為後續修訂的驗證依據（見 `README.md` 「Project List」段落）。

## 使用方式

- 專案第一次採用 ProjectSchema 時，在下表新增一列並 commit。
- 專案應於自己的 `README.md` 明確標示 `Project Schema : vMAJOR.MINOR`，代表採用該相容系列；此表的「採用版本」應與該標示一致。
- 若 audit、同步或合規驗證需要精確重現，應在備註或對應證據文件記錄實際檢查的完整 `vMAJOR.MINOR.PATCH` revision。歷史兩段版本 `vX.Y` 等同 `vX.Y.0`。
- ProjectSchema 改版後，專案重新驗證相容性時更新『最後驗證日期』與『驗證狀態』。
- ProjectSchema 發布 `MAJOR` 或 `MINOR` 更新後，確認受影響但尚未驗證的專案不得直接改採用版本；應先在備註或 `06-schema-sync/` 中標記 `needs-review`。`PATCH` 更新不得改變專案義務或合規判定，因此不要求重新驗證。
- 專案停用或不再遵循時，狀態改為 `retired`，**保留列**以維持歷史，不要刪除。

## 登記表

| Project ID | 專案名稱 | Repository 路徑 | Owner | 採用版本 | 最後驗證日期 | 驗證狀態 | 備註 |
|---|---|---|---|---|---|---|---|
| ble_6axis_imu | BLE 6-Axis IMU Toolset | `C:\Project\BLE-6axis-Imu` | Nick | v0.0 | 2026-09-02 | partial | 已依角色分類 root `product/` 文件至 `docs/hardware/`、`docs/architecture/`、`docs/verification/` 與 `docs/engineering-notes/`，並在 PROJECT.md 定義目錄責任；見 [document-classification-2026-09-02.md](03-project-feedback/ble-6axis-imu/document-classification-2026-09-02.md)。受 v0.1 文件責任分類與 v0.2 `PROJECT-FILE.md` 規則影響，需依同步通知重新檢查後再升版。v1.0.0 MAJOR：needs-review，可直接同步至 v1.0。 |
| gamepad_32f247 | Gamepad 32F247 / AT2526 | `C:\Project\gamepad-32f247` | Nick | v0.0 | 2026-09-14 | partial | 已完成 P1-P5 模範化組織重構，主要分支為 `restructure/model-layout`；案例紀錄見 [04-case-studies/gamepad-32f247](04-case-studies/gamepad-32f247/README.md)。受 v0.1 Project intake、source evidence、artifact boundary 與 v0.2 `PROJECT-FILE.md` 規則影響，需同步檢查後再升版。v1.0.0 MAJOR：needs-review，可直接同步至 v1.0。 |
| POC_Inductance_KB | POC Inductance Keyboard | `C:\Project\POC_Inductance_KB`（Firmware repo `05-firmware\`） | Nick | v0.1 | 2026-09-14 | partial | 已完成 Initial intake、checksum、source evidence／canonical／artifact 分流與第一批正式歸檔；機密交付物存於專案 ignored `local-artifacts/`，Claude 一般資料歸為 engineering research。完整 audit 尚待執行。見 [project-intake-file-structure-2026-09-13.md](03-project-feedback/poc-inductance-kb/project-intake-file-structure-2026-09-13.md)。受 v0.2 `PROJECT-FILE.md` 規則影響，需補建索引後再升版。v1.0.0 MAJOR：needs-review。2026-12-14 完成 v1.0 遷移 phase A（文件移入 `01`–`09` 序號目錄，POC commit `ab08c71`）；phase B 完成：`Firmware/` → `05-firmware/`、`SDK/`／`Toolchain/` → `04-vendor-resources/`，4 個 target clean build 通過（實機 flash 待測試台恢復），紀錄見專案 `01-management/projectschema-v1.0-migration.md`。 |
| amebapro2_fw | AmebaPro2 Firmware (HUB-8735 / AMB82-mini) | Product Root `C:\Project\AmebaPro2`；Firmware repo WSL `/home/nick/work/sdk-ameba-v9.6b`（GitHub `git@github.com:lxnick/sdk-ameba-v9.6b.git`） | Nick | v0.2 | 2026-11-10 | pending | 由 Project Owner 主動提出並授權首次登記。2026-11-10 依 v0.3.0 執行首次 intake：建立 Product Root 骨架與 `PROJECT-FILE.md`、Vendor Resources 索引（原廠 SDK zip 已驗證 = firmware repo root commit）；Toolchain 進 Git（F1）等落差記錄於 Product Root `01-management/intake-2026-11-10.md`，v0.3 同步仍 `needs-review`。AMB82-mini 燒錄／UART 已實機驗證（手動 BOOT／RESET + `uartfwburn -U`；原登記的軟體 auto-download 說法經實測不成立，已更正）。HUB-8735 模組板規劃用 FirmwareFramework [`relay-control`](../FirmwareFramework/projects/amebapro2_fw/) 自動化 download mode，尚待 relay 到貨。 v1.0.0 MAJOR：needs-review，v0.3 同步可直接併入 v1.0 同步。 |

## 版本同步通知

| ProjectSchema 版本 | 發布日期 | 同步通知 | 受影響專案 |
|---|---|---|---|
| v1.0.1 | 2026-12-14 | PATCH，無同步通知（見 [01-releases/README.md](01-releases/README.md)） | 無；同屬 v1.0 系列，不需重新驗證 |
| v1.0.0 | 2026-12-14 | [v1.0.0-sync-notice.md](06-schema-sync/v1.0.0-sync-notice.md) | `ble_6axis_imu`, `gamepad_32f247`, `POC_Inductance_KB`, `amebapro2_fw`（全部 needs-review；`POC_Inductance_KB` 第一個遷移） |
| v0.3.0 | 2026-11-09 | [v0.3.0-sync-notice.md](06-schema-sync/v0.3.0-sync-notice.md) | `ble_6axis_imu`, `gamepad_32f247`, `POC_Inductance_KB`, `amebapro2_fw` |
| v0.2 | 2026-09-17 | [v0.2-sync-notice.md](06-schema-sync/v0.2-sync-notice.md) | `ble_6axis_imu`, `gamepad_32f247`, `POC_Inductance_KB` |
| v0.1 | 2026-09-14 | [v0.1-sync-notice.md](06-schema-sync/v0.1-sync-notice.md) | `ble_6axis_imu`, `gamepad_32f247`, `POC_Inductance_KB` |

## 驗證狀態定義

- `compliant` — 已完成對應版本的完整驗證，符合第 13 節整改完成標準。
- `partial` — 已採用並大致遵循，但仍有已知落差待 Project Owner 決定是否處理。
- `pending` — 已登記但尚未驗證。
- `retired` — 不再遵循本 ProjectSchema，保留列供歷史查詢。
