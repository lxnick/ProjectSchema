# ProjectSchema v0.3.0 Sync Notice

- 日期：2026-11-09
- 新版本：`ProjectSchema-v0.3.0.md`
- 前一版本：`ProjectSchema-v0.2.md`
- 變更等級：MINOR
- 狀態：已發布；實際受影響專案需逐案檢查後再升版。

## 升版原因

Firmware 專案需要在日常工作區快速取用 SoC SDK、燒錄／偵錯工具、IC／模組 datasheet 與 Vendor 文件，同時避免 Vendor payload 進入 Git。v0.3.0 新增 Product Workspace Profile，明確區分 Product Root、Firmware repository、Git 外 Vendor Resources 工作集與備存媒體。

## 主要變更

1. 新增 `product-root` 與 `firmware-repository-root` 雙層根目錄規則。
2. 新增與 Firmware repository 同層的 `vendor-resources/` 日常工作集。
3. 原始 ZIP、7z、installer 與 historical package 可移至備存媒體釋放 Product Root 空間。
4. 工作區原始包移除前，必須在備存目的端重新驗證 SHA-256 並完成取回索引。
5. Firmware repository 新增 Vendor Resources dependency manifest 要求，不得提交個人絕對路徑。
6. 新增 `VENDOR_RESOURCES_ROOT` 或等效本機／CI 定位規則。
7. 新增 `templates/vendor-resources-index.md`，並更新 intake 與 `PROJECT-FILE.md` 範本。

## 適用條件

符合下列任一情況的專案受本版影響：

- 使用 SoC／MCU Vendor SDK、燒錄器、IDE support package 或專有工具。
- 經常查閱 IC／模組 datasheet、reference manual、EVB 文件或 application note。
- Vendor package 因大小、授權或再散布限制不適合進 Git。
- 本機或 CI build 依賴 Git repository 外的 SDK／工具。

不具上述需求的專案不必建立空的 Product Workspace 目錄，但仍應記錄不適用判斷。

## 受影響專案

| Project ID | 目前採用版本 | 同步狀態 | 必要動作 |
|---|---|---|---|
| `ble_6axis_imu` | v0.0 | needs-review | 確認 BLE／IMU Vendor SDK、模組文件、工具與 datasheet 的 Product Root 工作集及備存位置。 |
| `gamepad_32f247` | v0.0 | needs-review | 對照既有 `local-artifacts/`、Vendor downloads、tool packages 與 Firmware repository，決定是否遷移為同層 Vendor Resources。 |
| `POC_Inductance_KB` | v0.1 | needs-review | 依通用 [Firmware Product Workspace Migration Template](../templates/firmware-product-workspace-migration.md)，驗證 Product Root 內部結構、Firmware Git 邊界、Vendor Resources 與裝置復原。 |
| `amebapro2_fw` | v0.2 | needs-review | 在首次 intake 中確認 Product Root、WSL Firmware repository、AmebaPro2 SDK／工具工作集、GitHub 與 CI 定位方式。 |

`C:\Project\Airoha-Workspace` 已在自身文件引用 ProjectSchema v0.0，但尚未正式登記於 `PROJECT-LIST.md`，因此不列入上述同步狀態。應先確認 Project ID、Owner、Product Root 與 repository root，再另行登記與驗證。

## 同步完成條件

專案可升級為 `Project Schema : v0.3` 前，至少需完成：

1. 記錄 Product Root 與 Firmware repository root；兩者相同時也需明示。
2. Vendor Resources payload 未進入 Firmware Git。
3. 建立 Vendor Resources 工作集與備存索引，或記錄本規則不適用的理由。
4. 原始包若已移出工作區，目的端 SHA-256 驗證通過，且可依媒體識別與相對路徑取回。
5. Firmware dependency manifest 記錄必要資源 ID、版本、checksum、用途與邏輯相對位置。
6. 本機 build 不依賴提交至 Git 的個人絕對路徑。
7. 若使用 CI，CI 能從核准來源取得或掛載 Vendor Resources 並驗證 checksum。
8. `PROJECT-FILE.md` 已索引常用 SDK、工具、datasheet、manual 與備存入口。
