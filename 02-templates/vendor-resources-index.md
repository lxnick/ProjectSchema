# Vendor Resources Index

本索引用於管理 Product Root 中的 Vendor Resources 日常工作集，以及已移至備存媒體的原始包。Vendor Resources payload 不得進入 Firmware Git repository。

## 根目錄

- Product Root:
- Firmware Repository Root:
- Vendor Resources Root: `04-vendor-resources/`
- 本機／CI 定位變數: `VENDOR_RESOURCES_ROOT`

## 日常工作集

| Resource ID | Vendor / Part | 類型 | 版本 | 工作集相對路徑 | 原始包檔名 | SHA-256 | 用途 |
|---|---|---|---|---|---|---|---|
|  |  | SDK / tool / datasheet / manual / module |  |  |  |  |  |

## 原始包備存

| 原始檔名 | SHA-256 | 大小 | 備存媒體識別 | 備存相對路徑 | 備存日期 | 驗證狀態 |
|---|---|---:|---|---|---|---|
|  |  |  |  |  |  | verified / missing / needs-review |

## 使用原則

1. Product Root 只保留日常需要的展開 SDK、工具與 current 文件。
2. 原始 ZIP、7z、installer 與 historical package 移至備存媒體。
3. 工作區原始包只能在目的端 SHA-256 驗證一致、索引完成後移除。
4. 不以磁碟代號作為唯一位置識別；使用穩定的媒體名稱與相對路徑。
5. Firmware repository 只保存 dependency manifest、腳本與可維護修改，不保存 Vendor payload。
