# P2 整改計畫 - gamepad-32f247

- 目標專案：`C:\Project\gamepad-32f247`
- 更新時間：2026-07-09 20:30:00 +08:00
- 狀態：已完成並納入後續整改基準；本文件為歷史計畫與執行快照。仍未決事項以 `p2-decision-list.md` 為準。

下列 staged／尚未 commit 敘述記錄的是 2026-07-09 當時的執行現場，不代表目前 working tree 狀態。

## 1. P2 目標

1. 讓 release package、firmware archive、vendor download 可追溯、可驗證。
2. Git repository 僅保留 release history、artifact index、可維護 source 與必要文件。
3. 壓縮包、installer、SDK 原始下載包、展開後交付目錄不納入 Git 追蹤。
4. 狀態不明的版本、測試目錄與歷史包先列入 Project Owner review，不直接刪除。

## 2. 目前已確認邊界

### Release

- `Release/release-history.md` 是正式 release 紀錄，保留原路徑並納入 Git。
- `Release/*` 目前由 `.gitignore` 排除，只有 `Release/release-history.md` 例外。
- `Release/` 內同時存在壓縮包與展開目錄；這些目前都視為 artifact，不直接納入 Git。

### Firmware

- `firmware/Gamepad_SN32F240B_01/` 是目前被 Git 追蹤的韌體 source tree，保留在 Git。
- `firmware/*.7z` 是歷史 firmware source/archive，已由 `.gitignore` 排除，應以 artifact index 管理。
- `firmware/SN32F240B_CMSIS Firmware Library_V1.4/` 是 vendor SDK 展開目錄，已由 `.gitignore` 排除，應以 artifact index 管理。

### Vendor Download

- `download/` 已由 `.gitignore` 排除。
- `download/` 內包含 vendor PDF 與 `SN32F400_Startkit_Package_V2.6R.zip`，應以 vendor artifact index 管理。

## 3. 本階段應執行

1. 已在目標專案建立並 stage：
   - `artifacts-index/releases.md`
   - `artifacts-index/firmware.md`
   - `artifacts-index/vendor.md`
2. 已對 release archives、firmware archives、vendor downloads 記錄 size、SHA-256、路徑與處置建議。
3. 已更新 `cleanup-log.md` 記錄 P2 執行情況。
4. 已產出 `p2-decision-list.md`，列出需要 Project Owner 判斷的項目。

## 4. 暫不執行項目

1. 不刪除 `firmware/*.7z` 歷史 source archive。
2. 不移動 release package 到 ProjectSchema。
3. 不修改 `firmware/Gamepad_SN32F240B_01/` source tree。
4. 不 commit；維持 staged 狀態供後續 review。

## 5. P2 建議方向

1. `1.3.4` 已由 Project Owner 確認正式發出，已依 `[AT-2526] Firemware  release 1.3.4.eml` 更新 `Release/release-history.md`。
2. `Release/TEST/` 已確認可移除；其中 `flash-at2526-1.3.4.7z` 已移至 `Release/` 根目錄後移除 TEST。
3. `-U`、`-V`、未列入 release-history 的變體包與 release 展開目錄已清理。
4. Release 區採用「只保留 `release-history.md` 明確列出的 `.7z`」策略。
5. vendor SDK 原始包保留 checksum；展開目錄若只是解壓副本可移除。

## 6. 本輪結果

1. `Release/` 目前只保留 `release-history.md` 與下列 `.7z`：
   - `flash-at2526-1.2.0.7z`
   - `flash-at2526-1.2.2.7z`
   - `flash-at2526-1.2.2-package.7z`
   - `flash-at2526-1.3.1.7z`
   - `flash-at2526-1.3.2-release.7z`
   - `flash-at2526-1.3.3.update.7z`
   - `flash-at2526-1.3.4.7z`
2. `artifacts-index/releases.md` 已依清理後狀態更新並 stage。
3. `firmware/Gamepad_SN32F240B_01/` 保留 Git-tracked source tree，清除 ignored build output 與 user state：
   - `obj/`
   - `SN32F240B.map`
   - `SN32F240B_Demo.uvguix.lxnic`
   - `SN32F240B_Demo.uvoptx`
4. `firmware/SN32F240B_CMSIS Firmware Library_V1.4/` 展開副本已移除，保留 `firmware/SN32F240B_CMSIS Firmware Library_V1.4.7z`。
5. `firmware/*.7z` 歷史 source archive 先保留原位並由 `artifacts-index/firmware.md` 記錄 checksum。
6. `download/` 的 vendor PDF 與 SDK zip 保留原位並由 `artifacts-index/vendor.md` 記錄 checksum；未放入 ProjectSchema，未加入 Git。
7. 目標專案目前 P1 + P2 變更都在 Git index，尚未 commit。
