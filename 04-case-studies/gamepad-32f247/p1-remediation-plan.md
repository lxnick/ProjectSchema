# P1 整改計畫 - gamepad-32f247

- 目標專案：`C:\Project\gamepad-32f247`
- 更新時間：2026-07-09 18:52:05 +08:00
- 狀態：已完成並納入後續整改基準；本文件為歷史計畫與執行快照。

下列 staged 狀態與變更摘要記錄的是 2026-07-09 當時的執行現場，不代表目前 working tree 狀態。

## 1. P1 完成項目

1. `Release/release-history.md` 保留原路徑，`.gitignore` 使用 `Release/*` 與 `!Release/release-history.md`。
2. 自製工具 source/script 分流到 `tools-src/`。
3. 自製工具 binary/runtime 從 Git index 移除，實體檔仍在原專案工具目錄，並由 `artifacts-index/tools.md` 記錄。
4. 外部測試工具壓縮檔/本體不進 Git，由 `.gitignore` 排除並在 `artifacts-index/tools.md` 記錄 checksum。
5. 客戶提供操作文件保留在 `F7H Manual/`，已納入 staged set。
6. 正式發出報告移至 `document/outgoing-reports/`，已納入 staged set。
7. `External/` 重複內容、HID logs、release calibration logs、舊工具壓縮包已清除。

## 2. Git 邊界狀態

- Tracked-but-ignored：0
- Staged changes：23
- Working tree status entries：23

## 3. Staged 變更摘要

- `M	.gitignore`
- `A	F7H Manual/F7H_Uart_Guide.pdf`
- `A	F7H Manual/F7H_update_image_SOP_V1.0.pdf`
- `A	F7H Manual/QCI_F7H_Development_Fixture_20251106_20260108.pdf`
- `A	F7H Manual/connect-to-wifi.md`
- `A	artifacts-index/documents.md`
- `A	artifacts-index/tools.md`
- `D	at-2526-CalCenter/at-2526-calcenter.exe`
- `D	at-2526-CalCenter/libhidapi-0.dll`
- `D	at-2526-Version/libhidapi-0.dll`
- `A	document/outgoing-reports/AT-2526-Calibrate.pptx`
- `A	document/outgoing-reports/AT-2526-MFG-spec.pptx`
- `A	document/outgoing-reports/AT-2526-binding.pptx`
- `R100	at-2526-CalCenter/Makefile	tools-src/at-2526-CalCenter/Makefile`
- `R100	at-2526-CalCenter/at-2526-calcenter.c	tools-src/at-2526-CalCenter/at-2526-calcenter.c`
- `R100	at-2526-CalCenter/test.bat	tools-src/at-2526-CalCenter/test.bat`
- `A	tools-src/at-2526-CalRadius/Makefile`
- `A	tools-src/at-2526-CalRadius/at-2526-calcenter.c`
- `A	tools-src/at-2526-CalRadius/at-2526-calradius.c`
- `A	tools-src/at-2526-CalRadius/test.bat`
- `R100	at-2526-Version/Makefile	tools-src/at-2526-Version/Makefile`
- `R100	at-2526-Version/at-2526-version.c	tools-src/at-2526-Version/at-2526-version.c`
- `R100	at-2526-Version/test.bat	tools-src/at-2526-Version/test.bat`

## 4. 下一階段建議

1. 進入 P2：Release/package 與 artifact 管理整理。
2. 建立/確認正式 artifact storage 位置，讓工具包與 release package 可從 index 找回。
3. Commit 前可先 review staged set，確認 binary deletion 是 `git rm --cached` 的預期結果。
