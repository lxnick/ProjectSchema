# Project Feedback

本目錄保存各專案導入 ProjectSchema 時回收的規範修訂建議。

Feedback 是規範演進的來源，不是專案備份區。若回饋需要提及專案檔案，應描述檔案角色、路徑、分類問題與治理判斷，不應複製專案 artifact 本體。

各專案的回饋放在由 Project ID 轉換的目錄（全部小寫，`_` 改為 `-`），例如 `POC_Inductance_KB` → `poc-inductance-kb/`。不屬於單一專案的跨專案提案放在 `cross-project/`。

## 回饋處理原則

1. 先保留原始觀察，再抽象成可泛化規則。
2. 區分 `proposed`、`accepted`、`rejected`、`superseded` 狀態。
3. 被接受的回饋應進入 ProjectSchema 條文或下一版草案。
4. 每次 ProjectSchema 改版都應回查 `PROJECT-LIST.md` 的專案相容性。

## 執行問題回饋流程

專案使用 ProjectSchema 通用範本時，若遇到規則不清、分類衝突、無法安全完成或完成標準不合理，應先停止具有風險的操作，並在 `03-project-feedback/<project-folder>/` 建立 feedback。完整操作 log 與 artifact 留在原專案；ProjectSchema 只保存可泛化問題、精簡證據、治理決策、暫行處置及版本影響。

新 feedback 以 `proposed` 登錄。ProjectSchema review 後應回覆決策狀態、專案可採用的暫行處置、是否需要修改範本或升版，以及受影響專案的同步方式。專案再將該回覆記錄回自己的 migration result。

## 已登錄回饋

| Project ID | 回饋主題 | 決策狀態 | 納入版本 |
|---|---|---|---|
| `ble_6axis_imu` | 文件分類應依責任契約，不依模糊目錄名稱。 | accepted | v0.1 |
| `POC_Inductance_KB` | 取代前 intake 觀察：整改前必須先做 project intake、root confirmation 與 source evidence 分流。 | accepted；專案驗證仍為 partial | v0.1 |
| `POC_Inductance_KB` | OM6627 廠商資料整理回饋：新增 `PROJECT-FILE.md` 作為常用檔案索引。 | accepted | v0.2 |
| `POC_Inductance_KB` | v1.0 遷移回饋：文件 ID 檔名視為識別字、Vendor Resources 既有路徑契約、歷史紀錄不回溯、外部路徑綁定狀態盤點、build 驗證環境紀錄。 | proposed；建議以 PATCH 釐清 | v1.0.1（建議） |
| cross-project firmware governance | Product Root／Firmware repository 分層、Git 外 Vendor Resources、原始包備存與 CI 定位。 | accepted；待各專案驗證 | v0.3.0 |
| cross-project firmware governance | Product Root lower-kebab 路徑、固定一級入口與通用 migration template。 | accepted（部分）；GitHub repository 命名僅保留為範本建議 | v1.0.0 |
| cross-project governance | 資料夾與檔案命名規則：一級目錄依內容分類、序號跨專案固定（`NN-lower-kebab`，新增 `08-software`）、lower-kebab 檔名、Project ID 轉目錄名稱。 | accepted；新增 `08-software`、`09-design` | v1.0.0 |
