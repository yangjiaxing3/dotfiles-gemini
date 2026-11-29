---
name: attribution
description: "Use when evaluating channel attribution, incrementality, and dark social impact across O2O funnels. 跨通路歸因與增額成效評估"
---

# Attribution 跨通路歸因與增額驗證

釐清 Threads、短影音、LINE OA、Google Ads 與線下賣場機台／門市的真實轉換貢獻，拆穿平台重複歸因。

> **最高覆蓋原則**：本專案 [AGENTS.md](../../AGENTS.md) 與 [DESIGN.md](../../DESIGN.md) **優先覆蓋**上游英文預設；所有輸出須遵守台灣繁體中文 867 詞規範、雙品牌物理隔離（`us3c` vs `storeasy`）與零造假紅線。

## 核心執行步驟

1. 盤點各渠道歸因視窗與重複計數風險（如 Google Ads 與 Meta 同時認領同一筆預約）。
2. 結合 UTM、自報來源（如問卷／LINE 標籤）與地區對照（Geo Holdout）驗證真實增額。
3. 產出事實、假設與 `MISSING` 數據清單，避免憑單一平台報表誤砍高貢獻渠道。

- 進階框架、檢核表與詳細範本請按需讀取同目錄 `references/detailed-guide.md` 及其他 `references/*.md`。

## ⚠️ Gotchas (避坑指南)

- O2O 業務（掃描機台 QR、進店看倉）常有跨裝置斷鏈，嚴禁把平台自報 ROAS 當作唯一真相。
- 缺少線下回傳或成本數據時一律標記 `MISSING`，不可自行腦補轉換率。
