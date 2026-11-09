# Passport 專案收斂與開發流程修訂計畫（草案）

文件狀態：Draft v0.1  
日期：2026-10-14  
適用專案：`C:\Project\Passport`  
目的：在不降低安全門檻的前提下，恢復可預測的完成目標、進度控制、推進效率與資源使用。

## 1. 執行摘要

Passport 的主要問題不是缺少工程或安全流程，而是安全切片流程同時承擔了產品規劃、問題診斷、實作、驗收和是否結案的決策。每個局部切片都能完成，但新的實機結果會持續建立下一個切片，導致專案沒有穩定終點。

本計畫採取五項改變：

1. 先選定一個版本目標，將完整 MVP、Windows Preview 和單一安全切片分開管理。
2. 設置一名 Completion Owner，只有此角色能改變版本完成定義和阻擋項目。
3. 將工作分為產品交付、缺陷修復、安全變更、診斷調查和後續改善五類，不再全部套用相同流程。
4. 安全審查維持嚴格，但只對安全邊界或 production authority 的實質變更啟動完整設計／實作雙重審查。
5. 建立一頁式權威狀態、驗證證據快取及明確停止條件，避免每輪重建全部上下文。

## 2. 本次收斂目標

### 2.1 建議採用的短期目標

短期唯一目標建議定義為：

> 從 Task 235 的精確 reviewed revision，完成必要 rereview、一次受控 coherent candidate 驗收，以及下一個 Windows Private Preview 的 release audit；除 release blocker 外，不再新增本版本切片。

短期目標不包含：

- Android 功能補齊；
- 完整 MVP 宣告；
- Low finding、一般 robustness 或可觀察性改善；
- 新功能、UX 美化或架構整理；
- 未經實際證據證明會阻擋本版的理論風險；
- 已知但不影響本版核心流程的歷史技術債。

### 2.2 版本完成定義（Definition of Done）

本 Windows Preview 只有在以下條件全部成立時完成：

1. Task 235 或其必要 rereview 沒有未關閉的 Medium／High finding。
2. 精確 reviewed commit 的 focused tests、必要完整測試、靜態分析及 Release build 通過。
3. 一次受控 installed-profile acceptance 完成；核心路徑成功，或失敗屬已明確接受且不阻擋發布的限制。
4. Release audit 對精確 commit 和 artifact 給出無條件 GO 或 GO WITH NON-BLOCKING FINDINGS。
5. 文件、artifact hash、版本號與實際 UI 一致。
6. Completion Owner 簽署「版本範圍未再擴張」及已知限制清單。

達到上述條件後，版本必須結案。新 Low finding 和非阻擋改善進入下一版本 backlog，不得重開本版。

## 3. 工作重新分類

任何新項目進入流程前，必須先被分類；未分類不得開始實作或建立 review request。

| 類型 | 定義 | 預設流程 | 是否阻擋當前版本 |
|---|---|---|---|
| R：Release blocker | 資料遺失、金鑰／權限繞過、主要使用流程不可用、artifact 不可信 | 完整安全或 release 流程 | 是 |
| S：Security boundary change | 改變 authority、驗證、secret lifetime、durability、刪除、migration、production gate | `secure-slice-delivery` 完整流程 | 由嚴重度決定 |
| D：Diagnostic investigation | 只縮小失敗來源，不改變產品 authority | 診斷計畫、聚焦測試、一次結果報告 | 否，除非正在定位 R 類問題 |
| P：Product/UX change | 使用流程、文字、一般功能；不改變安全邊界 | 一般設計／實作／測試 | 由 Completion Owner 決定 |
| H：Hardening/backlog | Low finding、robustness、維護性、更多覆蓋 | 排入下一版本 | 否 |

分類規則：

- Reviewer 可以提出 finding 和建議嚴重度，但不能單方面把 H 或 P 升格為當前版本 blocker。
- Security Lead 可將項目升格為 S；必須寫明被改變的安全 invariant。
- Completion Owner 決定項目是否阻擋目前版本，並留下簡短理由。
- 同一問題不得同時以不同名稱建立多個 active 項目。

## 4. 新角色與權責

一人可以兼任多個角色，但每次決策必須明確標示正在使用哪個角色。Security Reviewer 不得兼任同一切片的 Implementer；Completion Owner 可以是專案擁有者。

### 4.1 Completion Owner（完成責任人）

負責：

- 定義當前版本目標與完成條件；
- 維護唯一 active blocker；
- 接受、延後或拒絕新工作；
- 決定 Low／非阻擋 finding 的版本歸屬；
- 在門檻滿足後強制結案；
- 核准任何範圍或日期變更。

不得：

- 覆蓋未關閉的 Medium／High 安全 finding；
- 要求 reviewer 先給 GO 再補證據；
- 在未留下 scope-change record 時擴張版本。

每輪固定輸出：

```text
Release goal:
Current blocker:
Exit condition:
Accepted limitations:
Deferred items:
Scope changed: yes/no
Decision: continue / release-candidate / stop / close
```

### 4.2 Delivery Manager（進程管理者）

負責：

- 維護一頁式 `CURRENT-STATE.md`；
- 每個項目只能有一個狀態與一個下一步；
- 限制 WIP：全專案同時最多一個安全切片和一個非安全工作；
- 記錄 cycle time、審查輪數、測試成本及 reopen 次數；
- 確認每次工作符合停止條件，不自行生成新範圍。

不得：

- 使用追加式長篇日誌取代目前狀態；
- 因「順便可以改善」而開啟相鄰工作；
- 在 blocker 未分類前安排實作。

### 4.3 Implementer（實作者）

負責：

- 只改動已批准的精確範圍；
- 先執行 focused tests；
- 提供 changed files、行為差異和失敗路徑證據；
- 將額外發現回報為候選項目，不直接納入實作。

標準指示：

```text
你是 Implementer。只完成下列已批准工作，不擴張相鄰功能。
Objective: <單一結果>
Classification: <R/S/D/P/H>
Allowed files: <精確清單>
Preserved invariants: <清單>
Focused verification: <命令／情境>
Stop when: <可觀察條件>
Out-of-scope findings: 記錄後停止，不自行修正。
```

### 4.4 Security Reviewer（安全審查者）

負責：

- 只判斷已聲明的安全邊界與 invariants；
- finding 必須包含可利用／可失敗路徑、嚴重度及最小 remediation；
- 區分 release-blocking 和 non-blocking；
- 對未變更區域引用既有證據，不要求無理由重審全系統。

不得：

- 將一般可維護性或偏好列為 Medium；
- 用模糊可能性要求無限擴張範圍；
- 在同一 finding 中同時要求修正和新架構；
- 把 Low finding 變成自動 rereview。

標準指示：

```text
你是獨立 Security Reviewer。只審查指定 boundary 和 changed files。
先輸出標準 Result。
每個 finding 必須列出：Severity、violated invariant、concrete failure path、
release impact、minimum required remediation。
Medium/High 才阻擋目前階段。Low 預設進入 backlog，除非能證明其阻擋本版。
不要為未變更且已有 commit-bound evidence 的範圍要求重新審查。
```

### 4.5 Verification Owner（驗證責任人）

負責：

- 建立 commit-bound evidence manifest；
- 判定哪些證據可重用、哪些因 changed paths 必須失效；
- 控制 focused、integration 和 release 三層測試；
- 報告情境覆蓋和實際失敗，不只報測試數量。

測試層級：

| 層級 | 觸發時間 | 內容 |
|---|---|---|
| V1 Focused | 每次程式變更 | 受影響單元、失敗路徑、編譯檢查 |
| V2 Integration | implementation review 前；或跨層邊界改變 | 相關 Rust／Flutter／native 組合及一種必要 build |
| V3 Release | coherent candidate／release audit | 全套測試、analyze、Release build、artifact checks |

同一 commit 的 V3 證據不得因純文件或 review request 變更而重跑。任何重跑要求都必須標示使證據失效的 changed path 或環境因素。

### 4.6 Context Curator（上下文管理者）

負責：

- 將歷史流水帳封存為 audit trail；
- 維護不超過約 200 行的當前狀態文件；
- 為每個 active item 建立小型 context pack；
- 避免代理搜尋 build、worktree、artifact 和歷史副本。

context pack 只包含：

1. 當前目標和分類；
2. 權威設計；
3. 最近一次適用 review 結論摘要；
4. 精確 changed files；
5. 必須維持的 invariants；
6. 可重用的 evidence manifest；
7. 唯一下一步和停止條件。

## 5. 變更切入方法

### 5.1 從「找到下一個切片」改成「關閉版本差距」

舊方法：

```text
收到回饋
→ 再分類一層錯誤
→ 建立新安全切片
→ 全流程審查
→ 實機再試
→ 收到更細回饋
```

新方法：

```text
定義版本成功情境
→ 建立 failure tree 與可觀察點
→ 一次收集最小必要診斷證據
→ 找到最小根因集合
→ 決定哪些是本版 blocker
→ 對 blocker 做一個 coherent correction
→ 一次完整 release 驗收
→ 結案
```

### 5.2 診斷先行，但診斷不自動成為安全切片

對 real-profile 問題，先建立一份 Diagnostic Charter：

```text
User-visible failure:
Known-good boundary:
Candidate causes:
Data permitted to observe:
Data prohibited to observe:
Maximum diagnostic rounds:
Decision produced by this investigation:
Stop condition:
```

原則：

- 一個問題最多進行兩輪逐層分類；第二輪仍不能定位，就必須重新設計一次性、固定分類且不洩漏資料的診斷接口。
- 診斷程式碼預設不得進入 production，除非另行分類為產品可觀察性功能。
- 每次 real-profile acceptance 必須回答預先列出的決策問題；不能只得到「再縮小一點」。

### 5.3 以變更風險決定審查深度

| 變更 | 必要審查 |
|---|---|
| 文件、非權威文字、測試描述 | 一般 review；不啟動安全雙審 |
| 純診斷分類且不改 authority／資料輸出 | focused implementation review |
| 安全 invariant 的測試補強、產品碼不變 | focused review；沿用原 design authority |
| authority、認證、key、durability、deletion、migration、production gate | 完整 design + implementation security review |
| Release candidate／artifact | release audit |

### 5.4 限制 rereview 擴張

- Rereview 只檢查前一輪 blocking findings 的 remediation 和受其直接影響的 invariants。
- 新發現若不由 remediation 引入，建立獨立 backlog item；只有 Medium／High 且阻擋本版時才中止 rereview。
- 每個 review request 必須列出「本輪不重新審查的既有證據」。
- 同一切片超過兩次 rereview，Completion Owner 必須召開 scope reset，不能直接開始第三輪。

## 6. Token 與運算資源控制

### 6.1 Token 預算

每個工作項目在開始時設定：

- 最大上下文文件數；
- 最大 review 輪數；
- 最大 real-profile 驗收次數；
- 預計 focused／integration／release 驗證次數；
- 超出預算後的人工決策點。

建議預設：

- D 類診斷：最多 2 輪；
- P 類一般變更：1 次 implementation review；
- S 類安全變更：1 次 design、1 次 implementation，另預留 1 次 remediation rereview；
- 完整 V3 驗證：每個 candidate commit 最多 1 次，除非環境失敗或 commit 改變。

Token 使用報告至少記錄：任務、讀取文件、工具輸出量、review 輪數、是否重讀歷史、最終產出。沒有實際 Token API 時，先用讀取字元數、工具輸出字元數和輪數作代理指標。

### 6.2 Repository hygiene

- 將歷史 `.task*`、`r*`、`w*`、`t*` 工作副本移出主專案搜尋範圍；確認不再需要後才做可恢復封存。
- build、artifact、worktree 和 private 路徑全部加入代理搜尋排除規則。
- 主工作樹只保留當前 build 及一個 coherent candidate。
- 建立固定搜尋入口，禁止無過濾的全 repository 遞迴列舉。
- 清理前必須另列精確路徑、確認是否包含未保存工作，並由使用者授權；本計畫不授權刪除。

目前可作為改善基線的數據：

- 15 個 task/release/worktree 類副本，約 18.15 GB；
- 主樹 16 個歷史 build 目錄，約 6.94 GB；
- 236 份 review request；
- 至少 63 份名稱明確標示 rereview；
- 2026-09-01 後 174 個提交，Android 路徑提交為 0。

## 7. 新的權威狀態格式

建議在 Passport 根目錄建立 `CURRENT-STATE.md`，內容保持短小並以覆寫更新，不追加歷史：

```markdown
# Current State

Release goal:
Target date/range:
Authoritative commit:
Current classification:

## Active blocker
- ID:
- Evidence:
- Owner:
- Exit condition:
- Review budget used/remaining:

## Required before release
- [ ] ...

## Accepted limitations
- ...

## Deferred to next version
- ...

## Valid evidence
| Commit | Scope | Result | Artifact |

## Next action
Exactly one action.
```

歷史記錄繼續保留，但代理的預設啟動順序改為：

1. `AGENTS.md`
2. `CURRENT-STATE.md`
3. 當前 item 的 context pack
4. 必要時才查權威 design／review history

## 8. 兩週落地計畫

### 第 0～1 天：凍結與定義

1. Completion Owner 確認短期目標是否採用「下一個 Windows Preview」。
2. 暫停新增非 blocker 切片。
3. 取得 Task 235 的標準 rereview 結論，但不讀取或搬移其他 private 資料。
4. 建立 `CURRENT-STATE.md` 和當前 release completion checklist。
5. 把 Low／hardening finding 移入下一版本 backlog。

### 第 2～4 天：關閉當前 blocker

1. 若 Task 235 GO，凍結 reviewed commit。
2. 若仍有 Medium／High，只做最小 remediation；禁止順便改善。
3. V1/V2 驗證完成後產生 commit-bound evidence manifest。
4. 最多一次 focused rereview；超過即 scope reset。

### 第 5～7 天：候選與受控驗收

1. 建立唯一 coherent candidate。
2. 執行一次 V3 完整驗證。
3. Acceptance 前寫明要回答的單一決策問題及成功／失敗分支。
4. 執行一次受控 installed-profile acceptance。
5. 非 blocker 結果進 backlog，不再逐層追查。

### 第 8～10 天：Release audit 與結案

1. 對精確 commit／artifact 執行 release audit。
2. 關閉文件、版本、hash 和安裝指南差異。
3. Completion Owner 確認完成條件和 accepted limitations。
4. 經使用者另行授權後才 push、tag 或 publish。
5. 發布後建立下一版本 backlog；不得把它留在已結案版本中繼續執行。

## 9. 管理指標

每週只追蹤下列指標：

| 指標 | 目標 |
|---|---|
| Active security slices | ≤ 1 |
| 每個切片 rereview 次數 | 預設 ≤ 1，硬上限 2 後 scope reset |
| 完整 V3 驗證 | 每個 candidate commit 1 次 |
| 未分類新項目 | 0 |
| 當前版本 Low finding | 0 個立即實作；全部 deferred 或明確升級 |
| `CURRENT-STATE.md` 長度 | 約 200 行內 |
| 每輪代理預設讀取文件 | 3 份內，按需擴張 |
| 同一問題 real-profile acceptance | 預設 1 次，額外次數需 Completion Owner 批准 |
| 版本目標變更 | 必須有 scope-change record |

## 10. 遷移規則

本計畫不追溯否定 Task 1–235 的審查與證據。遷移方式是：

1. 歷史文件全部保留為 audit trail。
2. 只從目前 active Task 235 開始採用新狀態和角色制度。
3. 既有 `secure-slice-delivery` 繼續適用於 S 類安全邊界變更。
4. 新增一層 intake/classification 和 Completion Owner 決策，避免所有工作自動進入完整安全流程。
5. 發布後再處理工作副本、build 和歷史文件的封存；任何刪除另行取得授權。

## 11. 需要專案擁有者確認的三個決策

1. 短期完成目標是否正式限定為「下一個 Windows Private Preview」，而不是完整跨平台 MVP？
2. 是否由專案擁有者擔任 Completion Owner，並保留唯一的版本範圍／結案決策權？
3. 是否同意 Low 與一般 hardening finding 預設延後，不再自動產生當前版本 rereview？

三項確認後，即可把本草案轉成 Passport 的正式流程修訂與角色指示文件。
