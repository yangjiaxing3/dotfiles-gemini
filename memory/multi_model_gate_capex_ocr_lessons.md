# Multi-Model Gate 單檔切片會審與防誤判經驗萃取

## PatternExtract
- **Anti-Pattern**:
  1. 在 `multi_model_gate.py review` 的 `--prompt` 內自行複誦跨倉受保護禁區關鍵字（如 `"3D 幾何/計價核算/SHA-256/只作廢不刪除"`），導致 `compute_local_gate_score` 在純 OCR 對帳檔案上誤觸 `protected_domain_keywords_detected` 與 `cross_family_hits: ["計價"]`，拉高 JEV `protected_harm` 並誘導散文模型將一般防呆檢查誤判為篡改核心計價公式。
  2. 在管線編排層（如 `pipeline.py`）為了攔截零金額單據而直接覆寫上游結算回傳值（`contract_ex = 0.0; sub_m = False`），造成審查模型認定抹平原始稽核證據；或修改 `HEAD` 未變動的上下文行導致 `git diff` hunk 串連膨脹突破 `25,600` 字元上限。
- **Correct-Pattern**:
  1. 會審提示詞僅客觀描述當前模組職責與邊界，不手寫跨倉禁區觸發詞，並提醒非推理串流模型先完成全檔邏輯推演再輸出開頭主燈號（避免首 token 先猜 `🔴` 後於內文改判 `🟡`）。
  2. 遵循 Fail-Closed 原值保留原則：異常與零金額單據透過獨立布林旗標（如 `za` / `l2_degraded` / `force_red`）直接導向 `TriageBucket.RED`，保留原始金額與合併軌跡供人工稽核；縮減 Tracked 檔案 diff 字數時嚴格限制在既有 `+` hunk 內微調，絕不觸碰 `HEAD` 原文上下文行。
- **Tags**: `#python` `#multi-model-gate` `#ocr-pipeline` `#ponytail` `#fail-closed`
