# ProjectSchema v0.2 Sync Notice

- 日期：2026-09-17
- 新版本：`ProjectSchema-v0.2.md`
- 前一版本：`ProjectSchema-v0.1.md`
- 狀態：已發布，既有專案需逐案檢查後再升版。

## 升版原因

`v0.2` 將 `POC_Inductance_KB` 專案的 OM6627 廠商資料整理實務納入治理規範。主要新增 `PROJECT-FILE.md`，作為人員可直接使用的常用檔案索引，解決文件依 ProjectSchema 正式歸檔後不易記住位置的問題。

## 主要變更

1. 新增 root-level `PROJECT-FILE.md` 規則。
2. 新增 `templates/project-file.md` 範本。
3. 將 `PROJECT-FILE.md` 納入 Project intake checklist。
4. 將缺少 `PROJECT-FILE.md`、未歸檔文件與索引連結失效納入 audit 改善項。
5. 新增廠商交付同時包含壓縮檔與解壓內容時的保存、歸檔與索引規則。

## 受影響專案

| Project ID | 目前採用版本 | 同步狀態 | 必要動作 |
|---|---|---|---|
| `ble_6axis_imu` | v0.0 | needs-review | 檢查是否需要建立 `PROJECT-FILE.md`，並索引常用 datasheet、manual、工具入口與 artifact index。 |
| `gamepad_32f247` | v0.0 | needs-review | 檢查既有 docs、artifacts-index、tool notes 與 release/archive 入口是否需要集中到 `PROJECT-FILE.md`。 |
| `POC_Inductance_KB` | v0.1 | needs-review | 以 OM6627 vendor material 整理結果建立 `PROJECT-FILE.md`，並確認原始壓縮檔與解出文件都有正確索引。 |

## 同步完成條件

專案可升級為 `Project Schema : v0.2` 前，至少需完成：

1. 專案 root 存在 `PROJECT-FILE.md`。
2. `PROJECT-FILE.md` 至少包含檔名/入口、用途、專案內相對連結。
3. 常用規格、datasheet、manual、開發板文件、工具說明與重要封存包已索引。
4. 文件不長期留在 Temp、下載目錄或專案 root；歸檔後已同步更新 `PROJECT-FILE.md`。
5. 原始壓縮檔保留於合適位置並有 checksum 或 artifact index。
6. `PROJECT-FILE.md` 相對連結檢查通過。
