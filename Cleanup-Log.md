# Cleanup Log - gamepad-32f247

- 時間：2026-07-09 18:39:58 +08:00
- 階段：P1 / Project Owner 已確認項目
- 原則：ProjectSchema 不保存專案工具、備份或 artifact；只記錄決策與結果。

## 已執行清理

1. `AllKeyTest/`：刪除舊版壓縮檔，只保留 `AT2526_AllKeyTest_v1.4.2_20260313.7z`。
2. `Read_Joystick_Trigger_Start_ADC/`：刪除 `HID_Tester_Logs/`，保留 `HID_Tester.exe` 與 `HID_Tester.ini`。
3. `AT-2526_Xbox360_Tester/`：刪除舊包與解壓目錄，只保留 `AT-2526_Xbox360_Tester_x64_v1.21.zip` 與 `AT2526_FullFunction_Tester_Manual.pdf`。
4. `External/`：內容確認與 `F7H Manual/` 重複，已移除整個 `External/`。
5. `F7H Manual/`：刪除 `QCI_F7H_Development_Fixture_20251106_20260108 (1).pdf` 與 `(2).pdf`，保留 canonical PDF。
6. `Release/flash-at2526-1.3.3.update/log/`：刪除 41 個 `calibrate-center-*.txt` log。

## 清理後確認

- `AllKeyTest/` 剩 1 個指定壓縮檔。
- `Read_Joystick_Trigger_Start_ADC/` 剩工具本體 2 個檔案。
- `AT-2526_Xbox360_Tester/` 剩指定 zip 與文件。
- `External/` 已不存在。
- `F7H Manual/` 剩 canonical 文件。
- release log 目錄已無檔案。

## P1 補充整理

- 時間：2026-07-09 18:48:56 +08:00
- `Release/release-history.md` 保留原路徑，`.gitignore` 已加入 `Release/*` 與 `!Release/release-history.md`。
- 自製工具 source/script 已分流至 `tools-src/`。
- 自製工具 binary 已從 Git index 移除但保留本機檔案。
- 正式發出報告已移至 `document/outgoing-reports/`。

## P1 Git 邊界收斂

- 時間：2026-07-09 18:52:05 +08:00
- 建立 `artifacts-index/tools.md` 與 `artifacts-index/documents.md`。
- 更新 `.gitignore`，工具 artifact 由 ignore 排除，release history 加入例外。
- 將 P1 相關變更加入 Git index；尚未 commit。
- `tracked-but-ignored` 已清空。

## P2 開始：Release / Firmware / Vendor Artifact 管理

- 時間：2026-07-09 19:15:00 +08:00
- 已盤點 `Release/`、`firmware/`、`download/`。
- 判定 `Release/release-history.md` 為正式 release 紀錄，維持 Git 追蹤。
- 判定 `firmware/Gamepad_SN32F240B_01/` 為目前 Git 追蹤的韌體 source tree。
- 判定 `firmware/*.7z`、`firmware/SN32F240B_CMSIS Firmware Library_V1.4/`、`download/`、`Release/*` 為 artifact 或 ignored 工作區內容。
- 發現 `Release/TEST/` 內含 `flash-at2526-1.3.4` 複本；因 `release-history.md` 未列 `1.3.4`，列入 P2 待確認，不直接刪除。

## P2 本輪執行結果

- 時間：2026-07-09 19:25:00 +08:00
- 在目標專案建立並 stage：
  - `artifacts-index/releases.md`
  - `artifacts-index/firmware.md`
  - `artifacts-index/vendor.md`
- 三份索引記錄 artifact path、type、size、SHA-256、last modified 與 P2 note。
- 未刪除、未搬移任何 `Release/`、`firmware/`、`download/` 內的 artifact 本體。

## P2 Release 區清理

- 時間：2026-07-09 19:55:00 +08:00
- Project Owner 確認 `Release/flash-at2526-1.3.4` 已正式發出，參考 `Release/[AT-2526] Firemware  release 1.3.4.eml`。
- 更新 `Release/release-history.md`，新增 `2026/03/05`、`1.3.4`、`flash-at2526-1.3.4.7z` 與 email 摘要。
- 將 `Release/TEST/flash-at2526-1.3.4.7z` 移至 `Release/flash-at2526-1.3.4.7z`。
- 移除 `Release/TEST/`、release 展開目錄、未列入 `release-history.md` 的變體包與 email 暫存。
- `Release/` 現在只保留 `release-history.md` 與 release-history 明確列出的 `.7z`。
- 更新並 stage `artifacts-index/releases.md`。

## P2 Firmware / Download 清理

- 時間：2026-07-09 20:30:00 +08:00
- `firmware/Gamepad_SN32F240B_01/` 保留 Git-tracked source tree。
- 已清除 ignored build output 與 user state：`obj/`、`SN32F240B.map`、`SN32F240B_Demo.uvguix.lxnic`、`SN32F240B_Demo.uvoptx`。
- 已移除 `firmware/SN32F240B_CMSIS Firmware Library_V1.4/` SDK 展開副本；保留 `firmware/SN32F240B_CMSIS Firmware Library_V1.4.7z`。
- `firmware/*.7z` 歷史 source archive 暫保留原位並由 `artifacts-index/firmware.md` 記錄 checksum。
- `download/` 的 vendor PDF 與 SDK zip 暫保留原位，維持 ignored，並由 `artifacts-index/vendor.md` 記錄 checksum。
- 更新並 stage `artifacts-index/firmware.md`、`artifacts-index/vendor.md`。

## P0/P2 INF 清理

- 時間：2026-07-09 20:40:00 +08:00
- Project Owner 確認 `INF/` 是已放棄的修改方向，可刪除。
- 刪除 `INF/`，包含 driver install scripts、INF/CAT、`LabTestCert-IF0.cer` 與 `LabTestCert-IF0.pfx`。
- `INF/` 未被 Git 追蹤，刪除後不需更新 Git index。

## P2 Linux 工具副本清理

- 時間：2026-07-09 20:50:00 +08:00
- `Linux/at-2526-CalCenter/` 與 `tools-src/at-2526-CalCenter/` source hash 相同；已刪除 Linux 展開副本，保留 `Linux/at-2526-CalCenter.7z`。
- `Linux/at-2526-Version/` 與 `tools-src/at-2526-Version/` source hash 相同；已刪除 Linux 展開副本，保留 `Linux/at-2526-Version.7z`。
- `Linux/SonixFlasherC/` 與根目錄 `SonixFlasherC/` 可見檔案 hash 相同；已刪除 Linux 展開副本，保留 `Linux/SonixFlasherC.7z`。
- 更新並 stage `artifacts-index/tools.md`。

## P2 Tools 目錄清理

- 時間：2026-07-09 21:00:00 +08:00
- 使用 7-Zip 確認 `tools/XInputTest.7z` 內含 `XInputTest.exe`，已刪除展開 exe。
- 使用 7-Zip 確認 `tools/SONiX_USB_MCU_ISP_Tool_V2.3.3.6.7z` 內含同名 exe，已刪除展開 exe。
- 使用 7-Zip 確認 `tools/SN32F240B_Blank.zp` 內含 `SN32F240B_Blank.exe`，已刪除 `tools/SN32F240B_Blank/` 展開目錄。
- `tools/UsbTreeView_x64/` 無對應壓縮包，暫保留並納入 `artifacts-index/tools.md`。
- 保留 `tools/test-tool.md` 與 online tester URL，納入工具索引。
- 更新並 stage `artifacts-index/tools.md`。

## P2 SonixFlasherC Source 分流

- 時間：2026-07-09 21:10:00 +08:00
- Project Owner 確認 `SonixFlasherC/` 是原始下載的工具程式源碼，可置入 `tools-src/`。
- 建立 `tools-src/SonixFlasherC/`，移入 source、Makefile、README、script 與說明圖片。
- 未移入 generated/binary 檔案：`.exe`、`.dll`、`.o`、`.bin`；完整原始下載包仍由 `Linux/SonixFlasherC.7z` 保留並索引。
- 刪除原根目錄 `SonixFlasherC/` 與其內嵌 `.git/`，避免 nested repository 混入主專案。
- 更新 `.gitignore`，將 `SonixFlasherC/` 改為 `/SonixFlasherC/`，避免忽略 `tools-src/SonixFlasherC/`。
- 將 `.gitignore` 與 `tools-src/SonixFlasherC/` 加入 Git index；尚未 commit。

## P2/P4 README 與文件入口修正

- 時間：2026-07-10
- 發現目標專案根目錄 `README.md` 仍指向舊的 `document/SN32F...` vendor PDF/zip 路徑；目前 vendor 下載已歸類在 `download/`，firmware archive 已歸類在 `firmware/`，因此 README 入口會誤導後續使用者。
- 已更新 `C:\Project\gamepad-32f247\README.md`，改為目前整改後的 project map，並指向 `Release/release-history.md`、`artifacts-index/releases.md`、`artifacts-index/tools.md`、`artifacts-index/firmware.md`、`artifacts-index/vendor.md`、`artifacts-index/documents.md`。
- 已更新 `C:\Project\gamepad-32f247\artifacts-index\documents.md`，補入 project manuals、outgoing reports、engineering notes 與 pending review。
- 發現 `document/AT2526_FullFunction_Tester_Manual.pdf` 與 `AT-2526_Xbox360_Tester/AT2526_FullFunction_Tester_Manual.pdf` SHA-256 相同；因一份屬 project document，另一份屬工具隨附文件，暫不刪除，列為待 Project Owner 判斷。
- 發現根目錄 `project.md`、`quanta-joystick-2526.md`、`sn32f240b-quick-start.md`、`x360-*.md` 為 tracked engineering notes，但尚未歸入 `notebook/`；暫不搬移，列為後續 P4 文件歸位。
- 發現根目錄 `add-remote.bat`、`push-ipd.bat` 是 firmware subtree 推送內部 remote 的 workflow helper；暫保留原位，後續可判斷是否移入 `scripts/`。
- 已將 `README.md` 與 `artifacts-index/documents.md` 加入 Git index；尚未 commit。

## P2/P4 文件與 scripts 歸位

- 時間：2026-07-11
- Project Owner 確認 `document/AT2526_FullFunction_Tester_Manual.pdf` 可移除，保留 `AT-2526_Xbox360_Tester/AT2526_FullFunction_Tester_Manual.pdf`，使外部 Xbox360 Tester 維持單一獨立工具包。
- Project Owner 確認 KeyTest manual 只保留 `20251203` 版本；已移除 `document/AT2526_KeyTest_Manual-20251126.docx`。
- 已將根目錄工程筆記移入 `notebook/`：
  - `sn32f240b-quick-start.md`
  - `x360-configure.md`
  - `x360-device.md`
  - `x360-tree-desc.md`
- 已建立 `scripts/`，並將純 git 指令 helper 移入：
  - `scripts/add-remote.bat`
  - `scripts/push-ipd.bat`
- 已更新 `C:\Project\gamepad-32f247\README.md`、`artifacts-index/documents.md`、`notebook/README.md`。
- 已更新 `ProjectSchema-v0.0.md`，新增 root 目錄與 scripts 規則：純 workflow/git helper 應放 `scripts/`，不要散落 root。
- 已將上述變更加入 Git index；尚未 commit。

## Commit 前檢查與收斂

- 時間：2026-07-11
- 已執行 staged diff review、Markdown 相對連結檢查、tracked-but-ignored 檢查、敏感字串掃描與 `git diff --cached --check`。
- 發現 `Release/release-history.md` 曾記錄 `flash-at2526-1.3.4.7z` 明文封包密碼；已改為 `credential recorded in release email`，不在 repository 留明文 credential。
- 已對本輪新增/搬移的文字檔與 `tools-src/` 工具 source 做機械式 trailing whitespace 清理；不改邏輯內容。
- 最終檢查結果：
  - `git diff --cached --check` 通過。
  - Markdown 相對連結檢查通過。
  - `git ls-files -ci --exclude-standard` 無輸出，表示沒有 tracked-but-ignored 檔案。
  - 常見敏感字串掃描未再命中 release package 明文密碼。
- 已更新 `ProjectSchema-v0.0.md`，新增 release credential 不應明文寫入 repository 的規則。

## 模範化重構 Phase 1：文件入口建立

- 時間：2026-07-12
- 工作分支：`restructure/model-layout`
- Commit：`2c490f1 docs: add project documentation entrypoints`
- 依 `Gamepad-32f247-Restructure-Workplan.md` 完成 Phase 0/Phase 1 起步工作。
- 已新增 `docs/index.md`、`docs/project/overview.md`、`firmware/README.md`、`tools-src/README.md`、`scripts/README.md`。
- 已更新 `README.md` 與 `artifacts-index/documents.md`，讓專案入口指向新的文件地圖與索引。
- 韌體 source 仍保留在 `firmware/Gamepad_SN32F240B_01/`，尚未搬移；後續需經 Project Owner 驗證 build/release/subtree flow 後才可執行。
- 驗收結果：
  - `git diff --cached --check` 通過。
  - Markdown 相對連結檢查通過。
  - `git ls-files -ci --exclude-standard` 無輸出，表示沒有 tracked-but-ignored 檔案。
  - commit 後工作樹只剩預期中的 ignored artifact/tool/archive 內容。

## 模範化重構 Phase 2：文件集中到 docs

- 時間：2026-07-12
- 工作分支：`restructure/model-layout`
- Commit：`56c3471 docs: consolidate documentation under docs`
- 已將 tracked 文件集中到 canonical `docs/` tree：
  - 客戶 F7H 文件：`docs/customer/f7h/`
  - 專案 manuals：`docs/manuals/`
  - 正式發出報告：`docs/outgoing-reports/`
  - 工程筆記與圖片資產：`docs/engineering-notes/`、`docs/engineering-notes/assets/`
  - root legacy project notes：`docs/project/legacy-notes/`
- `document/`、`F7H Manual/`、`notebook/` 僅保留 README redirect，不再作為內容承載路徑。
- 已更新 `README.md`、`docs/index.md`、`docs/project/overview.md` 與 `artifacts-index/documents.md`。
- 已修正搬移後的相對連結，例如 engineering note assets 與 vendor quick-start PDF link。
- 驗收結果：
  - Markdown 相對連結檢查通過。
  - `git diff --cached --check` 通過。
  - `git ls-files -ci --exclude-standard` 無輸出。
  - root 層 tracked Markdown 收斂為 `README.md`。

## 模範化重構 Phase 3：Firmware 文件化

- 時間：2026-07-12
- 工作分支：`restructure/model-layout`
- Commit：`a785663 docs: document firmware source layout`
- 本階段只文件化 firmware source layout、build identity、release packaging 與 subtree publish 注意事項，未搬移 `firmware/Gamepad_SN32F240B_01/`。
- 已新增 `docs/engineering-notes/firmware/source-layout.md`，記錄：
  - Keil/uVision project：`SN32F240B_Demo.uvprojx`
  - Target：`SN32F240B`
  - Device：`SN32F247BF`
  - Output：`SN32F240B`
  - Firmware version source：`Version/Version.c`
  - Release helper：`pack-release.bat`
  - 主要 source area、flash layout、build output 與 source-root rename 前驗證清單。
- 已更新 `firmware/README.md`、`firmware/Gamepad_SN32F240B_01/README.md`、`docs/index.md`、`docs/engineering-notes/README.md`、`artifacts-index/documents.md`。
- 文件明確標示 release credential 不應寫入 repository；本輪新文件未記錄 release package 密碼。
- 驗收結果：
  - Markdown 相對連結檢查通過。
  - `git diff --cached --check` 通過。
  - `git ls-files -ci --exclude-standard` 無輸出。
  - 新文件控制字元與敏感字串掃描通過。

## 模範化重構 Phase 4：tools-src ownership 分流

- 時間：2026-07-12
- 工作分支：`restructure/model-layout`
- Commit：`db14d2f refactor: organize tool sources by ownership`
- 已將 tracked tool source 依 ownership 分流：
  - 自製工具 source：`tools-src/self-made/`
  - 外部/upstream source：`tools-src/external/`
- 已搬移：
  - `tools-src/at-2526-CalCenter/` -> `tools-src/self-made/at-2526-cal-center/`
  - `tools-src/at-2526-CalRadius/` -> `tools-src/self-made/at-2526-cal-radius/`
  - `tools-src/at-2526-Version/` -> `tools-src/self-made/at-2526-version/`
  - `tools-src/SonixFlasherC/` -> `tools-src/external/sonix-flasher-c/`
- 已新增 `tools-src/self-made/README.md` 與 `tools-src/external/README.md`，並更新 `tools-src/README.md`、`artifacts-index/tools.md`、`artifacts-index/documents.md`。
- Binary、DLL、工具 package、runtime payload 仍保留為 ignored artifact，不放入 `tools-src/`。
- 已更新 `ProjectSchema-v0.0.md`，新增 `tools-src/self-made/` 與 `tools-src/external/` ownership 分層規則。
- 驗收結果：
  - Markdown 相對連結檢查通過。
  - `git diff --cached --check` 通過。
  - `git ls-files -ci --exclude-standard` 無輸出。
  - 所有 tool source 搬移均以 100% rename 呈現。

## 模範化重構 Phase 5：local-artifacts 集中化

- 時間：2026-07-12
- 工作分支：`restructure/model-layout`
- Commit：`2a629b8 chore: centralize local artifacts`
- 已建立 `local-artifacts/README.md` 作為本機 artifact cache 入口；artifact payload 仍由 `.gitignore` 排除。
- 已集中搬移 ignored artifact：
  - Release packages：`local-artifacts/releases/`
  - Firmware archives / vendor firmware SDK archive：`local-artifacts/firmware-archives/`
  - Vendor downloads：`local-artifacts/vendor-downloads/`
  - External tools：`local-artifacts/tools/external/`
  - Linux tool packages：`local-artifacts/tools/linux-packages/`
  - Vendor tool packages：`local-artifacts/tools/vendor/`
  - Self-made tool binaries/runtime：`local-artifacts/tools/self-made-binaries/`
- 舊 artifact 位置已收斂：
  - `Release/` 只剩 tracked `release-history.md`
  - `firmware/` 只剩 tracked source tree 與 `README.md`
  - root 不再顯示舊工具 binary/artifact 目錄
- 已更新 `.gitignore`、`README.md`、`artifacts-index/releases.md`、`artifacts-index/firmware.md`、`artifacts-index/vendor.md`、`artifacts-index/tools.md` 與 `docs/engineering-notes/sn32f240b-quick-start.md`。
- 驗收結果：
  - 所有 artifact index path 均存在。
  - 所有 artifact index SHA-256 均與搬移後檔案相符。
  - Markdown 相對連結檢查通過。
  - `git diff --cached --check` 通過。
  - `git ls-files -ci --exclude-standard` 無輸出。
  - Git 只追蹤 `local-artifacts/README.md`，artifact payload 維持 ignored。
