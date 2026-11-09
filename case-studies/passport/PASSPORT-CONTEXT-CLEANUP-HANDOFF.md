# Passport 上下文收斂執行指示

日期：2026-10-15  
目標 repository：`C:\Project\Passport`  
指示用途：請在 Passport 專案對話中讀取本文件並依序執行。這是一項文件／工作流治理任務，不是新的產品功能或安全切片。

## 任務目標

在保留既有 Git 歷史、安全審查與稽核證據的前提下，將 Codex 的預設工作上下文縮小到目前版本目標和唯一 active item，避免每輪重讀 Task 1–235、長篇流水帳、歷史 build／artifact 或已結案 review。

預期結果：新的 Passport 對話只需讀取 `AGENTS.md`、`CURRENT-STATE.md` 和一份 active context pack，即可正確延續目前工作。

## 已完成的前置清理

外部治理工作已完成：

- 移除兩個乾淨 worktree及 15 個主樹歷史 `build-windows-task*` 目錄；
- 移除 11 個其餘歷史 worktree；
- 約釋放 22.29 GB；
- Git registered worktrees 現在只應剩：
  - `C:\Project\Passport`
  - `C:\Project\Passport\r235`
- `r235` 是目前必須保留的 active worktree；
- preview.3～preview.5 tags 與 source commits均保留；
- release evidence snapshot 已保存在：
  `C:\Project\AiPerformance\Codex\passport-release-evidence\`。

不要重做上述清理，也不要刪除 `r235`。

## 必須遵守的 repository invariants

1. 先完整讀取 `C:\Project\Passport\AGENTS.md`。
2. 使用 repository 的 `secure-slice-delivery` skill 規則判斷安全邊界，但本治理任務本身不是新的安全切片。
3. 永遠不得讀取、修改、搬移、提交、引用或封裝 `key.md`。
4. 不得檢查 `private/`、credential、token、Recovery Key、Vault Key、真實 Vault 內容或使用者資料。
5. 保留既有未提交工作，不 reset、clean、覆寫或 blanket stage。
6. 不 push、tag、publish、啟用 capability 或刪除使用者資料。
7. 不因整理上下文而重開已結案 review、重跑完整測試或建立新的 review 流水號。

## 授權範圍

本次只授權下列文件／工作流變更：

1. 新增根目錄 `CURRENT-STATE.md`。
2. 新增 `docs/current/active-item.md`。
3. 新增 `docs/current/release-checklist.md`。
4. 新增 `docs/current/deferred-backlog.md`。
5. 修訂根目錄 `AGENTS.md`，加入精簡的上下文載入順序、搜尋排除及停止條件。
6. 在 `docs/process/passport-next-items-2026-09-09.md` 文件開頭加上 archived／非現況權威標記；保留原內容，不搬移、不重寫、不刪除。
7. 必要時新增 `docs/archive/README.md`，說明歷史文件是按需稽核資料，不是預設上下文。

不得藉此修改產品程式碼、測試、build script、release artifact、review request 或 private response。

## 執行前檢查

1. 唯讀確認主工作樹與 `r235` 的 Git status。
2. 確認目前 authoritative HEAD／Task 235 狀態。
3. 只讀取以下現況來源：
   - `AGENTS.md`
   - `docs/process/passport-next-items-2026-09-09.md` 的末端最新 Task 231～235 段落
   - Task 233、234、235 公開 request
   - Task 233 authoritative design
   - 已被明確允許讀取的最新標準 review 結論；如果位於 `private/` 且沒有使用者對精確檔案的授權，不得讀取，請在現況文件標示 `result not inspected`。
4. 不從頭讀取整份歷史流水帳。
5. 不遞迴列舉整個 repository。

## 要建立的文件

### 1. `CURRENT-STATE.md`

這是唯一的專案現況權威文件，建議控制在 200 行內，只能以覆寫更新現況，不追加完整歷史。

必須包含：

```markdown
# Passport Current State

Last updated:
Release goal:
Current phase:
Authoritative branch/commit:
Active worktree:

## Active blocker
- ID:
- Classification:
- Evidence:
- Owner:
- Exit condition:
- Review budget used/remaining:

## Required before release
- [ ] ...

## Valid existing evidence
| Commit | Scope | Result | Must rerun when |

## Accepted limitations
- ...

## Deferred items
- ...

## Exactly one next action
...

## Stop condition
...
```

規則：

- 不複製 Task 1–234 的詳細歷史。
- 不宣稱未讀取的 private response 為 GO。
- 明確區分「Task 235 完成」和「下一個 Windows Preview 完成」。
- 不把完整 Windows + Android MVP 描述成當前短期目標。

### 2. `docs/current/active-item.md`

只描述目前唯一 active item。建議格式：

```markdown
# Active Item

Objective:
Classification: R / S / D / P / H
Authoritative design:
Authoritative commit:
Applicable prior result:
Allowed files:
Preserved invariants:
Valid evidence:
One unresolved question:
Required verification:
Out of scope:
Next action:
Stop condition:
```

若目前仍是 Task 235，就只描述 Task 235；不要預先建立 Task 236。

### 3. `docs/current/release-checklist.md`

只列下一個 Windows Private Preview 真正必要的 release gates：

- blocking review 關閉；
- reviewed commit 凍結；
- coherent candidate；
- 必要 V3 驗證；
- 一次有明確決策問題的 installed-profile acceptance；
- release audit；
- 文件／version／hash 一致；
- 使用者另行授權 push、tag、publish。

Low、一般 hardening、Android、架構整理不得混入此 checklist。

### 4. `docs/current/deferred-backlog.md`

將非當前版本 blocker 分類保存：

- Low security findings；
- robustness／observability；
- Android；
- clone／migration／sharing／global deletion；
- UX 改善；
- repo hygiene；
- 需另行產品決策的工作。

每項只保留：ID、簡短描述、來源、嚴重度、延後原因、重新啟動條件。不要貼入完整 review 內容。

### 5. `AGENTS.md` 修訂

保留既有 Passport invariants，加入以下規則：

```markdown
## Default context loading

For ordinary continuation work, read in this order:
1. `AGENTS.md`
2. `CURRENT-STATE.md`
3. the single active context file referenced by `CURRENT-STATE.md`

Do not recursively inventory the repository or read historical progress/review
documents unless the active context names them as required authority.

Default search exclusions:
- `private/**`
- `key.md`
- `artifacts/**`
- `target/**`
- `dist/**`
- `temp/**`
- `build/**`
- `build-*/**`
- historical worktree directories
- `docs/archive/**`
- `docs/review/**` unless an exact review path is named

Historical documents are audit evidence, not current-state authority.
Do not infer a new task, review, remediation, or full-suite rerun merely from a
historical finding. Classify it through the current release goal first.
```

再加入上下文預算：

- 預設先讀最多 3 份現況文件；
- 預設先檢查最多 10 個產品／測試檔案；
- 工具輸出採摘要，避免完整 build/test log；
- 只有具體問題需要時才擴張；
- 擴張時先說明要回答的問題；
- 已由相同 commit 綁定的證據不得因純文件修改而重跑。

### 6. 舊流水帳標記

在 `docs/process/passport-next-items-2026-09-09.md` 最前面加入：

```markdown
> Archived historical execution log. This document is retained for audit and
> traceability but is not authoritative for current status or next action.
> Read `../../CURRENT-STATE.md` first. Do not append new current-state entries
> here.
```

不刪除、不移動、不摘要重寫其既有內容。

## 新工作分類規則

所有新工作開始前必須分類：

| 類型 | 說明 | 預設流程 | 當前版本阻擋 |
|---|---|---|---|
| R | Release blocker | 必要完整流程 | 是 |
| S | Security boundary change | `secure-slice-delivery` | 視嚴重度 |
| D | Diagnostic investigation | 診斷 charter + focused verification | 否，除非定位 R |
| P | Product/UX change | 一般實作流程 | Completion Owner 決定 |
| H | Hardening/backlog | 延後 | 否 |

Reviewer 可以提出 finding，但只有 Completion Owner 能改變本版本 scope；未關閉的 Medium／High security finding 仍不得被產品決策覆蓋。

## 角色規則

### Completion Owner

- 決定版本目標、阻擋項和結案。
- Low／非阻擋項預設延後。
- 任何 scope change 必須留下短記錄。

### Implementer

- 只改 approved scope。
- 額外發現只記錄，不順便修正。
- 先跑 focused verification。

### Security Reviewer

- 只審指定 boundary 和 changed files。
- finding 必須寫 severity、violated invariant、concrete failure path、release impact、minimum remediation。
- Low 預設不阻擋當前版本。
- 不無理由重審未變更範圍。

### Verification Owner

- 證據綁定 commit。
- V1 focused、V2 integration、V3 release 分層。
- 相同 commit 的 V3 不因純文件或 request 變更而重跑。

### Context Curator

- 維護短版現況。
- 歷史只按需載入。
- 禁止把追加式流水帳重新變成現況來源。

## 驗證方式

本次是文件／流程變更，驗證僅需：

1. 檢查 Markdown 路徑和連結。
2. 確認 `CURRENT-STATE.md` 與 active item 沒有互相矛盾。
3. 確認沒有讀取或引用敏感內容。
4. 執行 `git diff --check`。
5. 顯示精確 changed files 和 diff summary。

不要因本次治理文件變更執行 Rust、Flutter、native、Windows build 或 release audit。

## 完成條件

只有以下全部完成才算本治理任務完成：

- `CURRENT-STATE.md` 可在不讀歷史的情況下回答目前目標、blocker、下一步與停止條件；
- active item 只有一個；
- release checklist 不含 deferred 工作；
- Low／hardening 項已與本版本分離；
- `AGENTS.md` 明確限制預設讀取與搜尋範圍；
- 舊流水帳已標記 archived 且不再作現況權威；
- 沒有產品碼、測試或 release artifact 變更；
- `git diff --check` 通過。

完成後請回報：

1. 結果；
2. changed files；
3. `CURRENT-STATE.md` 中的唯一下一步；
4. 哪些歷史資料現在預設不再載入；
5. 是否仍需要使用者提供 Task 235 private response 的精確讀取授權。

## 參考資料

- 流程修訂草案：
  `C:\Project\AiPerformance\Codex\passport-project-recovery-plan.md`
- 第二階段清理紀錄：
  `C:\Project\AiPerformance\Codex\passport-cleanup-phase2-manifest.md`

上述參考資料用於治理方向，不是 Passport 產品或安全設計 authority。

