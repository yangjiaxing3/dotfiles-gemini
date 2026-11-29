---
name: analytics
description: "Use when auditing GA4, GTM, UTM naming, and funnel event schemas for clean metrics. GA4與GTM事件追蹤與口徑校驗"
---

# Analytics 事件追蹤與數據口徑校驗

建立乾淨一致的 GA4 / GTM 事件命名與 UTM 規範，確保比率指標分母與分子時間窗完全對齊。

> **最高覆蓋原則**：本專案 [AGENTS.md](../../AGENTS.md) 與 [DESIGN.md](../../DESIGN.md) **優先覆蓋**上游英文預設；所有輸出須遵守台灣繁體中文 867 詞規範、雙品牌物理隔離（`us3c` vs `storeasy`）與零造假紅線。

## 核心執行步驟

1. 定義核心漏斗事件（如 `imcheck_start`、`quote_locked_48h`、`channel_tab_switch`、`kiosk_booking`）。
2. 檢查 UTM 參數命名一致性（禁止大小寫混用與非標準 source/medium）。
3. 確認轉換率／CPA 計算採相同已閉合時間窗，避免半期轉換除以全期花費。

- 進階框架、檢核表與詳細範本請按需讀取同目錄 `references/detailed-guide.md` 及其他 `references/*.md`。

## ⚠️ Gotchas (避坑指南)

- 事件名稱與參數須使用明確英文識別符，繁體中文僅用於文件說明與報表標籤。
- 涉及跨站埋碼修改時，產出實作規格交由對應官網 repo 執行，不可越界寫入外部專案。
