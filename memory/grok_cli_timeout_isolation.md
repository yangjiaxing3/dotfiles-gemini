---
id: mem-grok-cli-timeout-isolation
brand: shared-eng
tier: L2_ANTIPATTERN
status: active
valid_from: "2026-11-27"
scope_repos: []
---

# Grok CLI (`grok.exe`) 200s 推理逾時與執行環境隔離守則

## `[Anti-Pattern 錯誤模式]`
- 在 `multi_model_gate.py` 直接以使用者真實家目錄執行 `grok.exe`（未傳 `--reasoning-effort`、`--disable-web-search`、`--tools` 限制，且 `call_model()` 硬編碼 `timeout=200`、僅單一 `grok-4.7` 無快速退避鏈）。
- 未隔離時，`grok.exe` 每次啟動會自動掃描 `~/.claude`、`~/.agents` 與 `~/.grok/config.toml`，注入大量全域 Skills、指示檔、26 個內建工具定義與多個 MCP Server / `session_start` hook（空載即達 ~180 KB 且冷啟動耗 10–20 秒），再疊加 `grok-4.7` 預設 `reasoning_effort="high"` 與完整 Diff，導致長期卡在 `streaming_reasoning` 直到 200 秒逾時被殺。
- 失敗時 `call_model()` 未保存 `provider` 與 `transient_failure`，且 `compute_local_gate_score()` 在其他模型已亮實質紅燈時仍混加 `red_team_incomplete_or_timeout`，混淆真正阻擋原因。

## `[Correct-Pattern 正確作法]`
1. **建立暫存隔離家目錄 (`_call_grok_cli`)**：
   - 使用 `tempfile.mkdtemp(prefix="grok_gate_home_")` 建立隔離家目錄、`.grok/` 與空工作目錄 `empty_cwd = Path(isolated_home) / "cwd"`，**僅複製** `auth.json`（必需）及 `models_cache.json`（若存在），**刻意不複製** `settings_cache.json`、`config.toml`，亦不帶入 `.claude` / `.agents`。
   - 子程序環境變數移除 `XAI_API_KEY`、`GROK_API_KEY`，設定 `USERPROFILE`、`HOME`、`GROK_HOME`（指到隔離 `.grok`）、`GROK_AGENT_DASHBOARD="0"`；在 Windows (`os.name == "nt"`) 上依 `os.path.splitdrive(isolated_home)` 同步更新 `HOMEDRIVE` 與 `HOMEPATH`。
   - 依 `guard_mode` 分流：
     - `guard_mode="review"`（預設紅隊審查）：強制 `effective_cwd = str(empty_cwd)`（忽略外部 repo `cwd` 阻斷 `.env.local` 外洩），注入唯讀 `grok_guard`，加上 `--permission-mode plan --no-subagents --max-turns 1 --reasoning-effort <low> --disable-web-search --tools "" -m <model>`。
     - `guard_mode="search"`（供 `call_grok_x` 使用）：不注入 `grok_guard`，`allow_web_search=True` 時不傳 `--disable-web-search` 與 `--tools` 限制，`--max-turns <max_turns>`（預設 `3`），保留 `cwd` 或退回 `empty_cwd`。
   - `finally:` 先將隔離目錄的 `auth.json` 覆寫空字串 `""` 再 `unlink`，並刪除暫存 prompt 檔與整包隔離目錄；`call_grok_x` 寫入 `errors` 前強制過 `_redact_provider_detail()`。
2. **Windows 命令列防爆 (`_call_agy_cli`)**：
   - 計算 `overhead` 時納入前置參數、`-p` 與完整 `sys_block`，改以 `max(4000, 32000 - overhead)` 限制 prompt 長度，避免舊下限 `20000` 撐破 `CreateProcessW` 32,767 字元上限引發 `WinError 206`。
2. **CLI 快速退避鏈 (`build_endpoints` & `call_model`)**：
   - 依序嘗試 `grok-4.6`（`prompt_cap=25000`, `timeout=90`, `reasoning_effort="low"`）→ `grok-4.7-build-fast`（`prompt_cap=12000`, `timeout=75`, `reasoning_effort="low"`），若有顯式指定 `GROK_CLI_MODEL` / `XAI_MODEL_ID` 則置於第 1 順位；之後才退回 `xai_direct` → `openrouter`。
   - `call_model()` 動態讀取每個 attempt 的 `timeout`、`reasoning_effort`、`prompt_cap`，並在最終失敗物件補上 `"provider": last_provider` 與 `"transient_failure": transient_seen`。
3. **紅隊瞬斷與實質紅燈分流 (`compute_local_gate_score`)**：
   - 若紅隊僅因外部瞬斷失敗且已有其他異質模型亮實質紅燈（`red_team_transient_only and red_flags > 0`），紀錄 `WARN_REDTEAM_TRANSIENT_WITH_RED_FLAG` 而不再混加 `red_team_incomplete_or_timeout`。
   - **嚴格瞬斷邊界（2026-11-27 補強）**：`HTTP 401/403`、`oauth`/`not logged in`/`expired` 與泛用 `grok cli failed` 一律不得歸為瞬斷，僅保留 `\b(402|408|429|5xx)\b/timeout/網路錯誤` 且逐 attempt 追蹤 `hard_error_seen`（首輪逾時次輪 401/403 仍硬失敗）；`copy2` 與 `finally` 清空前必檢 `isolated_auth.resolve() != GROK_AUTH_PATH.resolve()`；`compute_local_gate_score` 以 vendor family 去重（禁止 Google 同族雙開假冒異質）並維持半數截斷 `>=` 封鎖。
