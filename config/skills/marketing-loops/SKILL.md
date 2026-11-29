---
name: marketing-loops
description: "Use when designing recurring weekly/daily marketing audit loops for SEO, ads, and social signals. 例行行銷巡檢與自動化迴圈"
---

# Marketing Loops 週期性行銷巡檢迴圈

規劃每週／每日定期執行的 SEO 排名監測、廣告花費異常檢查與社群輿情更新流程，定義觸發條件與停止準則。

> **最高覆蓋原則**：本專案 [AGENTS.md](../../AGENTS.md) 與 [DESIGN.md](../../DESIGN.md) **優先覆蓋**上游英文預設；所有輸出須遵守台灣繁體中文 867 詞規範、雙品牌物理隔離（`us3c` vs `storeasy`）與零造假紅線。

## 核心執行步驟

1. 設定巡檢節奏與讀取來源（GSC / GA4 / Google Ads / `socialIntelFixture.json`）。
2. 明確定義「異常告警門檻」與「自動停止／人工介入條件」，避免迴圈空轉。
3. 輸出精簡狀態摘要與優先行動清單。

- 進階框架、檢核表與詳細範本請按需讀取同目錄 `references/detailed-guide.md` 及其他 `references/*.md`。

## ⚠️ Gotchas (避坑指南)

- 巡檢迴圈僅能讀數與產出建議，未經核准不得自動改動線上廣告出價或官網程式碼。
