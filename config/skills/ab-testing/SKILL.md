---
name: ab-testing
description: "Use when designing A/B tests, sample sizes, hypotheses, and experiment stop rules. A/B測試實驗設計與顯著性判讀"
---

# A/B Testing 實驗設計與統計判讀

為著陸頁、廣告素材、CTA 與估價流程設計具明確假設、樣本數與停止條件的對照實驗，避免過早下結論。

> **最高覆蓋原則**：本專案 [AGENTS.md](../../AGENTS.md) 與 [DESIGN.md](../../DESIGN.md) **優先覆蓋**上游英文預設；所有輸出須遵守台灣繁體中文 867 詞規範、雙品牌物理隔離（`us3c` vs `storeasy`）與零造假紅線。

## 核心執行步驟

1. 寫下單一可驗證假設：改變項目、目標指標、預期方向與最小可偵測差異（MDE）。
2. 依基線轉換率與流量估算所需樣本數與最短測試週期（至少覆蓋完整週間波動）。
3. 達標後依真實數據決定保留、淘汰或進入下一輪，未達顯著性不得硬宣稱勝出。

- 進階框架、檢核表與詳細範本請按需讀取同目錄 `references/detailed-guide.md` 及其他 `references/*.md`。

## ⚠️ Gotchas (避坑指南)

- 不可在樣本數未達門檻時提前偷看並中止實驗（Peeking），也不得省略未達標變因。
- 同時修改超過一個大變因時，必須明示屬於多變量／改版對比而非純單因子 A/B。
