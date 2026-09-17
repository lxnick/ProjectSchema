# P2 決策紀錄與待確認清單 - gamepad-32f247

- 目標專案：`C:\Project\gamepad-32f247`
- 更新時間：2026-07-09 19:55:00 +08:00
- 狀態：大部分項目已處理；目前仍待 Project Owner 回覆的項目集中於「P2-E」。
- 原則：狀態不明、不知道是否要留存、可能影響正式交付追溯的檔案先交由 Project Owner review。已決策項目移至「已處理」。

## 已處理：Release 區

1. `Release/flash-at2526-1.3.4/`
   - 決策：`1.3.4` 已正式發出。
   - 處理：依 `[AT-2526] Firemware  release 1.3.4.eml` 更新 `Release/release-history.md`；保留 `Release/flash-at2526-1.3.4.7z`。

2. `Release/TEST/`
   - 決策：可移除。
   - 處理：先將 `TEST/flash-at2526-1.3.4.7z` 移至 `Release/flash-at2526-1.3.4.7z`，再移除 `TEST/`。

3. `-U`、`-V`、未列入 release-history 的 release 變體與展開目錄
   - 決策：可刪除；只保留 `release-history.md` 上的 `.7z`。
   - 處理：已清理 `Release/`，並更新 `artifacts-index/releases.md`。

## 已處理：INF 區

1. `INF/`
   - 決策：已放棄的修改方向，可刪除。
   - 處理：已刪除整個 `INF/`，包含 INF/CAT、install scripts、測試憑證與 `.pfx`。

## 已處理：Linux 工具副本

1. `Linux/at-2526-CalCenter/`
   - 決策：source 已分流至 `tools-src/at-2526-CalCenter/`，Linux 展開副本可移除。
   - 處理：已刪除展開副本，保留 `Linux/at-2526-CalCenter.7z` 並記錄 checksum。

2. `Linux/at-2526-Version/`
   - 決策：source 已分流至 `tools-src/at-2526-Version/`，Linux 展開副本可移除。
   - 處理：已刪除展開副本，保留 `Linux/at-2526-Version.7z` 並記錄 checksum。

3. `Linux/SonixFlasherC/`
   - 決策：與根目錄 `SonixFlasherC/` 可見檔案相同，Linux 展開副本可移除。
   - 處理：已刪除展開副本，保留 `Linux/SonixFlasherC.7z` 並記錄 checksum。

## 已處理：tools 目錄

1. `tools/XInputTest.exe`
   - 決策：`XInputTest.7z` 已包含同名 exe，展開副本可移除。
   - 處理：已刪除 exe，保留 `tools/XInputTest.7z` 並記錄 checksum。

2. `tools/SONiX_USB_MCU_ISP_Tool_V2.3.3.6.exe`
   - 決策：`SONiX_USB_MCU_ISP_Tool_V2.3.3.6.7z` 已包含同名 exe，展開副本可移除。
   - 處理：已刪除 exe，保留 `.7z` 並記錄 checksum。

3. `tools/SN32F240B_Blank/`
   - 決策：`SN32F240B_Blank.zp` 已包含 `SN32F240B_Blank.exe`，展開副本可移除。
   - 處理：已刪除展開目錄，保留 `.zp` 並記錄 checksum。

4. `tools/UsbTreeView_x64/`
   - 決策：目前沒有對應壓縮包，暫保留。
   - 處理：已納入 `artifacts-index/tools.md`。

## 已處理：SonixFlasherC

1. `SonixFlasherC/`
   - 決策：原始下載的工具程式源碼，可置入 `tools-src/`。
   - 處理：已移入 `tools-src/SonixFlasherC/`，只保留 source、Makefile、README、script 與說明圖片。
   - 排除：`.exe`、`.dll`、`.o`、`.bin` 與內嵌 `.git/` 未移入 source tree；完整原始下載包保留於 `Linux/SonixFlasherC.7z`。
   - 補充：`.gitignore` 已改為只忽略根目錄 `/SonixFlasherC/`，避免忽略 `tools-src/SonixFlasherC/`。

## P2-A：Release 正式版本判定

1. `Release/flash-at2526-1.3.4/`（已處理）
   - 觀察：目錄存在，內容包含 `AT2526-FW-1.3.4.bin`、工具 exe、DLL、flasher、upgrade bat。
   - 風險：`Release/release-history.md` 目前未列出 `1.3.4`。
   - 建議：若已正式發出，補 release history 並建立 canonical package；若未正式發出，移入測試/暫存或刪除前備份。

2. `Release/TEST/`（已處理）
   - 觀察：內含一份 `flash-at2526-1.3.4` 展開目錄與 `flash-at2526-1.3.4.7z`。
   - 風險：名稱為 TEST，不應與正式 release 並列。
   - 建議：確認是否只是測試暫存；若是，P2 後續可刪除或移出專案正式 release 區。

3. `Release/flash-at2526-1.3.2-U/`（已處理）
   - 觀察：目錄與 `flash-at2526-1.3.2-U.7z` 存在。
   - 風險：release history 未明確說明 U suffix。
   - 建議：確認是否為正式特殊版本、客戶版本或內部測試版。

4. `Release/flash-at2526-1.3.2.V/`（已處理）
   - 觀察：目錄存在；release history 有 `flash-at2526-1.3.2.V.7z` 記錄，但 root 實際 package 名稱未見完全同名 `.V.7z`。
   - 風險：命名不一致。
   - 建議：確認 `V` 的版本語意與 canonical package 名稱。

## P2-B：Release 壓縮包與展開目錄並存

下列 release 版本同時存在展開目錄與壓縮包，建議確認後只保留 canonical package，展開目錄改為本機工作區或可重建內容：

1. `flash-at2526-1.2.0`
2. `flash-at2526-1.2.1`
3. `flash-at2526-1.2.2`
4. `flash-at2526-1.2.2-package`
5. `flash-at2526-1.3.1`
6. `flash-at2526-1.3.2`
7. `flash-at2526-1.3.2-package`
8. `flash-at2526-1.3.2-U`
9. `flash-at2526-1.3.3`
10. `flash-at2526-1.3.3.update`

## P2-C：Firmware Archive 保留策略

1. `firmware/Gamepad_SN32F240B_01-1.0.7z`
2. `firmware/Gamepad_SN32F240B_01-1.2.0.7z`
3. `firmware/Gamepad_SN32F240B_01-1.2.1.7z`
4. `firmware/Gamepad_SN32F240B_01-1.2.2.7z`
5. `firmware/Gamepad_SN32F240B_01-1.3.1.7z`
6. `firmware/Gamepad_SN32F240B_01-1.3.2.7z`
7. `firmware/Gamepad_SN32F240B_01-1.3.4.7z`

建議：保留 checksum 與 artifact index；是否要長期保留所有歷史 source archive，需由 Project Owner 確認保存年限與外部 artifact storage。

## P2-D：Vendor SDK / Download

1. `firmware/SN32F240B_CMSIS Firmware Library_V1.4/`（已處理）
   - 建議：若只是 SDK 展開副本，保留 zip/7z checksum，展開目錄維持 ignored 或移出專案。
   - 處理：已移除展開副本，保留 `.7z` 並更新 `artifacts-index/firmware.md`。

2. `firmware/SN32F240B_CMSIS Firmware Library_V1.4.7z`（已處理）
   - 建議：作為 vendor SDK archive 納入 artifact index。
   - 處理：已保留並記錄 checksum。

3. `download/SN32F400_Startkit_Package_V2.6R.zip`（已處理）
   - 建議：作為 vendor SDK 原始下載包納入 artifact index。
   - 處理：保留原位，維持 ignored，已更新 `artifacts-index/vendor.md`。

4. `download/*.pdf`（已處理）
   - 建議：確認是否為正式參考文件；若是，後續 P4 可建立文件入口，不建議放入 ProjectSchema。
   - 處理：保留原位，維持 ignored，已更新 `artifacts-index/vendor.md`；P4 再決定文件入口與 canonical copy。

## P2-F：Firmware Source Tree Generated Output

1. `firmware/Gamepad_SN32F240B_01/obj/`（已處理）
   - 處理：已刪除 ignored build output。

2. `firmware/Gamepad_SN32F240B_01/SN32F240B.map`（已處理）
   - 處理：已刪除 ignored build output。

3. `firmware/Gamepad_SN32F240B_01/SN32F240B_Demo.uvguix.lxnic`、`SN32F240B_Demo.uvoptx`（已處理）
   - 處理：已刪除個人/user state；保留 `SN32F240B_Demo.uvprojx` project file。

## P2-E：建議 Project Owner 回覆

1. 歷史 firmware source archive 是否要全部長期保留，或只保留正式 release 對應版本？
2. `download/*.pdf` 後續 P4 是否要建立 `docs/vendor/` 或 `docs/index.md` canonical 入口？
