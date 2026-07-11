# gamepad-32f247 模範化組織重構計畫

- 目標專案：`C:\Project\gamepad-32f247`
- 計畫日期：2026-07-11
- 計畫位置：`C:\Project\ProjectSchema`
- 前置狀態：`gamepad-32f247` 已完成第一輪 P1/P2 清理並 commit：`e3c96ca chore: organize project artifacts and docs`
- 本計畫性質：模範化、高層次、分階段整改計畫。尚未執行目標專案搬移。

## 1. 計畫目標

`gamepad-32f247` 目前已具備基本 Git 邊界與 artifact index，但 root 仍同時承載 source、release、vendor downloads、外部工具、客戶文件、工程筆記與本機 artifact。由於此專案近期沒有頻繁更新需求，適合進一步做高層次組織重構，將其整理成可作為其他嵌入式產品專案參考的模範結構。

本計畫目標：

1. 讓 root 目錄回到「專案入口」角色，而不是歷史資料倉庫。
2. 將正式文件、客戶文件、工程筆記統一納入 `docs/` 體系。
3. 將 ignored artifact 實體集中於單一 `local-artifacts/` 命名空間。
4. 將工具 source 與工具 binary / package 清楚分離。
5. 保留 firmware source tree 的 build 安全性，不急著破壞 Keil / subtree / relative path。
6. 讓 README、docs index、artifact indexes、release history 能互相對應。
7. 每一階段都能單獨 commit、檢查、回復。

## 2. 重構原則

### 2.1 Root 最小化

最終 root 應只保留：

- `README.md`
- `.gitignore`
- `firmware/`
- `docs/`
- `tools-src/`
- `scripts/`
- `artifacts-index/`
- `local-artifacts/`，但此目錄本體應被 ignore，只保留必要 README 或索引。

不建議長期留在 root 的項目：

- 外部工具 package 目錄
- vendor downloads
- release binary packages
- 客戶文件資料夾
- 草稿型 project notes
- 自製工具 binary 工作目錄

### 2.2 Source 與 Artifact 分離

Git repository 保存：

- source code
- build / release script
- README / docs / notes
- release history
- artifact index
- checksum / retention policy

Git repository 不保存：

- release package
- firmware archive
- vendor SDK download
- external test tool binary
- generated build output
- local working binary

### 2.3 歷史可追溯優先於立即美化

搬移 artifact 前必須先更新 `artifacts-index/`，確保：

- 路徑有記錄
- SHA-256 不變
- 用途不變
- 新舊位置可追溯
- Project Owner 知道哪些是工作區 artifact，不是 Git tracked source

### 2.4 Firmware source 先不大搬

`firmware/Gamepad_SN32F240B_01/` 可能牽涉：

- Keil project file
- relative include path
- release packing script
- downstream subtree publish script
- 內部 remote workflow

因此 firmware source 本體先保留原路徑。先補 README、build notes、toolchain notes；等驗證完整後，再評估是否改名或搬移。

### 2.5 每階段獨立驗收

每一階段都必須至少執行：

- `git status --short --ignored`
- `git diff --check`
- Markdown 相對連結檢查
- artifact index path / checksum spot check
- README / docs index 導航檢查

## 3. 目標結構

### 3.1 模範目標結構

```text
gamepad-32f247/
|-- README.md
|-- .gitignore
|-- docs/
|   |-- index.md
|   |-- project/
|   |   |-- overview.md
|   |   `-- legacy-notes/
|   |-- customer/
|   |   `-- f7h/
|   |-- manuals/
|   |-- outgoing-reports/
|   |-- engineering-notes/
|   |   |-- firmware/
|   |   |-- usb/
|   |   |-- linux-x360/
|   |   `-- assets/
|   `-- vendor-references.md
|-- firmware/
|   |-- README.md
|   |-- Gamepad_SN32F240B_01/
|   `-- archive-index.md
|-- tools-src/
|   |-- README.md
|   |-- self-made/
|   |   |-- at-2526-cal-center/
|   |   |-- at-2526-cal-radius/
|   |   `-- at-2526-version/
|   `-- external/
|       `-- sonix-flasher-c/
|-- scripts/
|   |-- README.md
|   |-- add-remote.bat
|   `-- push-ipd.bat
|-- artifacts-index/
|   |-- documents.md
|   |-- firmware.md
|   |-- releases.md
|   |-- tools.md
|   `-- vendor.md
`-- local-artifacts/
    |-- README.md              # optional tracked policy file
    |-- releases/              # ignored
    |-- firmware-archives/     # ignored
    |-- vendor-downloads/      # ignored
    `-- tools/                 # ignored
```

### 3.2 過渡期允許保留的 legacy root

若要降低風險，可以在 Phase 1 到 Phase 3 暫時保留：

- `Release/`
- `download/`
- `tools/`
- `AllKeyTest/`
- `AT-2526_Xbox360_Tester/`
- `Read_Joystick_Trigger_Start_ADC/`
- `Linux/`
- `at-2526-CalCenter/`
- `at-2526-CalRadius/`
- `at-2526-Version/`

但 README 必須明確標註這些是「legacy artifact placement」，不是模範最終位置。

## 4. 分階段整改計畫

### Phase 0：重構前基準凍結

目的：建立可回復、可驗證的基準。

動作：

1. 確認目前 commit 為重構基準：`e3c96ca`。
2. 建立 branch，例如 `restructure/model-layout`。
3. 匯出現況：
   - top-level tree
   - tracked file list
   - ignored artifact list
   - duplicate hash list
   - artifact index checksum
4. 確認 release package 密碼與敏感資訊不進 repo。

驗收：

- `git status --short` 無 tracked 變更。
- `git status --short --ignored` 只呈現預期 ignored artifact。
- `git diff --check` 通過。
- ProjectSchema 已記錄此計畫。

建議 commit：

```text
docs: record model restructure baseline
```

### Phase 1：建立文件入口骨架

目的：先建立目標文件體系，不立即搬大量檔案。

動作：

1. 新增 `docs/index.md`。
2. 新增 `docs/project/overview.md`，整合 root `project.md`、`quanta-joystick-2526.md` 可用資訊。
3. 新增 `firmware/README.md`。
4. 新增 `tools-src/README.md`。
5. 新增 `scripts/README.md`。
6. 更新 root `README.md`，明確指向 `docs/index.md`。

暫不做：

- 不搬 firmware source。
- 不搬 artifact 實體。
- 不刪 root legacy notes。

驗收：

- 新人從 root `README.md` 可以找到：
  - firmware source
  - build/release 說明位置
  - 文件入口
  - artifact index
  - tool source
  - ignored artifact policy
- Markdown 相對連結檢查通過。

建議 commit：

```text
docs: add project documentation entrypoints
```

### Phase 2：文件正式歸位

目的：將文件類內容收斂到 `docs/`，降低 root 與多文件資料夾的認知負擔。

動作：

1. 建立：
   - `docs/customer/f7h/`
   - `docs/manuals/`
   - `docs/outgoing-reports/`
   - `docs/engineering-notes/`
   - `docs/engineering-notes/assets/`
2. 搬移：
   - `F7H Manual/*` -> `docs/customer/f7h/`
   - `document/AT2526_*.docx/pdf` -> `docs/manuals/`
   - `document/outgoing-reports/*` -> `docs/outgoing-reports/`
   - `notebook/*.md` -> topic-specific `docs/engineering-notes/`
   - `notebook/image/*` -> `docs/engineering-notes/assets/`
   - root `project.md`、`quanta-joystick-2526.md` -> `docs/project/legacy-notes/` 或整合後移除
3. 更新 `artifacts-index/documents.md`。
4. 更新 README / docs index 所有連結。

風險：

- Markdown 圖片相對路徑會改變。
- 舊路徑若外部有人引用，會失效。

緩解：

- 使用 `git mv`。
- 搬移後跑 Markdown link checker。
- 在 `docs/index.md` 記錄「文件已由 legacy path 搬移」。

驗收：

- root 不再有文件草稿。
- `document/` 與 `F7H Manual/` 可以消失或只留 redirect README。
- 所有 tracked docs 都能從 `docs/index.md` 找到。

建議 commit：

```text
docs: consolidate project documentation under docs
```

### Phase 3：Artifact 實體集中到 local-artifacts

目的：讓 root 只留正式結構，ignored artifacts 不再散落。

動作：

1. 建立 `local-artifacts/README.md`。
2. 更新 `.gitignore`：
   - ignore `local-artifacts/**`
   - allow `!local-artifacts/README.md`
3. 搬移 ignored artifact：
   - `Release/*.7z` -> `local-artifacts/releases/`
   - `firmware/*.7z` -> `local-artifacts/firmware-archives/`
   - `download/*` -> `local-artifacts/vendor-downloads/`
   - `tools/*` -> `local-artifacts/tools/vendor-and-inspection/`
   - `AllKeyTest/` -> `local-artifacts/tools/external/all-key-test/`
   - `AT-2526_Xbox360_Tester/` -> `local-artifacts/tools/external/xbox360-tester/`
   - `Read_Joystick_Trigger_Start_ADC/` -> `local-artifacts/tools/external/hid-trigger-adc/`
   - `Linux/*.7z` -> `local-artifacts/tools/linux-packages/`
   - `at-2526-CalCenter/`、`at-2526-CalRadius/`、`at-2526-Version/` -> `local-artifacts/tools/self-made-binaries/`
4. 更新：
   - `artifacts-index/releases.md`
   - `artifacts-index/firmware.md`
   - `artifacts-index/vendor.md`
   - `artifacts-index/tools.md`
   - root `README.md`

注意：

- 這階段主要搬 ignored files。Git 不會直接追蹤搬移結果，但 index 裡的 path 必須更新。
- 搬移前後需用 SHA-256 spot check 確認 artifact 未變。

驗收：

- root 不再直接顯示 ignored tool/vendor/release 目錄。
- `git status --short --ignored` 只顯示 `local-artifacts/` 與必要 ignored build/artifact。
- artifact index 所有路徑都存在於新位置。
- checksum 不變。

建議 commit：

```text
chore: centralize local artifacts under local-artifacts
```

### Phase 4：工具 source 模範化

目的：明確區分自製工具 source 與外部工具 source。

動作：

1. 建立：
   - `tools-src/self-made/`
   - `tools-src/external/`
2. 搬移：
   - `tools-src/at-2526-CalCenter/` -> `tools-src/self-made/at-2526-cal-center/`
   - `tools-src/at-2526-CalRadius/` -> `tools-src/self-made/at-2526-cal-radius/`
   - `tools-src/at-2526-Version/` -> `tools-src/self-made/at-2526-version/`
   - `tools-src/SonixFlasherC/` -> `tools-src/external/sonix-flasher-c/`
3. 新增各工具 README：
   - 用途
   - build command
   - output artifact 位置
   - source ownership
4. 更新 `artifacts-index/tools.md` 中 source 對應說明。

風險：

- Makefile / script 若使用相對路徑，需要驗證。
- 工具名稱變更會影響人工習慣。

驗收：

- `tools-src/README.md` 可解釋所有工具。
- 每個工具 source 目錄可被辨識 ownership。
- 自製工具 binary 不進 Git。

建議 commit：

```text
refactor: organize tool sources by ownership
```

### Phase 5：Firmware source 文件化與可重建性

目的：不大搬 firmware source，但補足可維護性。

動作：

1. 補強 `firmware/README.md`：
   - active source path
   - MCU / product / project ID
   - Keil version / pack / SDK
   - build steps
   - expected outputs
   - release packing flow
   - relation to `scripts/push-ipd.bat`
2. 補 `firmware/Gamepad_SN32F240B_01/README.md`：
   - source tree overview
   - `develop/`、`Interface/`、`Usb/`、`UsbHid/`、`RTE/` 職責
3. 補 `docs/engineering-notes/firmware/architecture.md`。
4. 檢查 `pack-release.bat` 是否輸出到 release artifact policy 指定位置。

驗收：

- clean checkout 後，工程師知道如何取得 vendor artifact 與 build。
- firmware source tree 每個主要目錄有責任說明。
- release package 產生流程有文件。

建議 commit：

```text
docs: document firmware build and source layout
```

### Phase 6：可選的 firmware source 改名 / 子專案化

目的：只有在 Phase 5 驗證後才考慮。這是高風險階段，不是必做。

可能方向：

```text
firmware/
`-- at2526-gamepad/
```

取代：

```text
firmware/
`-- Gamepad_SN32F240B_01/
```

前置條件：

1. Keil project 能正常開啟。
2. include path 已更新。
3. `pack-release.bat` 已更新。
4. `scripts/add-remote.bat`、`scripts/push-ipd.bat` 已更新。
5. downstream remote / subtree 流程已驗證。

若任一條件不滿足，保留原路徑。

建議 commit：

```text
refactor: rename firmware source root
```

## 5. 決策清單

執行前需 Project Owner 確認：

1. 是否接受新增 `docs/` 作為正式文件入口？
2. 是否接受將 `F7H Manual/` 搬入 `docs/customer/f7h/`？
3. 是否接受將 `document/` 內容搬入 `docs/manuals/` 與 `docs/outgoing-reports/`？
4. 是否接受將 `notebook/` 內容搬入 `docs/engineering-notes/`？
5. 是否接受新增 `local-artifacts/` 並搬移所有 ignored artifact？
6. `local-artifacts/README.md` 是否要 tracked？
7. artifact 實體是否仍保留在專案 working tree，或改移到外部 artifact storage？
8. `tools-src/` 是否接受按 ownership 分流為 `self-made/` 與 `external/`？
9. `firmware/Gamepad_SN32F240B_01/` 是否暫時保留原路徑？
10. 是否需要維持任何 legacy path 給外部腳本或人工流程？

## 6. 建議執行順序

建議先執行到 Phase 5，Phase 6 暫列可選。

優先順序：

1. Phase 0：基準凍結
2. Phase 1：文件入口骨架
3. Phase 2：文件正式歸位
4. Phase 5：firmware source 文件化
5. Phase 4：工具 source 模範化
6. Phase 3：artifact 實體集中
7. Phase 6：firmware source 改名，暫不建議立即執行

說明：

- Phase 3 搬 artifact 實體雖然多數是 ignored 檔案，但牽涉 checksum 與人工習慣，建議等 docs/index 與 README 穩定後再做。
- Phase 4 可在 Phase 2 後執行，但若工具 source 路徑會被 docs 引用，應先完成 docs 入口。
- Phase 6 風險最高，應最後做，而且必須能實測 build / subtree。

## 7. 每階段標準驗收指令

每階段完成後至少檢查：

```powershell
git status --short
git status --short --ignored
git diff --check
git ls-files -ci --exclude-standard
```

Markdown 連結檢查：

```text
檢查所有 tracked *.md 的相對連結是否存在。
外部 URL 不在本地檢查範圍。
```

artifact 檢查：

```text
抽查 artifact index 記錄的檔案是否存在。
抽查搬移前後 SHA-256 是否一致。
```

敏感資訊檢查：

```text
掃描 password、token、secret、private key、pfx、pem、key 等字串。
release package credential 不得明文進 repo。
```

## 8. 完成標準

當下列條件都成立，可視為高層次組織重構完成：

1. root 目錄只剩入口與主要一級結構。
2. 所有文件能從 `docs/index.md` 導航。
3. 所有 artifact 實體集中於 `local-artifacts/` 或外部 artifact storage。
4. 所有 artifact 都有 index、checksum、用途、保存位置。
5. source tree 不混入 generated build output。
6. 工具 source 與工具 binary 完全分離。
7. README 能說明專案用途、build 入口、release 入口、artifact policy。
8. `git status --short` 乾淨。
9. `git diff --check` 通過。
10. Project Owner 確認 legacy path 不再被外部流程依賴。

## 9. 建議第一步

建議從 Phase 1 開始：

1. 新增 `docs/index.md`
2. 新增 `firmware/README.md`
3. 新增 `tools-src/README.md`
4. 新增 `scripts/README.md`
5. 更新 root `README.md`

這一階段幾乎不搬檔，不破壞 Keil、不影響 release、不影響 artifact checksum，是最適合開始的模範化第一步。
