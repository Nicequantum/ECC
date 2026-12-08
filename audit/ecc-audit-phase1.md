# ECC (affaan-m/ECC) — Phase 1 Audit Inventory

- **Audited commit:** `4adeee6732a12d1540f49a4d50a38ce8c97f9a53` (main HEAD; "Merge pull request #4052 … fix: close hook, replay, and canvas regression gaps"; 2026-11-19 20:13 ET). Package version `2.2.3` (`VERSION`, `package.json`).
- **Method:** full local clone at `/workspace/ecc-audit/ECC` (full history, 5,174 commits on main), file reads, `git shortlog`/`git log`, plus read-only GitHub API calls (repo metadata, compare, releases, issue search). No writes to any repo (upstream, Nicequantum/ECC, or Clarityauto).
- **Audit date:** 2026-12-07 (America/New_York).
- Legend: **[verified]** = read in source this session; **[derived]** = computed from verified data; **[uncertain]** = not fully checked.

---

## 1. Repo overview

| Item | Value |
|---|---|
| What it is | "ECC – the agent harness operating system": a plugin/installer bundle of agents, skills, commands, hooks, rules and MCP conventions for Claude Code, Codex, OpenCode, Cursor, Gemini, Kiro, Pi, etc. Not a standalone agent runtime. |
| License | MIT, `LICENSE`: "Copyright (c) 2026 Affaan Mustafa" [verified]. GitHub detects `mit`. |
| Stars / forks / watchers | 318,595 / 46,653 / 1,574 subscribers (GitHub API, 2026-12-07) |
| Open issues + PRs | `open_issues_count` = 297 (issues+PRs combined); search shows 121 open issues → ~176 open PRs [derived] |
| Default branch | `main`; created 2026-01-18 |
| Languages | JavaScript/Node (≥18) dominant (hooks, installers, libs); Python (`src/llm`, `skills/continuous-learning-v2`, dashboard, config-health); Rust (`ecc2/`, TUI + SQLite control-plane alpha); Shell; plus Go/Java/Perl/etc. only as *skill/rule content* |
| Tracked files | 4,951 (`git ls-files`) [verified] — ~1,550 of `docs/` are mostly translations |
| Releases | 20 tags (v1.0.0 2026-01-22 → v2.2.3 2026-10-01), cadence ≈ 1 release/month in 2026 [verified via `git tag`] |
| Main activity | 584 commits 2026-11-01→11-19. **No commit to `main` after 2026-11-19** (feature branches still pushed up to 2026-12-07; e.g. `affaan-m/ecc-cross-node-tcas`). |
| Nicequantum/ECC fork | Created 2026-12-08T02:36Z (= 2026-12-07 9:36 PM ET); `compare affaan-m:main…Nicequantum:main` → **identical, 0 ahead / 0 behind** (same SHA `4adeee6`). Fork has issues disabled, 0 stars. |

### Build / run model
- Distributed as npm package `ecc-universal` (+ `ecc-agentshield`, `ecc-pi-core`), Claude plugin slug `ecc@ecc`, and `install.sh` / `install.ps1` → `scripts/install-apply.js`, driven by manifests `manifests/install-{modules,profiles,components}.json` and per-harness targets `scripts/lib/install-targets/*.js` (adal, antigravity, claude, codex, copilot, cursor, gemini, grok, hermes, kimi, openclaw, opencode, qwen, zed…).
- Runtime deps (package.json): `ajv 8.20`, `js-yaml 5.5`, `sql.js 1.16`, `zod 4.6.7`, `@iarna/toml`. Rust `ecc2`: `ratatui 0.30`, `crossterm 0.29`, SQLite (rusqlite — [uncertain: confirm in Cargo.toml full deps]).
- Hooks are Node scripts invoked by the host harness (Claude Code hook protocol: JSON on stdin, exit code 2 = block). ECC does **not** itself run the agent loop for Claude/Codex; the host does.
- Only first-party agent loop: `src/llm/` (Python ReAct loop + provider abstraction) and `ecc2/` (Rust alpha session manager).

## 2. Architecture map

```
Host harness (Claude Code / Codex / OpenCode / Cursor / …)
   │  loads: agents/*.md  skills/*/SKILL.md  commands/*.md  rules/**  hooks/hooks.json  .mcp.json
   ├─ Hook events ──► scripts/hooks/*.js  (run-with-flags.js gate: profile minimal|standard|strict, ECC_DISABLED_HOOKS)
   │        ├─ PreToolUse: gateguard-fact-force, pre-bash-dispatcher, config-protection, block-no-verify, mcp-health-check…
   │        ├─ PostToolUse: post-bash-dispatcher/posttooluse-dispatcher, observe, cost/metrics bridge, quality-gate
   │        ├─ PreCompact/ SessionStart / SessionEnd / Stop: memory-persistence, llm-summary, cost-tracker, evaluate-session
   │        └─ writes ──► ~/.claude/{sessions,metrics}, ecc state-store (SQLite via sql.js), memory vault, instincts (homunculus)
   ├─ scripts/lib/agent-ir.js ──► schemas/agent.schema.json (ecc.agent-ir.v1) ──► per-harness emitters (.opencode, .pi, .codex, .cursor, .gemini…)
   ├─ scripts/lib/session-adapters/* ──► ecc.session.v1 canonical snapshot ──► state-store / control-pane / ecc2
   └─ scripts/orchestrate-worktrees.js + tmux-worktree-orchestrator.js ──► N tmux panes × git worktrees (parallel workers)
ecc2/ (Rust)  : SQLite session store, daemon, TUI, worktrees, inter-session messages, tool-call risk scoring
src/llm/ (Py) : LLMProvider ABC, 7 providers, ToolRegistry/ToolExecutor, ReActAgent
```

Top-level dirs (tracked file counts): `docs` 1550, `skills` 660 (328 SKILL.md), `tests` 646, `scripts` 416, `docker` 333, `pi` 223, `rules` 122, `commands` 99, `examples` 89, `agents` 72, `assets` 54, `src` 24, `ecc2` 21, `schemas` 17, `legacy-command-shims` 13, `manifests` 11, `hooks` 10. Dot-dirs holding harness-specific copies: `.agents` 121, `.kiro` 155, `.opencode` 85, `.cursor` 73, `.claude` 13, `.github` 35, `.codex` 8, others ≤ 6 each.

## 3. Category counts [verified by `ls`/`find`/frontmatter parse]

| Category | Count | Location |
|---|---|---|
| Agents | **72** | `agents/*.md` (model tiers: sonnet 62, haiku 6, opus 4; `color` on only 5) |
| Skills | **328** (SKILL.md) | `skills/*/SKILL.md`; origin metadata: ECC 219, community 49, ECC direct-port 8, other 1–4 each. `.agents/skills` mirrors 49 |
| Commands | **99** | `commands/*.md` (plus 13 in `legacy-command-shims/`) |
| Rules | **122 files / 22 dirs** | `rules/{common,angular,arkts,cpp,csharp,dart,fsharp,golang,java,kotlin,nuxt,perl,php,python,react,react-native,ruby,rust,swift,typescript,vue,web}` |
| Hook handlers | **28** across 8 events | `hooks/hooks.json`: PreToolUse 10, Stop 8, UserPromptSubmit 2, SessionStart 2, PostToolUse 2, PostToolUseFailure 2, PreCompact 1, SessionEnd 1; sidecar IDs `hooks/hooks.metadata.json`; variants `codex-hooks.json`, `antigravity-hooks.json`, `qoder-hooks.json`, `hermes/` |
| JSON schemas | 17 | `schemas/*.json` |
| Contexts | 3 | `contexts/{dev,research,review}.md` |
| MCP | 1 default connector policy; catalog in `mcp-configs/mcp-servers.json` | `docs/MCP-CONNECTOR-POLICY.md` |
| Install modules/profiles | manifests | `manifests/install-*.json`, `manifests/context-profiles/{lean,full}@1.json` |

Skill categories are *not* formally taxonomized (no category field); by name they span: coding standards/patterns per language & framework (large majority), testing/TDD/verification, agent/harness engineering (`agentic-os`, `agent-harness-construction`, `autonomous-loops`, `continuous-agent-loop`, `team-agent-orchestration`, `gateguard`, `context-budget`, `strategic-compact`, `unified-memory`, `continuous-learning-v2`), security, ops/business (logistics, customs, energy, healthcare, finance, marketing/content), homelab/network, media, scientific DBs. Many are domain content irrelevant to Clarityauto.

---

## 4. Primitive-by-primitive

### 4a. Agent definition schema
**Paths:** `agents/*.md` (72); `schemas/agent.schema.json`; `scripts/lib/agent-ir.js` (157 lines), `agent-tool-map.js`, `agent-tools.js`, `agent-emit-pi.js`, `agent-compress.js`; `agent.yaml` (gitagent export, spec_version 0.1.0); per-harness conversions `scripts/build-opencode-agents.js`, `gemini-adapt-agents.js`, `qwen-adapt-agents.js`, `agent-convert.js`.

**Declaration format:** Markdown + YAML frontmatter (Claude Code subagent format):
```yaml
---
name: planner
description: Expert planning specialist … Use PROACTIVELY …
tools: Read, Grep, Glob
model: opus
---
```
All 72 agents have exactly `name, description, tools, model`; `color` optional (5). Body = system prompt; every agent opens with a "## Prompt Defense Baseline" block (6-bullet injection/secret-leak hardening — reusable verbatim idea).

**Canonical IR** (`ecc.agent-ir.v1`, JSON Schema draft-07, `additionalProperties:false`): **required** `schema, id (^[a-z0-9-]+$), name, description, tools[], body`; **optional** `model` (enum haiku|sonnet|opus), `color`, `frontmatter` (lossless raw). `parseAgentFile()` → `validateIr()` (Ajv). Emitters map tool names per harness with a **no-privilege-escalation invariant** (Read/Grep/Glob never map to `bash`; unmapped tools surfaced as `unsupported`, never silently dropped) — `CLAUDE_TO_PI_TOOLS` in `agent-tool-map.js`.

**Assessment:** Thin but well-engineered. Model is a 3-value Claude tier enum; no fields for fallback model, retry policy, budget, permissions beyond tool list, handoff targets, or memory scope. `agent.yaml` has `model.preferred: claude-opus-4-6` / `fallback: [claude-sonnet-4-6]` — declarative only, no runtime consumer found [verified: grep]. 
**Reuse:** HIGH for the IR+emitter+invariant pattern; LOW for the 72 agent prompts themselves (code-review specializations per language).

### 4b. Tool routing / permissions
There is **no central tool router**; routing = (1) per-agent `tools:` allowlist, (2) hook interception, (3) a Python `ToolRegistry`.
- **Hook gating:** `hooks/hooks.json` matchers (`Bash`, `PowerShell`, `Write|Edit|MultiEdit`, `^mcp__`, `Skill`, `.*`) → `scripts/hooks/run-with-flags.js <hookId> <script> <profiles>`; flag logic `scripts/lib/hook-flags.js` (`ECC_HOOKS_ENABLED`, `ECC_HOOK_PROFILE=minimal|standard|strict`, `ECC_DISABLED_HOOKS`). Dispatchers consolidate hooks: `pre-bash-dispatcher.js`, `post-bash-dispatcher.js`, `posttooluse-dispatcher.js`. `FAIL_CLOSED_ON_TRUNCATION_HOOKS` makes gateguard + mcp-health-check fail closed when input is truncated; `hook-watchdog.js` bounds runtime; `hook-input-limits.js` bounds stdin (1 MB default).
- **Policy hooks:** `block-no-verify.js`, `config-protection.js`, `pre-bash-dev-server-block.js`, `pre-bash-commit-quality.js`, `gateguard-fact-force.js` (~2,170 lines; Edit/Write first-touch denial → agent must present importers/schemas/verbatim instruction, with `GATEGUARD_FACT_FORCE_MAX_DENIALS`, `GATEGUARD_EXEMPT_GLOBS`, `ECC_GATEGUARD=off`), supporting libs `gateguard-*.js`, `shell-split.js`, `shell-substitution.js`, `powershell-destructive-command.js`, `gateguard-readonly-shell.js`. Open upstream issue #4242 reports it forces a refused call per new file.
- **Skill/context routing:** `scripts/lib/context-routing-index.js`, `context-selection.js`, `context-retrieval.js`, `manifests/context-packs/skill-triggers@1.json`, `skill-registry@1.json`; `npm run routing:check`.
- **Python registry** (`src/llm/tools/executor.py`): `ToolRegistry.register(ToolDefinition, func)`, `ToolExecutor.execute/execute_all(_async)`; error text returned to the model is deliberately generic (`"Error executing {name}: tool failed"`) so raw exceptions/credentials never reach the model.
- **MCP:** `mcp-configs/mcp-servers.json`, `docs/MCP-CONNECTOR-POLICY.md` (exactly one default connector), `scripts/mcp-inventory.js`, `mcp-health-check.js`.
- **Model routing:** only `commands/model-route.md` (prompt-level haiku/sonnet/opus heuristic); not code.

**Reuse:** HIGH — the hook-gate pattern (profiles, per-hook disable IDs, fail-closed-on-truncation, watchdog) and the read-only-shell classifier; MEDIUM — gateguard (note third-party origin, see License).

### 4c. Context management
- **Compaction hooks:** `scripts/hooks/pre-compact.js` (PreCompact → LLM-generated session summary written between `<!-- ECC:SUMMARY:START/END -->` markers via `scripts/lib/llm-summary.js`; falls back to plain log entry if transcript/LLM unavailable); `suggest-compact.js` (tool-call count threshold 50 then every 25, plus transcript-`usage`-based threshold scaled to window: 160k of 200k / 250k of 1M, re-remind each 60k); `ecc-context-monitor.js`; `context-gate.js` (UserPromptSubmit; `ECC_CONTEXT_GATE_MODE=advisory|enforce`; at threshold forces clean stop + session-scoped checkpoint; coordinates with other hooks via `context-gate-state.js`).
- **Context packs / profiles:** `manifests/context-packs/*.json`, `manifests/context-profiles/{lean,full}@1.json`, `scripts/lib/context-{profiles,pack-registry,carriers,neighbors,selection,retrieval}.js`; schemas `context-carrier`, `context-pack-registry`, `context-profile`. Digest-pinned (sha256) read-only "carrier proposals" (`ecc.context-carrier.v1`) selecting subsets of skills per harness target — a skill-budget mechanism.
- **Skills:** `skills/context-budget`, `strategic-compact`, `token-budget-advisor`, `prompt-caching-strategy`, `iterative-retrieval`; `docs/token-optimization.md`; `scripts/lib/transcript-context.js`.
- **Python:** `src/llm` has *no* context-window management (a `ContextLengthError` class exists; nothing consumes it beyond that) [verified: types only].
**Reuse:** HIGH for the pre-compact summary/restore + window-scaled thresholds + gate/advisory split; MEDIUM for context-profile/digest design.

### 4d. Event / audit logging
- **State store:** `scripts/lib/state-store/` (sql.js SQLite; tables `sessions, skill_runs, skill_versions, decisions, install_state, governance_events, work_items` + `schema_migrations`; `file-lock.js`, `migrations.js`, `queries.js`), schema `schemas/state-store.schema.json` (`ecc.state-store.v1`).
- **Governance events:** `scripts/hooks/governance-capture.js` (opt-in `ECC_GOVERNANCE_CAPTURE=1`; event types `secret_detected, policy_violation, security_finding, approval_requested, hook_input_truncated`).
- **Cost/metrics:** `cost-tracker.js` (Stop hook → `~/.claude/metrics/costs.jsonl`, cumulative per-session rows + atomic snapshot; code comment records an earlier bug that wrote 2,340 zero-filled rows), `ecc-metrics-bridge.js`, `post-bash-command-log.js`, `session-cost-snapshot.js`.
- **Third-party:** `scripts/hooks/insaits-security-monitor.py` + wrapper → `.insaits_audit_session.jsonl` (header says **Apache 2.0**, see License).
- **Tamper-evident journal:** `scripts/lib/eval-harness/` (`envelope.js` — `capsule-envelope/v1`: hash-chained entries, 5 lineages plan/attempt/interaction/environment/strategy, side-effect classes SE0–SE4, default-deny payload allowlist + secret canary scan; `receipt.js`, `replay.js`, `effect-fence.js`, `canonical.js`; schema `schemas/capsule-envelope.schema.json`). Note `effect-fence.js` header states the execution entrypoint is **retired** ("No JS interception … provides OS containment") — treat as partially deprecated [verified header].
- **Rust:** `ecc2/src/observability/mod.rs` — `ToolCallEvent{session_id, tool_name, input_summary, input_params_json, output_summary, duration_ms, risk_score}`, `RiskAssessment{score, reasons, suggested_action: Allow|Review|RequireConfirmation|Block}`, `ToolLogger`.
- **Docs:** `docs/architecture/observability-readiness.md`, `session-adapter-contract.md`, `verified-work-item-outcomes.md`; `docs/command-logging.md`.
**Reuse:** HIGH — hash-chained capsule envelope and governance_events taxonomy map closely to compliance/ledger use cases; session adapter contract (`ecc.session.v1`).

### 4e. Fallback and retry policy — **THIN; mostly absent**
- **Model fallback:** only declarative (`agent.yaml` model.preferred/fallback; `/model-route` "fallback model if first attempt fails" prose). **No runtime provider failover.** `src/llm/providers/resolver.py` picks one provider from `LLM_PROVIDER` env / `.llm.env` / default `claude`; "fallback" hits in providers are just env-var name fallbacks.
- **Error handling in loop:** `ReActAgent.run()` (`src/llm/tools/executor.py`): `max_iterations=10`; on `LLMError` returns `LLMOutput(stop_reason="provider_error")` — **no retry**; on exhaustion `stop_reason="max_iterations"`. `_ProviderGate` serializes provider calls per provider (queue/permit). Typed errors exist (`AuthenticationError, RateLimitError, ContextLengthError, ModelNotFoundError, ToolExecutionError`) but nothing branches on them for retry.
- **Real backoff code:** `scripts/hooks/mcp-health-check.js` — per-MCP-server health state persisted outside conversation; exponential backoff `min(30s × 2^(failures−1), 10 min)` (`ECC_MCP_HEALTH_BACKOFF_MS`), reconnect on 401/403/429/503, TTL 2 min, probe timeout 5 s; `scripts/lib/session-bridge.js`/`atomic-write.js` — rename retry ×5 with exponential 20 ms+ backoff for transient FS errors; gateguard denial cap; agent `loop-operator` + `skills/autonomous-loops`, `continuous-agent-loop`, `santa-method` describe stall/retry-storm handling as *prompt policy* only.
**Reuse:** LOW for code (Clarityauto's `agent-fallback` repo likely exceeds this — confirm in phase 2); MEDIUM for the MCP health-state/backoff design and the "generic error to model, detail to logs" rule.

### 4f. Multi-agent orchestration
- **Delegation by prompt:** AGENTS.md "Agent-First"; agents `planner`, `architect`, `chief-of-staff`, `loop-operator`, `harness-optimizer`, `gan-{planner,generator,evaluator}`; commands `/multi-plan|execute|workflow|backend|frontend`, `/orch-*` (6), `/santa-loop`, `/gan-build`, `/loop-start`; skills `team-agent-orchestration` (work-item Kanban: backlog→ready→running→review→blocked→merged→archived; owner/scope/evidence/merge-gate), `dmux-workflows`, `parallel-execution-optimizer`, `plan-orchestrate`, `orch-pipeline`, `devfleet`.
- **Executable parallelism:** `scripts/orchestrate-worktrees.js <plan.json> [--execute|--write-only]` → `scripts/lib/tmux-worktree-orchestrator.js` (plan with `sessionName`, `workers[]`, `launcherCommand` templates with `{worker_name} {worktree_path} {branch_name} {task_file} {handoff_file} {status_file}`, `seedPaths` constrained inside repoRoot; dry-run by default) + `worktree-lifecycle/`, `orchestration-session.js` (parses per-worker handoff/status markdown), `orchestrate-codex-worker.sh`, `orchestration-status.js`, `work-items.js`, `scripts/lib/control-pane/` (work-item mutations, runner, worker, HTTP server).
- **Rust `ecc2`:** `HarnessKind` {Claude, Codex, OpenCode, Gemini, Cursor, Kiro, Trae, Zed, FactoryDroid, Windsurf}; `SessionState` {Pending, Running, Idle, Stale, Completed, Failed, Stopped}; `comms::MessageType` {TaskHandoff{task,context,priority}, Query, Response, Completed{summary,files_changed}, Conflict{file,description}} with `TaskPriority` Low..Critical persisted via `StateStore`; scheduled tasks, remote-dispatch requests, daemon. README states **alpha / not GA**. Very large files (`tui/dashboard.rs` 15.5k lines, `session/manager.rs` 8.9k, `store.rs` 9k, `main.rs` 13k) → hard to adopt piecemeal.
- Proximity/graph: `scripts/lib/agent-proximity/`.
**Reuse:** HIGH conceptually (work-item contract, handoff message types, worktree isolation); code reuse MEDIUM (JS orchestrator is tmux/git-worktree specific = coding-agent oriented).

### 4g. Memory systems
- **Memory vault** (`ecc.memory.v1`): `schemas/memory.schema.json`, `scripts/lib/memory-vault{,-format}.js`, `scripts/memory.js`, `scripts/memory-mcp.mjs` (MCP server), `hooks/memory-persistence/`. Markdown docs with fields `id, title(≤200, control-char/bidi-safe), kind{context,decision,fact,handoff,lesson,note,preference,runbook}, scope{project,team,user}, trust{unreviewed only}, status{active,rejected,superseded}, sourceHarness, targetHarnesses[], tags, links, createdAt, updatedAt, body`. Design rules: recalled memories are *context, not instructions*; secret scanning (`findPotentialSecrets`), path-safety / trusted-root assertions, caps (5,000 files, 16 MB scan, 100 results, 500-char query).
- **Continuous learning v2** (`skills/continuous-learning-v2/`): hook `observe.sh` captures Pre/PostToolUse observations → background observer agent (Haiku; `observer-loop.sh`, off by default: `observer.enabled:false`, every 5 min, ≥20 observations) → atomic "instincts" with confidence 0.3–0.9, project-scoped storage under `${XDG_DATA_HOME}/ecc-homunculus/projects/<hash>/`, promotion to global after seen in 2+ projects, CLI `instinct-cli.py`, commands `/instinct-{status,export,import}`, `/evolve`, `/promote`, `/projects`; `scripts/lib/instinct-relevance.js`; `skill-evolution/` + `skill-improvement/` (health, versioning, provenance, amendify).
- **Session memory:** `session-manager.js`, `session-aliases.js`, `/save-session`, `/resume-session`, sessions dir `.tmp` files with summary markers; `skills/unified-memory`; `context-and-decisions`, `recursive-decision-ledger` skills; `decisions` table in state store; Rust context graph (`ContextGraphEntity/Relation/Observation`, recall/compaction stats in `ecc2/src/session/mod.rs`).
**Reuse:** HIGH — memory-vault schema + trust model, instinct confidence/promotion model.

---

## 5. License status per primitive

| Primitive / area | Status |
|---|---|
| Repo root | **MIT**, © 2026 Affaan Mustafa. `package.json`, `pyproject.toml`, `ecc2/Cargo.toml`, `pi/core/package.json` all say MIT. Fork-compatible; MIT requires keeping copyright + permission notice in copies/substantial portions. |
| Agent schema / IR (4a) | MIT first-party. Agent prompts: MIT, but some agents/skills originate from community contributors (49 skills `origin: community`) — covered by repo MIT under standard PR contribution; **no CLA/DCO found** [uncertain: not exhaustively searched]. |
| Tool routing (4b) | MIT, **except `gateguard`**: skill front-matter `origin: community`; hook header says "Full package: pip install gateguard-ai, Repo: github.com/zunoworks/gateguard" → upstream is a **separate third-party project**; its license was not verified here — **check zunoworks/gateguard license before copying**. |
| Context (4c) | MIT first-party. |
| Audit logging (4d) | MIT, **except `scripts/hooks/insaits-security-monitor.py` — header "License: Apache 2.0"** (needs NOTICE/attribution if reused). |
| Fallback/retry (4e) | MIT. |
| Orchestration (4f) | MIT. `ecc2` MIT (Cargo `license = "MIT"`); Rust crate deps carry their own licenses (not audited). |
| Memory (4g) | MIT first-party; `skills/continuous-learning-v2` migration script references "homunculus" (prior art, [uncertain] provenance). |
| **Non-MIT / mixed files found** | `skills/osint-investigation/LICENSE.txt` — **CC BY-SA 4.0 (share-alike; avoid copying into proprietary repos)**; `skills/context-and-decisions/LICENSE` (and copies in `.agents/skills/…`, `pi/core/skills/…`) — MIT © 2026 **Matt Pocock** (third-party attribution required); 8 skills declare `license: Apache-2.0` (carrier-relationship-management, customs-trade-compliance, energy-procurement, inventory-demand-planning, logistics-exception-management, production-scheduling, quality-nonconformance, returns-reverse-logistics) and 1 `CC-BY-SA-4.0` (osint-investigation); `skills/taste-application/scripts/LICENSE` MIT © Affaan Mustafa. Also 4 skills contributed by "Health1 Super Speciality Hospitals — Dr. Keyur Patel" (license terms not separately stated; covered by repo MIT [uncertain]). |
| Trademark/branding | "ECC", ecc.tools, ECC Pro/GitHub App/AgentShield are commercial offerings of the maintainer (README: "OSS stays free", Pro from $19/seat/mo). MIT covers code only; no trademark grant assessed. |

Net: the seven target primitives are MIT and safely adoptable with attribution; avoid CC BY-SA and handle Apache-2.0 / third-party-origin files individually.

## 6. Maintainer / bus-factor risk

**Overall (git shortlog on main, HEAD `4adeee6`):** 585 distinct author names. Affaan Mustafa (4 identities: dcube.ai 1106, affaanmustafa.com 303, gmail 198, noreply `affaan-m` 141) = **1,748 of 5,174 commits ≈ 34%** [derived]; `haelyra` = **971 ≈ 19%** and authored the last merge commit; together ≈ 53%. Then `montjeffrey`/Jeffrey Montoya ~184, dependabot 84, L4XB 83, ~580 more long-tail. Since 2026-11-01: `haelyra` 299 of 584 commits ≈ 51% (Afloat 45, montjeffrey 27).

| Primitive | Top authors on its paths | Commits | Last change | Bus-factor note |
|---|---|---|---|---|
| Agent schema/IR | Affaan 45, haelyra 16, Hawthorn 8, K. Kapuściak 6 | 137 | 2026-11-19 | Single maintainer dominant (≈33%+) |
| Tool routing/hooks | Affaan 59, haelyra 43, J. Montoya 18, montjeffrey 11 | 229 | 2026-11-19 | Two-maintainer; gateguard 3rd-party origin |
| Context mgmt | **haelyra 135**, Affaan 28, J. Montoya 19 | 276 | 2026-11-19 | Dependent on one non-owner contributor (49%) |
| Audit/logging | Affaan 22, haelyra 13, Yann Roberto 8, Neo 5 | 64 | 2026-11-19 | Newer (since 2026-03-04), still churning |
| Retry/fallback/providers | haelyra 53, Affaan 39, Seekers2001 14 | 188 | 2026-11-19 | Mostly absent anyway |
| Orchestration (incl. ecc2) | Affaan 146, haelyra 23, Harry 14, Harry Chen 10 | 240 | 2026-11-19 | **Highest single-person concentration** (61%) |
| Memory | Affaan 52, haelyra 19, G. Dubey 10, montjeffrey 8 | 163 | 2026-11-19 | Affaan ≈ 32% |
| `ecc2` only | Affaan 216, haelyra 27, dependabot 24, Harry 15 | 302 | 2026-11-19 | Alpha; 56k LOC Rust |
| `src/llm` | haelyra 13, FenjuFu 8, octo-patch 8, Affaan 7 | 67 | 2026-11-16 | Community-maintained, small |

**Other risk factors**
- **Velocity/churn:** ~30 commits/day in Nov 2026; 20 releases in ~8 months; 2.0 → 2.2.3 in 4 months → API/schema instability; many `repair/...postmerge` PRs (e.g. #4052). Pin by SHA/tag, never track main.
- **Main idle since 2026-11-19** while feature branches active up to 2026-12-07 [verified via `git ls-remote`]; possible release freeze or integration branch workflow — check before relying on "latest".
- **Backlog:** ~121 open issues, ~176 open PRs [derived] — triage capacity is stretched.
- **Vendor coupling:** Heavy to Claude Code hook protocol & plugin format (Claude tool names are IR source of truth; model enum is Claude tiers only; `agent.yaml` names claude-opus-4-6/sonnet-4-6; default LLM provider `claude`). Multi-harness emitters exist but are lossy (e.g. WebSearch/WebFetch unmapped for Pi).
- **Commercial layer:** ECC Pro / GitHub App / AgentShield (ecc.tools) are separate paid services; some docs reference them (`docs/ECC-PRO-SECURITY-ROADMAP.md`); open-source core stays MIT but roadmap tilt toward SaaS is possible.
- **Supply chain:** repo itself warns of malicious third-party re-uploads; install only from the official sources. The `pi/`, `docker/` (333 files), `.kiro` (155) trees are large generated/mirrored surfaces — [uncertain] how much is hand-maintained vs generated (see `scripts/catalog.js`, `catalog:sync`).
- **External services:** npm registry (release), Discord/ecc.tools, GitHub Apps; runtime hooks are local, no mandatory external call found [uncertain: `llm-summary.js` invokes an LLM call during PreCompact — confirm provider/credentials path in phase 2].

## 7. Other reusable pieces (outside the 7 buckets)
- **Install system:** manifest-driven selective install with state + uninstall/repair/doctor (`install-plan.js`, `install-apply.js`, `install-state.js`, `doctor.js`, `repair.js`, `docs/SELECTIVE-INSTALL-ARCHITECTURE.md`).
- **Harness adapter compliance & audit:** `scripts/harness-audit.js`, `harness-adapter-compliance.js`, `platform-audit.js`, `docs/architecture/harness-adapter-compliance.md`.
- **CI validators:** `scripts/ci/validate-hooks.js` (hook/sidecar fingerprint drift), `check-hooks-schema-keys.js`, `validate-workflow-security.js`, `verify-release-gates.js`, `supply-chain-advisory-sources.js`; `npm run catalog:check`, `routing:check`, `carrier-closure:check`.
- **Security:** `skills/agent-security-hardening`, `security-scan`, `web-perimeter-owasp-2025-audit`, `SECURITY.md`, `the-security-guide.md`, `.gitleaksignore`, `scripts/lib/path-safety.js`, `loopback-guard.js`, `atomic-write.js`.
- **Eval:** `skills/eval-harness`, `agent-eval`, `agent-self-evaluation`, `scripts/eval-harness.js`, `docs/architecture/eval-harness-frameworks.md`.
- **Plan canvas / UI canvas** (`scripts/lib/plan-canvas`, `ui-canvas`), statusline, control-plane view (`docs/control-plane/VIEW-CONTRACT.md`).
- **Domain skills with possible Clarityauto relevance:** `healthcare-phi-compliance`, `hipaa-compliance`, `customs-trade-compliance`, `returns-reverse-logistics`, `quality-nonconformance`, `agent-payment-x402`, `roundhouse-x402` (check each license: several are Apache-2.0).

## 8. Risks summary

| # | Risk | Severity | Primitive(s) | Mitigation |
|---|---|---|---|---|
| 1 | Two contributors ≈ 53% of commits; owner ≈ 61% of orchestration/ecc2 | High | all, esp. 4f | Vendor/pin by SHA; extract *patterns/schemas*, not whole runtime |
| 2 | Extreme churn, schema versions bumping (ecc.*.v1 but 20 tags in 8 mo.) | High | all | Pin tag v2.2.3 / `4adeee6`; re-diff before each adoption |
| 3 | Claude-Code coupling (hook protocol, tool names, 3-tier model enum) | Med-High | 4a, 4b, 4c | Adopt IR + emitter pattern; add provider-neutral model field |
| 4 | Fallback/retry essentially absent | Info/Med | 4e | Don't expect ECC to improve `agent-fallback`; reverse direction (ECC could adopt) |
| 5 | Mixed licenses: CC BY-SA 4.0 (osint-investigation), Apache-2.0 (9 skills + insaits hook), MIT © Matt Pocock, gateguard 3rd-party | Medium | 4b, 4d | License allowlist; skip SA content; preserve attribution/NOTICE |
| 6 | `ecc2` alpha, 56k-line Rust, not GA | Medium | 4f | Treat as design reference only |
| 7 | `eval-harness` execution entrypoint retired | Low-Med | 4d | Use envelope/receipt/canonical modules; skip gate/execution |
| 8 | Main idle since 2026-11-19; backlog 297 open issues+PRs | Medium | all | Verify branches (`affaan-m/ecc-cross-node-tcas` etc.) before treating main as latest |
| 9 | Commercial upsell (ECC Pro, AgentShield) may drive roadmap | Low-Med | n/a | Keep MIT-only code; no dependency on ecc.tools services |
| 10 | Some counts/claims unverified (see [uncertain] tags) | Low | n/a | Phase 2 verification list below |

## 9. Recommended next extraction steps (aimed at phase 2)

Ordered; all read-only until Harris gives an explicit go.
1. **Pin and snapshot** the audited commit (`4adeee6` / tag v2.2.3) in a read-only audit workspace (not in any Clarityauto repo). Resolve the open items: gateguard upstream license (`zunoworks/gateguard`), CLA/DCO status, `llm-summary.js` LLM call path, Cargo full dependency list, which top-level trees are generated.
2. **Inventory the Clarityauto repos in the same structure** (agent defs, tool allowlists, hooks/middleware, logging, fallback/retry, orchestration, memory) for: merlinus-agent-university, agent-fallback, sentinel-forge, sentinel-ai, sentinel-watch, merlinus-platform, Warranty-Reimbursement-Atlas, clarity-compliance-hub, clarityauto-anchor/verity. Needs read access to each repo (GitHub connector, read-only).
3. **Diff the three highest-value primitives first:**
   a. *Audit logging* — ECC `capsule-envelope/v1` hash-chain + SE0–SE4 effect classes + `governance_events` vs sentinel-watch / clarity-compliance-hub / clarityauto-anchor-verity (ledger/anchor integrity, warranty-claim evidence trails).
   b. *Memory* — `ecc.memory.v1` (kind/scope/trust/status, "recalled ≠ instructions", secret scan) vs merlinus-agent-university / merlinus-platform memory.
   c. *Agent definition schema* — `ecc.agent-ir.v1` + emitter privilege invariant vs agent definitions in merlinus-agent-university and sentinel-forge.
4. **Diff tool-routing/hook-gate pattern** (profiles minimal/standard/strict, fail-closed truncation, watchdog, destructive-shell classifier) against sentinel-forge / sentinel-ai guardrails; and **reverse-diff fallback/retry** (agent-fallback likely stronger — identify what ECC's MCP health-state backoff and generic-error-to-model rule add).
5. **Orchestration contract:** compare ECC work-item states + `MessageType` handoff (TaskHandoff/Query/Response/Completed/Conflict) with merlinus-platform's multi-agent flows; decide pattern-only adoption (no `ecc2` code).
6. Produce the **per-repo benefit map** with a license-gated shortlist (MIT-only files, attribution list) and an adoption-risk rating; get Harris's explicit approval before any code change, branch, or PR in Clarityauto/Nicequantum repos.

## 10. Verification log / uncertainties
- GitHub API (stars/forks/issues/releases) fetched 2026-12-07 ~9:40 PM ET; numbers drift.
- Open-PR count (~176) is derived from `open_issues_count` (297) − open issues (121); my search query `is:pr` was overridden by the tool's `is:issue` filter, so PR count not directly confirmed.
- `git shortlog` percentages merge four Affaan identities by name; other contributors may have multiple identities too (e.g. montjeffrey / Jeffrey Montoya counted separately in tables).
- Did not execute any ECC code or tests; all analysis is static reading.

## Errata (added in phase 2, 2026-12-07)
- `scripts/hooks/gateguard-fact-force.js` is 2,848 lines, not about 2,170. Its upstream zunoworks/gateguard is MIT, (c) 2026 Hirokazu Seto / ZUNO WORKS K.K.
- No CLA/DCO is verified (see phase 2, section 1).
- `llm-summary.js` shells out to `claude --model haiku -p` (Claude Code CLI auth), sending the last 25 text turns, capped at 7,000 chars (see phase 2, section 1.3).
