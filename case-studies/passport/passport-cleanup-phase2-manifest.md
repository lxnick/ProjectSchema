# Passport 第二階段清理 Manifest

狀態：Executed and verified  
日期：2026-10-15  
來源：`C:\Project\Passport`  
目的：保存正式 release 身分與小型證據，移除已由 Git 歷史取代的舊 worktree、build 和重複 artifact。

執行結果：2026-10-15 已依白名單移除 11 個 worktree，共 15,035,488,187 bytes（刪除前統計）；Git 移除全部正常完成，沒有殘留路徑。最終 registered worktrees 只剩主工作樹與 `r235`。

## 安全邊界

- 不讀取、複製或刪除 `key.md`、`private/`、credential、token、Recovery Key、Vault Key 或真實 Vault 資料。
- 不刪除 Passport 主工作樹。
- 不刪除目前 active `C:\Project\Passport\r235`。
- 不刪除 Git commits、annotated tags、tracked review/design/feedback 文件。
- 本文件只準備移除清單；執行刪除仍需使用者另行授權。

## 已保存的小型正式證據

下列 evidence 已複製到本研究專案，避免移除 release worktree 時一併遺失：

| Release | 保存檔案 | Passport 原檔 SHA-256 | LF 保存複本 SHA-256 |
|---|---|---|---|
| preview.3 | `passport-release-evidence/preview3-release-evidence.json` | `E438C291F8FF777DEB1BBA21017958AF6D205C0131AF87950A481D7C1958AD3B` | `0FE579D1774EC48037BB669F55D5BE0D0ECD96CBE370D71574609F992CCE16B6` |
| preview.4 | `passport-release-evidence/preview4-release-evidence.json` | `A04BF93812A2C10733D4C30E136951FC68135A96380D93F4FD1CE700C66CDFD0` | `17044FF19578C9120439B7B5A658D53B036AC29A57F69683F6E4525D1470FCF7` |
| preview.5 | `passport-release-evidence/preview5-release-evidence.json` | `FD660EDB9385CA82E17C9C3E933BC2C06D10D23C04909E57BA685D10EA822587` | `96E9C5E20274386126158BAE778375964BCF5206440A9263538E79420A03789A` |

保存時只正規化 CRLF 為 LF，因此檔案雜湊改變；JSON 欄位和值保持一致。原檔 hash 保留作來源核對，複本 hash 用於本研究專案內的完整性檢查。

Passport 主分支仍保留各版本 release notes、安裝文件、驗證 script 和 review request。私有 review response 不在本清理範圍。

## 正式 Release 身分

| Release | Annotated tag object | Source commit | ZIP bytes | ZIP SHA-256 | 來源 worktree |
|---|---|---|---:|---|---|
| `v1.0.0-preview.3` | `30c647199bcfa425907e5c67c4ce3d420c8065f5` | `6b1bf9ff64a89a336e3b3db38da9f4c99775a57b` | 14,123,159 | `91BD9B814540D743464C2F463190FC35E69668A5FC12246D930177C7ACCC04AF` | `r164` |
| `v1.0.0-preview.4` | `052ff4ab9e05444e191dcdf4b16fb3f3ac46997c` | `8ec3b58297170ec9b373b91c8f56330dbc0fd796` | 14,174,051 | `7C0A4485CC4F9F03D28951A8A96031C17F01F33737BE246C8CFFACBB0F4B6971` | `r190` |
| `v1.0.0-preview.5` | `146b9364861d765bbd13574311ca2897a6be259e` | `5b3266759983bb7b497a55f0b12b6a5fca3363e6` | 14,174,037 | `AF93C2E5B8045AD346C377EC25AF1836A51E9A587C4385295BEF7FA20B542FFD` | `r198` |

Remote：`git@github.com:lxnick/Passport.git`。

### Preview.3 特別處置

`w164` 的舊候選不是正式 preview.3 artifact：

- source revision：`ed8be3866c5d488d6e6e3a3ebb1dc24e34790a8c`
- ZIP bytes：14,123,199
- ZIP SHA-256：`6A3F22E777777E59AD4C71CE8D474B59788DD35380A0576DB44B7A3D32E14779`

它與正式 tag／正式 release 的 `r164` artifact 不同，應標記為 superseded candidate，不得保留為正式 release evidence。

## 保留清單

| 路徑／物件 | 原因 |
|---|---|
| `C:\Project\Passport` | 主工作樹 |
| `C:\Project\Passport\r235` | 目前 Task 235 active worktree，約 1.636 GiB |
| `v1.0.0-preview.3`～`.5` annotated tags | 正式可恢復 source 身分 |
| 主分支 tracked `docs/review`、`docs/design`、`docs/feedback`、`docs/releases` | 稽核歷史；用搜尋排除而非刪除 |
| 本專案 `passport-release-evidence/*.json` | 三個正式版本的小型 release evidence snapshot |

`r235` 的三個 tracked modifications 均為 Flutter generated plugin registrar 檔；即使屬生成差異，本階段仍不處理 active worktree。

## 建議移除清單

下列所有 HEAD 均已證明是 `main` 的 ancestor，因此 committed source 可由 Git 恢復。列出的 dirty 內容是 generated file、build 或 artifact，不是未提交產品 source。

| Worktree | HEAD | 約 GiB | 未提交內容分類 | 處置 |
|---|---|---:|---|---|
| `.task164-release-worktree` | `c65ab598` | 1.439 | 3 個 Flutter generated files | 移除 |
| `.task190-preview4-release` | `8ec3b582` | 1.533 | generated files + preview4 build | 移除 |
| `.task202-acceptance` | `1848659b` | 1.643 | Task 202 build | 移除 |
| `.task215-coherent` | `f3976cef` | 0.721 | generated files + two build roots | 移除 |
| `.task227-coherent` | `9e6cc3b7` | 0.691 | generated files + acceptance build | 移除 |
| `.task230-coherent` | `aafc1906` | 0.784 | generated files + acceptance build | 移除 |
| `.task232-coherent` | `e10fef80` | 0.785 | 3 個 Flutter generated files | 移除 |
| `r164` | `6b1bf9ff` | 1.544 | generated files + 正式 preview3 artifact | evidence 已保存後移除 |
| `r190` | `8ec3b582` | 1.607 | generated files + build + 正式 preview4 artifact | evidence 已保存後移除 |
| `r198` | `5b326675` | 1.710 | build + 正式 preview5 artifact | evidence 已保存後移除 |
| `w164` | `ed8be386` | 1.544 | generated files + superseded preview3 artifact | 移除，不作正式證據 |

預計釋放：約 **13.997 GiB**（約 15.03 GB 十進位）。

## 可恢復性

- 每個 worktree 的 committed source 均可用其完整 HEAD SHA 或正式 tag 重新建立。
- preview.3～preview.5 的正式 ZIP 可由 release 下載；本 manifest 保存預期大小與 SHA-256。
- 三份 release evidence JSON 已複製到本研究專案。
- build tree、CMake intermediate、Flutter ephemeral 和 coherent acceptance candidate 不保存；它們是可重建資料。
- 移除 worktree 後，原本的未提交 generated/build/artifact 檔不會由 Git 恢復；這是預期清理效果。

## 執行前最終檢查

執行第二階段時必須重新檢查：

1. `r235` 仍是唯一 active worktree，且不在移除陣列。
2. 每個候選 HEAD 仍是 `main` ancestor。
3. 候選 tracked changes 仍只包含三個 Flutter generated plugin registrar 檔，或為零。
4. 候選 untracked roots 仍只包含列明的 build／artifact。
5. 三份已保存 evidence 的 SHA-256 與本表一致。
6. 所有解析後的刪除目標均位於 `C:\Project\Passport\` 下，且不等於根目錄。

若任何檢查不符，停止整批操作，不使用 `--force` 繞過差異。

## 建議執行順序

1. 先移除純 task/coherent worktree。
2. 再移除 `.task164-release-worktree`、`.task190-preview4-release`。
3. 再移除 `w164`，明確記錄其為 superseded candidate。
4. 最後移除 `r164`、`r190`、`r198` 三個正式 release worktree。
5. 執行 `git worktree prune`。
6. 驗證 registered worktrees 只剩主工作樹與 `r235`。
7. 回報實際刪除數量與釋放容量。

由於候選含未提交生成物和 artifact，Git 正式移除時可能需要 `--force`。只能在上述白名單檢查完全一致後，針對每個精確路徑使用；不得對未知 dirty worktree 使用 force。

