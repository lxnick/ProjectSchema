# Case Study: Passport — AI 開發效能與進度失控

狀態：Draft（2026-10-14 建立，2026-11-09 自 `C:\Project\AiPerformance\Codex` 併入）
專案：`C:\Project\Passport`

## 背景

Passport 功能開發很早完成，但後續安全切片檢查耗用 99% 以上的時間與資源，Codex token 消耗過快（5 小時額度只夠 3 輪左右），進度失控。本案例分析原因並提出復原計畫與流程修訂。

## 文件清單

| 文件 | 說明 |
|---|---|
| `Problem-Statement.md` | 原始問題描述與待回答問題 |
| `passport-project-recovery-plan.md` | 專案收斂與開發流程修訂計畫（Draft v0.1） |
| `PASSPORT-CONTEXT-CLEANUP-HANDOFF.md` | Context 清理交接 |
| `passport-cleanup-phase2-manifest.md` | 第二階段清理清單 |
| `passport-release-evidence/` | Windows preview 3–5 release 證據摘要 |

## 可回饋到 ProjectSchema 的規則

- 版本目標（MVP / Preview / 安全切片）需分開管理，並有穩定完成定義。
- 設置 Completion Owner，只有此角色能變更完成定義與阻擋項目。
- 安全切片流程不應同時承擔產品規劃、診斷、實作與結案決策。
