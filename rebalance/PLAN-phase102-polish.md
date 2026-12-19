# Wealth Rebalance — Execution Plan: Phase 102.2 (Post-102.1 Gate & Doc Polish)

> **Target App:** `rebalance/` (`wealth-rebalance-dashboard`)  
> **Intended Executor:** OpenCode `orchestrator` -> `data-pipeline` -> `spec-reviewer`  
> **Scope:** Small, non-breaking hygiene & doc-alignment pass after Phase 102 / 102.1 (zero engine, UI layout, i18n key, or config changes).  
> **Reference Contracts:** [SPEC.md](./SPEC.md) · [../AGENTS.md](../AGENTS.md) · [../GEMINI.md](../GEMINI.md) · [../.agents/skills/rebalance-quant/SKILL.md](../.agents/skills/rebalance-quant/SKILL.md)

## Ready-to-Paste Prompt for OpenCode

```text
Read rebalance/PLAN-phase102-polish.md and execute Tasks 1–3 sequentially via data-pipeline and orchestrator. Run all verification gates from repo root and finish with spec-reviewer (OK-TO-COMMIT). Do not push or deploy.
```

---

## Tasks

### Task 1 — Restore Worker JS Syntax Gate & Fix `build-static.py` Message (`data-pipeline`)
- **Files:**
  - `rebalance/prep-data/scripts/check-ui-i18n.py`
  - `rebalance/prep-data/scripts/build-static.py`
- **Changes:**
  1. In `check-ui-i18n.py` (line 48), restore the optional Worker file to the Node `--check` list when present:
     ```python
     worker_js = ROOT / "cloudflare" / "src" / "index.js"
     js_files = sorted(PUBLIC.glob("js/*.js")) + [PUBLIC / "wasm-bridge.js"]
     if worker_js.exists():
         js_files.append(worker_js)
     ```
     *(Re-enables automated syntax gating on the restored `cloudflare/src/index.js` -> `17 modules` checked.)*
  2. In `build-static.py` (line 36), fix the missing-DB error message path from `prep-data/scripts/sync-data.ps1` to `prep-data/sync-data.ps1`.
- **Acceptance:** `python rebalance\prep-data\scripts\check-ui-i18n.py` passes all 12 checks with `JS syntax (17 modules ...)`; `python rebalance\prep-data\scripts\build-static.py` builds `rebalance/dist` cleanly.

---

### Task 2 — Align `SPEC.md` and `SKILL.md` with Phase 102 / 102.1 (`orchestrator`)
- **Files:**
  - `rebalance/SPEC.md`
  - `.agents/skills/rebalance-quant/SKILL.md`
  - `rebalance/CHANGELOG.md`
- **Changes:**
  1. **`rebalance/SPEC.md`:**
     - **Line 5 (Stack):** change `static SPA (src/index.js)` to `static SPA (cloudflare/public/, optional Cloudflare Worker src/index.js)`.
     - **Line 16 (§1 Dependencies):** change `(no worker, no API)` to `(static SPA with no required API; optional Cloudflare Worker in cloudflare/src/index.js)` so §1 matches §4 line 90.
     - **Line 117 (§5 Signal-change banner):** change `fetch('api/signal')` to `fetch('data/signals/latest.json')` to match `rebalance/cloudflare/public/js/widgets.js` line 330.
  2. **`.agents/skills/rebalance-quant/SKILL.md`:**
     - **Line 40 (§1 Frontend SPA):** remove stale `+ on-demand Online live overlay` and `/ data-mode` (`rq2_mode` and Online mode were removed in Phase 102; state that the SPA loads static `data/quant.sqlite` + `data/signals/latest.json` with IndexedDB cache and `Refresh data`).
  3. **`rebalance/CHANGELOG.md`:**
     - Append one **Phase 102.2** row summarizing the restored worker syntax check, `build-static.py` path fix, and `SPEC.md`/`SKILL.md` alignment.
- **Acceptance:** Zero stale `api/signal` or `Online live overlay` / `data-mode` references in `SPEC.md` or `SKILL.md`; all modified files are UTF-8 (no BOM) with Unix `LF` line endings.

---

### Task 3 — Verification Gates & `spec-reviewer` Sign-Off (`orchestrator` -> `spec-reviewer`)
Run all gates from the **repo root** (prepend fnm Node dir to `PATH` if `node` is not on PATH):

```powershell
cargo check --target wasm32-unknown-unknown --manifest-path rebalance/engine-wasm/Cargo.toml
python rebalance\prep-data\scripts\verify-sqlite-to-wasm.py
python rebalance\prep-data\scripts\check-ui-i18n.py
python rebalance\prep-data\scripts\build-static.py
```

Finish by invoking **`spec-reviewer`** until it returns **`OK-TO-COMMIT`**.

---

## Separate Local-Only Note (Outside Repo — Do NOT Touch via Repo Commit)
- `C:\Users\7abor\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1` lines 12 & 20 use `0x80000001u` / `0x80000000u` (PowerShell 7 syntax), causing a `ParserError` on Windows PowerShell 5.1. Replace with `[uint32]0x80000001` and `[uint32]0x80000000` locally when convenient.
