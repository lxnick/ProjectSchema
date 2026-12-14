# gamepad-32f247 模範化重構工作計畫

- 目標專案：`C:\Project\gamepad-32f247`
- 工作計畫日期：2026-07-11
- 依據文件：
  - `Gamepad-32f247-Architecture-Review.md`
  - `Gamepad-32f247-Model-Restructure-Plan.md`
  - `ProjectSchema-v0.0.md`
- 起始基準 commit：`e3c96ca chore: organize project artifacts and docs`
- 原則：分階段、可驗收、可回復；firmware source path 不在未驗證前搬移。
- 狀態：歷史工作計畫。Phase 0 至 Phase 5 已完成，結果見 `cleanup-log.md`；Phase 6 維持延後。

## 1. 工作願景

本工作計畫要把 `gamepad-32f247` 從「已清理的歷史專案」推進到「模範化嵌入式產品專案」。完成後，root 只承擔入口角色，source、docs、scripts、tools source、artifact index、local artifact cache 各自有清楚邊界。

核心目標：

1. 新成員能從 `README.md` 與 `docs/index.md` 快速理解專案。
2. Firmware source 保持可建置優先，不因美觀破壞 Keil / subtree / release flow。
3. 文件收斂到 `docs/`，但保留客戶文件、工程筆記與正式報告的層級。
4. Artifact 實體集中或明確標註為過渡位置，不再散落 root。
5. 每階段完成後都有 commit 與驗收紀錄。

## 2. 執行總覽

建議執行順序：

| Phase | 名稱 | 風險 | 是否搬檔 | 目標 |
|---|---|---|---|---|
| Phase 0 | 基準凍結與工作分支 | 低 | 否 | 建立可回復起點。 |
| Phase 1 | 文件入口骨架 | 低 | 少量新增 | 建立 `docs/`、`firmware/README.md`、`tools-src/README.md`、`scripts/README.md`。 |
| Phase 2 | 文件正式歸位 | 中 | 是 | 將文件與筆記收斂到 `docs/`。 |
| Phase 3 | Firmware 文件化 | 低到中 | 否 | 補 build/source layout/release flow 文件。 |
| Phase 4 | tools-src ownership 分流 | 中 | 是 | 自製工具與外部工具 source 分流。 |
| Phase 5 | local-artifacts 集中 | 中到高 | 是，主要 ignored files | 將 artifact 實體集中到 `local-artifacts/`。 |
| Phase 6 | Firmware source path 調整 | 高 | 是 | 只有 Project Owner 驗證後才執行。 |

## 3. Phase 0：基準凍結與工作分支

目的：正式開始高層次重構前，確認起點乾淨。

工作項目：

1. 確認目前目標專案最新 commit。
2. 建立工作分支，例如 `restructure/model-layout`。
3. 匯出重構前狀態：
   - `git status --short --ignored`
   - tracked top-level 統計
   - ignored artifact 統計
   - top-level 容量統計
   - duplicate hash 摘要
4. 確認 ProjectSchema 已記錄願景、原則與工作計畫。

驗收：

```powershell
git status --short
git status --short --ignored
git diff --check
git ls-files -ci --exclude-standard
```

預期 commit：

```text
chore: start model restructure baseline
```

備註：若只建立 branch、不修改檔案，可不 commit。

## 4. Phase 1：文件入口骨架

目的：先建立資訊入口，不大搬目標專案。

新增檔案：

1. `docs/index.md`
2. `docs/project/overview.md`
3. `firmware/README.md`
4. `tools-src/README.md`
5. `scripts/README.md`

修改檔案：

1. `README.md`
2. `artifacts-index/documents.md`

內容要求：

`docs/index.md` 應包含：

- Project overview
- Firmware
- Manuals
- Customer docs
- Outgoing reports
- Engineering notes
- Tool source
- Artifact indexes

`firmware/README.md` 應包含：

- active source path：`firmware/Gamepad_SN32F240B_01/`
- MCU / product ID
- build toolchain placeholder
- release package 關係
- firmware archive policy
- 明確註記 source root 未驗證前不搬移

`tools-src/README.md` 應包含：

- 自製工具清單
- 外部工具 source 清單
- build output 不進 Git
- binary artifact 位置由 `artifacts-index/tools.md` 記錄

`scripts/README.md` 應包含：

- `add-remote.bat`
- `push-ipd.bat`
- 內部 remote 風險
- 執行前確認事項

驗收：

1. Markdown 相對連結全部存在。
2. root README 能導到 `docs/index.md`。
3. 不搬 firmware source。
4. `git diff --check` 通過。

預期 commit：

```text
docs: add project documentation entrypoints
```

## 5. Phase 2：文件正式歸位

目的：將 tracked 文件與筆記收斂到 `docs/`，降低 root 與 legacy folder 負擔。

建議搬移：

| 現路徑 | 目標路徑 |
|---|---|
| `F7H Manual/*` | `docs/customer/f7h/` |
| `document/AT2526_*.docx` | `docs/manuals/` |
| `document/AT2526_*.pdf` | `docs/manuals/` |
| `document/outgoing-reports/*` | `docs/outgoing-reports/` |
| `notebook/AT-2526-Firmware-Layout.md` | `docs/engineering-notes/firmware/` |
| `notebook/usb-descriptor.md` | `docs/engineering-notes/usb/` |
| `notebook/x360-*.md` | `docs/engineering-notes/linux-x360/` 或 `docs/engineering-notes/usb/` |
| `notebook/image/*` | `docs/engineering-notes/assets/` |
| `project.md`、`quanta-joystick-2526.md` | `docs/project/legacy-notes/` 或整合後刪除 |

需更新：

1. `README.md`
2. `docs/index.md`
3. `artifacts-index/documents.md`
4. 所有 Markdown 內的相對圖片/文件連結

驗收：

1. root 不再保留草稿型 `.md`。
2. `document/` 與 `F7H Manual/` 可移除或只留 redirect README。
3. Markdown 相對連結通過。
4. `git status --short` 中 rename 清楚。

預期 commit：

```text
docs: consolidate documentation under docs
```

## 6. Phase 3：Firmware 文件化

目的：不搬 source，先補足可重建與可交接資訊。

工作項目：

1. 補強 `firmware/README.md`。
2. 補強 `firmware/Gamepad_SN32F240B_01/README.md`。
3. 新增 `docs/engineering-notes/firmware/source-layout.md`。
4. 補 release flow 與 `pack-release.bat` 關係。
5. 補 `scripts/push-ipd.bat` 與 firmware subtree publish 關係。

待 Project Owner 提供或驗證：

1. Keil / uVision 版本。
2. SONiX pack / SDK 版本。
3. clean checkout build steps。
4. release package 產生流程。

驗收：

1. 不改 firmware source root。
2. 不改 Keil project。
3. 文件能描述 source tree 主要目錄職責。
4. `git diff --check` 通過。

預期 commit：

```text
docs: document firmware build and source layout
```

## 7. Phase 4：tools-src ownership 分流

目的：將自製工具 source 與外部工具 source 分開。

建議搬移：

| 現路徑 | 目標路徑 |
|---|---|
| `tools-src/at-2526-CalCenter/` | `tools-src/self-made/at-2526-cal-center/` |
| `tools-src/at-2526-CalRadius/` | `tools-src/self-made/at-2526-cal-radius/` |
| `tools-src/at-2526-Version/` | `tools-src/self-made/at-2526-version/` |
| `tools-src/SonixFlasherC/` | `tools-src/external/sonix-flasher-c/` |

需新增：

1. `tools-src/self-made/README.md`
2. `tools-src/external/README.md`
3. 各工具簡短 README 或在 `tools-src/README.md` 中集中說明

需驗證：

1. Makefile 是否仍可用。
2. script 內是否有相對路徑。
3. artifact index 是否仍能對應 binary 與 source。

預期 commit：

```text
refactor: organize tool sources by ownership
```

## 8. Phase 5：local-artifacts 集中

目的：將 ignored artifact 實體從 root 收斂到單一 artifact cache。

建議結構：

```text
local-artifacts/
|-- README.md
|-- releases/
|-- firmware-archives/
|-- vendor-downloads/
`-- tools/
    |-- external/
    |-- vendor/
    |-- linux-packages/
    `-- self-made-binaries/
```

搬移對照：

| 現路徑 | 目標路徑 |
|---|---|
| `Release/*.7z` | `local-artifacts/releases/` |
| `firmware/*.7z` | `local-artifacts/firmware-archives/` |
| `download/*` | `local-artifacts/vendor-downloads/` |
| `tools/*` | `local-artifacts/tools/vendor/` 或 `local-artifacts/tools/external/` |
| `AllKeyTest/` | `local-artifacts/tools/external/all-key-test/` |
| `AT-2526_Xbox360_Tester/` | `local-artifacts/tools/external/xbox360-tester/` |
| `Read_Joystick_Trigger_Start_ADC/` | `local-artifacts/tools/external/hid-trigger-adc/` |
| `Linux/*.7z` | `local-artifacts/tools/linux-packages/` |
| `at-2526-CalCenter/` | `local-artifacts/tools/self-made-binaries/at-2526-cal-center/` |
| `at-2526-CalRadius/` | `local-artifacts/tools/self-made-binaries/at-2526-cal-radius/` |
| `at-2526-Version/` | `local-artifacts/tools/self-made-binaries/at-2526-version/` |

需更新：

1. `.gitignore`
2. `README.md`
3. `artifacts-index/releases.md`
4. `artifacts-index/firmware.md`
5. `artifacts-index/vendor.md`
6. `artifacts-index/tools.md`

驗收：

1. 搬移前後 SHA-256 一致。
2. `git status --short --ignored` 只顯示 `local-artifacts/` 與必要 ignored output。
3. root 不再顯示 ignored tool/vendor/release 目錄。
4. artifact indexes path 全部更新。

預期 commit：

```text
chore: centralize local artifacts
```

## 9. Phase 6：Firmware source path 調整

目的：只有當 Project Owner 驗證 build/release/subtree 後，才考慮調整 firmware source root。

預設狀態：

- 暫不執行。
- `firmware/Gamepad_SN32F240B_01/` 保持原路徑。

可選目標：

```text
firmware/at2526-gamepad/
```

執行前必要驗證：

1. Keil project 可開啟。
2. include path 可更新。
3. build 可通過。
4. download/debug 流程可用。
5. `pack-release.bat` 可更新並測試。
6. `scripts/add-remote.bat`、`scripts/push-ipd.bat` 可更新並測試。
7. downstream subtree publish 不受影響。

若任一項無法驗證，維持原路徑。

預期 commit：

```text
refactor: rename firmware source root
```

## 10. 工作節奏

每次只做一個 Phase 或一個 Phase 的明確子任務。

建議節奏：

1. 開始前：確認目標、列出檔案清單。
2. 執行中：只改該 Phase 相關檔案。
3. 執行後：跑驗收指令。
4. 檢查通過：commit。
5. 回報：列出完成項目、未完成項目、下一步建議。

## 11. 下一個建議動作

建議從 Phase 0 + Phase 1 開始：

1. 在 `gamepad-32f247` 建立工作分支 `restructure/model-layout`。
2. 新增 `docs/index.md`。
3. 新增 `docs/project/overview.md`。
4. 新增 `firmware/README.md`。
5. 新增 `tools-src/README.md`。
6. 新增 `scripts/README.md`。
7. 更新 root `README.md`。

這一輪不搬 firmware source、不搬 artifact 實體，是風險最低、收益最高的第一步。
