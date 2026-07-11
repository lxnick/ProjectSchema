# gamepad-32f247 專案架構診斷報告

- 目標專案：`C:\Project\gamepad-32f247`
- 診斷日期：2026-07-11
- 診斷範圍：路徑配置、命名一致性、Git 邊界、文件與 artifact 分流、路徑內容匹配度、後續整改方向。
- 本次動作：只讀取目標專案並產出診斷；未修改 `gamepad-32f247`。

## 1. 總結判定

`gamepad-32f247` 目前已完成第一輪關鍵清理，Git 邊界比整理前明確許多：source、正式文件、release history、artifact index 已進 Git；工具 binary、release package、vendor downloads、firmware archives 已被 ignore 並由 `artifacts-index/` 記錄。

但若以「完整、長期可維護的產品專案」標準檢查，目前仍屬於 **可管理的過渡型結構**，不是最終理想結構。主要問題不是 Git 追蹤狀態，而是 root 目錄仍同時承載 source、artifact、外部工具、客戶文件、vendor 下載、筆記與 release 封包；新成員進入專案時，仍需先理解多個歷史命名與例外規則。

嚴格評級：

| 面向 | 評級 | 判定 |
|---|---|---|
| Git 邊界 | B+ | tracked / ignored 邊界已可接受，但 `.gitignore` 還有歷史殘留與可讀性問題。 |
| Root 目錄清晰度 | C+ | artifact/tool/customer/vendor 仍直接並列於 root，認知負擔偏高。 |
| Source tree 可維護性 | B | firmware source 已收斂，但 `firmware/` 同時放 source 與 source archive。 |
| 文件治理 | B- | 有索引，但 `document/`、`F7H Manual/`、`notebook/`、root overview 尚未統一成文件體系。 |
| Artifact 管理 | B | 已索引並 ignore，但 artifact 實體仍散在 root 多個目錄。 |
| 命名一致性 | C | 同時存在 PascalCase、space、underscore、kebab-case、大小寫混用。 |
| 新人入口 | B- | README 已改善，但還缺 build/test/release 操作入口與 docs index。 |

## 2. 現況盤點

整體檔案分布：

| 指標 | 數值 |
|---|---:|
| 檔案數 | 209 |
| 目錄數 | 47 |
| 總容量 | 約 99.85 MB |

Top-level 容量分布：

| 路徑 | 檔案數 | 容量 | 判讀 |
|---|---:|---:|---|
| `download/` | 5 | 52.30 MB | 最大容量來源，屬 vendor downloads / SDK artifact。 |
| `document/` | 6 | 11.92 MB | 專案文件與正式發出報告混合，但已有 `outgoing-reports/` 分流。 |
| `AllKeyTest/` | 1 | 9.71 MB | 外部測試工具 artifact。 |
| `AT-2526_Xbox360_Tester/` | 2 | 5.42 MB | 外部測試工具與隨附手冊。 |
| `Release/` | 8 | 5.30 MB | release history + ignored release packages。 |
| `firmware/` | 108 | 4.77 MB | firmware source + ignored firmware source archives / SDK archive。 |
| `F7H Manual/` | 4 | 3.91 MB | 客戶提供文件。 |
| `tools/` | 7 | 2.24 MB | 外部工具 packages / tool note / retained executable。 |
| `notebook/` | 23 | 1.19 MB | 工程筆記、圖片、pinout spreadsheet。 |
| `Linux/` | 3 | 1.03 MB | Linux tool packages；名稱與用途不完全匹配。 |
| `tools-src/` | 24 | 0.36 MB | 自製工具與 SonixFlasherC source。 |

Tracked top-level 分布：

| 路徑 | tracked 檔案數 | 判讀 |
|---|---:|---|
| `firmware/` | 100 | 主要 source tree。 |
| `tools-src/` | 24 | 工具 source。 |
| `notebook/` | 23 | 工程筆記。 |
| `document/` | 6 | 專案文件與正式報告。 |
| `artifacts-index/` | 5 | artifact 索引。 |
| `F7H Manual/` | 4 | 客戶文件。 |
| `scripts/` | 2 | Git subtree helper。 |
| root markdown | 2 | `project.md`、`quanta-joystick-2526.md`。 |

## 3. 主要問題

### P1：Root 目錄仍然承擔太多角色

目前 root 同時放：

- source 入口：`firmware/`
- 工具 source：`tools-src/`
- 工具 binary/package artifact：`tools/`、`AllKeyTest/`、`AT-2526_Xbox360_Tester/`、`Read_Joystick_Trigger_Start_ADC/`、`Linux/`
- 自製工具 binary 工作區：`at-2526-CalCenter/`、`at-2526-CalRadius/`、`at-2526-Version/`
- release artifact：`Release/`
- vendor downloads：`download/`
- customer docs：`F7H Manual/`
- project docs：`document/`
- engineering notes：`notebook/`

這些類型都合理存在，但直接並列於 root 會讓 root 成為「歷史倉庫」，而不是「產品專案入口」。目前靠 README 和 `.gitignore` 解釋規則，仍然需要人腦記憶哪些目錄是 source、哪些是 ignored artifact。

整改方向：

1. root 保留 `README.md`、`.gitignore`、`firmware/`、`tools-src/`、`scripts/`、`docs/`、`artifacts-index/`。
2. ignored artifact 實體集中到單一命名空間，例如 `_artifacts/` 或 `local-artifacts/`。
3. 客戶文件、正式文件、工程筆記逐步整合到 `docs/`。

### P1：Artifact 實體雖已 ignore，但散落在多個 root 目錄

已經被 ignore 的 artifact 包含：

- `Release/*.7z`
- `download/`
- `tools/`
- `AllKeyTest/`
- `AT-2526_Xbox360_Tester/`
- `Read_Joystick_Trigger_Start_ADC/`
- `Linux/`
- `at-2526-CalCenter/`
- `at-2526-CalRadius/`
- `at-2526-Version/`
- `firmware/*.7z`

這些都已由 `artifacts-index/` 記錄，但路徑本身仍很分散。嚴格來說，這是「Git 邊界合格，實體架構未完全合格」。

整改方向：

```text
local-artifacts/
|-- releases/
|-- vendor-downloads/
|-- firmware-archives/
|-- tools/
|   |-- external/
|   |-- self-made-binaries/
|   `-- linux-packages/
`-- README.md
```

若暫時不搬實體 artifact，至少應在 README 明確標註「root 內這些 ignored 目錄是過渡位置」。

### P1：命名風格混雜

目前命名同時存在：

- 空白：`F7H Manual`
- Pascal / title case：`Release`、`Linux`
- underscore：`Read_Joystick_Trigger_Start_ADC`
- hyphen：`tools-src`、`artifacts-index`
- product prefix：`AT-2526_Xbox360_Tester`
- legacy tool name：`at-2526-CalCenter`、`at-2526-Version`

這不會立即造成 build 錯誤，但會降低路徑可預測性。特別是 Windows 專案日後若被 Linux/CI/CD 使用，含空白與大小寫混用的路徑會增加腳本維護成本。

整改方向：

- 新增路徑採用 lower-kebab-case。
- 歷史路徑若需保留，可在 README 標註 legacy。
- 下階段若搬移，建議：
  - `F7H Manual/` -> `docs/customer/f7h/`
  - `document/` -> `docs/project/`
  - `document/outgoing-reports/` -> `docs/outgoing-reports/`
  - `download/` -> `local-artifacts/vendor-downloads/`
  - `Linux/` -> `local-artifacts/tools/linux-packages/`

## 4. 路徑逐項診斷

### `firmware/`

現況：

- `firmware/Gamepad_SN32F240B_01/` 是主要 tracked firmware source tree。
- `firmware/*.7z` 是 ignored firmware source archive。
- `firmware/SN32F240B_CMSIS Firmware Library_V1.4.7z` 是 vendor SDK archive。

問題：

1. `firmware/` 同時代表 source root 與 archive storage。
2. `Gamepad_SN32F240B_01` 命名偏向歷史 Keil/SDK project 名，不直接反映產品代號 `AT2526`。
3. `firmware/Gamepad_SN32F240B_01/README.md` 內容過短，無法支撐 clean checkout 後建置。
4. source tree 內有 `develop/`、`Interface/`、`Usb/`、`UsbHid/`、`RTE/` 等結構，符合嵌入式/Keil 專案慣例，但沒有一份 architecture note 解釋各層責任。

建議：

- 短期保留現路徑，避免破壞 Keil project 與 subtree script。
- 新增 `firmware/README.md`，明確說明：
  - active source path
  - toolchain / Keil version
  - build steps
  - release package 對應方式
  - archive 為 ignored artifact，不是 source
- 中期可考慮：

```text
firmware/
|-- README.md
|-- Gamepad_SN32F240B_01/
`-- archive-index.md
```

若未來要大搬移，應先確認 Keil project、relative include、subtree publish script 全部可更新。

### `Release/`

現況：

- `Release/release-history.md` tracked。
- release packages ignored，但仍放在 `Release/`。
- `artifacts-index/releases.md` 記錄 checksum。

優點：

- release history 與 packages colocated，人工查找容易。
- Git 中只追蹤 release history，不追蹤 package。

問題：

1. `Release/` 大寫，與 lower-kebab style 不一致。
2. `Release/` 內同時有 tracked metadata 與 ignored binary packages，邏輯上可接受，但需 README 明確約束。
3. release history 仍需持續維護：任何新增 `.7z` 必須同步更新 `release-history.md` 與 `artifacts-index/releases.md`。

建議：

- 短期保留。
- 新增 release 作業規則：package 進 `Release/` 前必須先有版本、checksum、release-history 條目。
- 若未來導入 GitHub Releases 或 artifact storage，`Release/` 可退化為只保留 `release-history.md`。

### `document/`

現況：

- 保存 project manual source/export。
- `document/outgoing-reports/` 保存正式發出報告。

問題：

1. `document/` 是單數，與常見 `docs/` 慣例不一致。
2. manual、report、可能的規格/客戶交付件未形成完整 docs hierarchy。
3. `document/outgoing-reports/` 是合理分流，但仍在 `document/` 下，未建立 `docs/index.md`。

建議：

短期：

```text
document/
|-- README.md
|-- manuals/
`-- outgoing-reports/
```

中期：

```text
docs/
|-- index.md
|-- project-manuals/
|-- outgoing-reports/
|-- customer/
|   `-- f7h/
|-- engineering-notes/
`-- vendor-references.md
```

### `F7H Manual/`

現況：

- 客戶提供文件，tracked。
- 目錄名含空白與大寫。

問題：

1. 命名不利於 CLI / script。
2. `F7H Manual/` 和 `document/` 都是文件，對新成員而言必須先知道「客戶文件」與「專案文件」分界。

建議：

- 下階段移到 `docs/customer/f7h/`。
- 原有路徑如擔心外部引用，可先保留 README 轉向或在主 README 明確標註舊路徑。

### `download/`

現況：

- vendor PDFs 與 SDK zip。
- ignored，並由 `artifacts-index/vendor.md` 記錄。

問題：

1. 名稱太泛用，無法看出是 vendor reference / SDK artifact。
2. 容量最大，佔 52.30 MB，但 root 上只以 `download/` 呈現，治理意義不足。
3. `notebook/sn32f240b-quick-start.md` 仍提到舊 SDK 展開目錄路徑，表示 vendor source/reference 的取得流程尚未完全文件化。

建議：

- 改名或搬移到 `local-artifacts/vendor-downloads/`。
- 若不搬，至少加 `download/README.md`，說明其為 ignored vendor artifact cache。
- 在 `docs/vendor-references.md` 或 `artifacts-index/vendor.md` 補「使用情境」欄位：datasheet、quick start、SDK、QTP tool 等。

### `tools-src/`

現況：

- 保存自製工具 source 與 SonixFlasherC source。
- tracked。

優點：

- 已和 binary 分離，是目前架構中最正確的分流之一。

問題：

1. `SonixFlasherC` 是外部原始碼；自製工具和外部工具 source 同放 `tools-src/`，但還沒有 ownership 標註。
2. `at-2526-CalRadius` 內同時有 `at-2526-calcenter.c` 與 `at-2526-calradius.c`，名稱容易讓人誤解。
3. 沒有 `tools-src/README.md` 說明每個工具用途、build command、輸出 artifact 放哪裡。

建議：

```text
tools-src/
|-- README.md
|-- self-made/
|   |-- at-2526-cal-center/
|   |-- at-2526-cal-radius/
|   `-- at-2526-version/
`-- external/
    `-- sonix-flasher-c/
```

若不搬移，至少先新增 `tools-src/README.md`。

### `tools/`、`AllKeyTest/`、`AT-2526_Xbox360_Tester/`、`Read_Joystick_Trigger_Start_ADC/`

現況：

- 都是 ignored external/self-made tool artifact。
- 已由 `artifacts-index/tools.md` 記錄。

問題：

1. 這些工具 artifact 直接散在 root，不利於 root 掃描。
2. `tools/` 內有 vendor package、external tester、URL、tool note；其他工具則在 root 各自成目錄，分類不一致。
3. `Read_Joystick_Trigger_Start_ADC` 使用 underscore + 動詞式名稱，不像穩定 artifact category。

建議：

集中到：

```text
local-artifacts/tools/
|-- external/
|   |-- all-key-test/
|   |-- xbox360-tester/
|   |-- hid-trigger-adc/
|   `-- xinput-test/
|-- vendor/
|   |-- sonix-usb-mcu-isp/
|   `-- sn32f240b-blank/
|-- inspection/
|   `-- usb-tree-view/
`-- self-made-binaries/
```

短期可先不搬，但 README 要標示 root 工具目錄是 legacy artifact placement。

### `Linux/`

現況：

- 保存 Linux tool package `.7z`。

問題：

1. 名稱 `Linux/` 看起來像 Linux source / platform layer，但實際是 tool package archive。
2. 與 `tools-src/` 和 `tools/` 的關係不直觀。

建議：

- 改為 `local-artifacts/tools/linux-packages/`。
- 若保留 `Linux/`，需在 README 明確標註「Linux tool packages only」。

### `notebook/`

現況：

- 工程筆記、X360/USB notes、圖片、pinout xlsx。

優點：

- 已比 root 分散文件更清楚。
- `notebook/README.md` 已有索引。

問題：

1. `notebook/` 名稱偏個人筆記，不像團隊正式知識庫。
2. 內容混合 experiment、guide、descriptor dump、pinout spreadsheet、images。
3. 部分筆記仍含亂碼/草稿痕跡，例如 `sn32f240b-quick-start.md`。

建議：

- 短期保留，作為 engineering notes。
- 中期搬到 `docs/engineering-notes/`，並拆：
  - `docs/engineering-notes/usb/`
  - `docs/engineering-notes/linux-x360/`
  - `docs/engineering-notes/firmware/`
  - `docs/assets/`

### root markdown：`project.md`、`quanta-joystick-2526.md`

現況：

- 仍在 root。
- 內容像早期草稿，有重複段落、未完成句子、甚至產品代號疑似 typo：`AT-2560` vs `AT2526`。

問題：

1. root 文件應該是高可信入口；目前這兩份不夠成熟。
2. `project.md` 與 `README.md` 功能重疊。
3. `quanta-joystick-2526.md` 中規格描述不完整，留在 root 會提高誤讀風險。

建議：

- 將可用內容合併到 `README.md` 或 `docs/project-overview.md`。
- 原檔移到 `docs/engineering-notes/legacy/` 或刪除前先由 Project Owner 確認。
- 修正 `AT-2560` / `AT2526` 代號不一致。

### `scripts/`

現況：

- `add-remote.bat`、`push-ipd.bat` 是 Git subtree/internal remote helper。

優點：

- 已從 root 移出，方向正確。

問題：

1. 尚缺 `scripts/README.md`。
2. script 直接操作 internal remote，使用前缺少警告與前置條件。

建議：

- 新增 `scripts/README.md`，列出每支 script 的用途、前置條件、風險。
- script 內可加註解，避免誤推。

### `.gitignore`

現況：

- 有效地排除了 release packages、vendor downloads、tools artifact、firmware archives。

問題：

1. 仍有整理前殘留，例如 `document/MP5 Writer_V1.15/`、`document/SN32F240B_Startkit_Package_V1.8R/` 等。
2. 缺少區塊註解，可讀性不足。
3. 同時有 broad ignore 與 specific ignore，未分成「legacy」、「artifact」、「build output」、「tool binary」。

建議：

重寫成區塊式：

```gitignore
# Legacy expanded vendor packages
document/MP5 Writer_V1.15/
...

# Release artifacts
Release/*
!Release/release-history.md

# Firmware artifacts
firmware/*.7z
firmware/Hex/

# Local tool artifacts
tools/
AllKeyTest/
...
```

## 5. 建議目標結構

理想結構可分兩階段。

### Phase A：低風險目標

不搬動 firmware source 與 release package，只補入口與說明：

```text
gamepad-32f247/
|-- README.md
|-- .gitignore
|-- firmware/
|   |-- README.md
|   |-- Gamepad_SN32F240B_01/
|   `-- *.7z                  # ignored, indexed
|-- Release/
|   |-- release-history.md
|   `-- *.7z                  # ignored, indexed
|-- docs/
|   |-- index.md
|   |-- project/
|   |-- customer/
|   |-- outgoing-reports/
|   `-- engineering-notes/
|-- tools-src/
|   `-- README.md
|-- scripts/
|   `-- README.md
|-- artifacts-index/
|-- download/                 # ignored legacy vendor cache
|-- tools/                    # ignored legacy tool cache
`-- local artifact dirs       # documented as transition
```

### Phase B：理想目標

將 ignored artifact 實體集中：

```text
gamepad-32f247/
|-- README.md
|-- docs/
|-- firmware/
|   `-- Gamepad_SN32F240B_01/
|-- tools-src/
|   |-- self-made/
|   `-- external/
|-- scripts/
|-- artifacts-index/
`-- local-artifacts/          # ignored
    |-- releases/
    |-- firmware-archives/
    |-- vendor-downloads/
    `-- tools/
```

Git 中只保留 `local-artifacts/README.md` 或索引，不保留 artifact 本體。

## 6. 建議整改順序

### P1：文件入口補強

1. 新增 `docs/index.md`。
2. 新增 `firmware/README.md`。
3. 新增 `tools-src/README.md`。
4. 新增 `scripts/README.md`。
5. 將 `project.md`、`quanta-joystick-2526.md` 合併或移入 `docs/project/legacy/`。

### P2：命名與 artifact 位置收斂

1. 設定新路徑命名規則：lower-kebab-case。
2. 將 `F7H Manual/` 移到 `docs/customer/f7h/`。
3. 將 `document/` 逐步改為 `docs/`。
4. 決定 ignored artifact 是否集中到 `local-artifacts/`。

### P3：工具與 artifact 實體歸位

1. 將 root ignored tool dirs 集中。
2. 將 `Linux/` 更名或搬移為 Linux tool package 類別。
3. 將 self-made tool binary dirs 移入 tool artifact 區。
4. 更新 `artifacts-index/tools.md` checksum 與路徑。

### P4：Firmware source 結構說明與 build 可重現性

1. 補 toolchain / Keil / pack / SDK 版本說明。
2. 補 clean checkout build steps。
3. 確認 `pack-release.bat` 的輸出位置與 release policy。
4. 如未來要搬動 firmware source，再同步更新 Keil project、subtree script、README。

## 7. 嚴格結論

目前 `gamepad-32f247` 已從「混雜工作目錄」整理成「有 Git 邊界與 artifact index 的可控專案」。這是很大的改善。

但作為完整產品專案，它仍有三個結構債：

1. root 還是太擁擠，artifact 與正式 source 並列。
2. 文件體系還沒有收斂到單一 `docs/` 入口。
3. ignored artifact 實體雖可追溯，但散落於多個 legacy 目錄。

下一階段不建議急著大搬 firmware source；應先補 `docs/index.md`、`firmware/README.md`、`tools-src/README.md`、`scripts/README.md`，再決定是否導入 `local-artifacts/` 作為單一 artifact cache。這樣風險最低，也最符合目前已建立的 ProjectSchema 規則。
