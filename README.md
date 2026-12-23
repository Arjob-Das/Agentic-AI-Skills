# Agentic-AI-Skills

Reusable, tool-agnostic skills for agentic AI coding tools—covering project scaffolding, workspace and environment setup, drift diagnostics, metric-driven planning, spec-strict implementation, hierarchical adversarial review loops, and cross-tool global skill syncing.

Works with any agentic coding tool that supports `SKILL.md` skills (for example: Claude Code, OpenAI Codex, Cursor, Windsurf, OpenCode, GitHub Copilot, Gemini CLI, and Antigravity).

## Included Skills (`skills/`)

| Skill | Trigger | Purpose | Bundled Helpers |
|---|---|---|---|
| [`scaffolding-init`](#scaffolding-init) | `"scaffolding init"` | Bootstrap repo layout, git hygiene, baseline lint/test/CI, `.agents/` / `AGENTS.md`, and `.scaffold/manifest.json` | `references/manifest-schema.md` |
| [`workspace-init`](#workspace-init) | `"workspace init"` | Prepare a local clone/worktree (git state, toolchains, hooks, agent configs, smoke checks) | — |
| [`env-setup`](#env-setup) | `"env setup"` | Provision isolated runtimes/venvs and `.env` safely without exposing or overwriting secrets | `scripts/check_env.py` |
| [`scaffold-update`](#scaffold-update) | `"scaffold update"` | Upgrade managed scaffold files and agent configs safely with ownership-aware diffs | — |
| [`scaffold-doctor`](#scaffold-doctor) | `"scaffold doctor"` | Read-only audit for scaffold drift, skill/config validity, `.gitignore`/secret hygiene, and entrypoints | `scripts/doctor_check.py` |
| [`improvement-plan-with-metrics`](#improvement-plan-with-metrics) | `"improvement plan with metrics"` | Build evidence-backed plans with measured baselines, targets, guardrails, and phase gates | `references/plan-template.md` |
| [`devils-advocate-spec-implementation`](#devils-advocate-spec-implementation) | Implement plan with devil's advocate | Execute approved specs strictly with adversarial decision gates and traceability matrices | `references/devils-advocate-prompts.md` |
| [`review-loop`](#review-loop) | `"review loop"` / `/review-loop` | Bounded (max 10 loops) self-contained hierarchical multi-repo adversarial review-and-fix loop with flexible scoping (changes, targets, chat/requirements, tickets, branches, authors, time windows, full repo), delta-first checks, full confirmation gates, and a hard no-commit/no-push rule | `scripts/prepare_review_snapshot.py`, `references/*.md`, `references/bundled/` |
| [`review-loop-antigravity`](#review-loop-antigravity) | `"review loop antigravity"` / `/review-loop-antigravity` | Antigravity-specific variant of `review-loop` (retains optional commit-on-`CONFIRMED_CLEAN` policy and Antigravity model snapshot; use `review-loop` for the generalized, self-contained, never-commit version) | `scripts/prepare_review_snapshot.py`, `references/*.md` |
| [`sync-skills`](#sync-skills) | `"sync skills"` / `/sync-skills` | Copy/sync all skills in this repo to explicit global skill directories across agentic AI tools | `scripts/sync_skills.py` |

## Installing Globally

### Alternative 1: Run `sync-skills` Directly From This Repo (No Manual Copy Needed)

You do **not** need to copy any skills (including `sync-skills`) into your global directory first. Clone this repo (or open it in your agentic AI coding tool) and point your agent directly at `skills/sync-skills/SKILL.md`:

```text
Read skills/sync-skills/SKILL.md in this repo and run it to sync all skills under skills/ to the global skills directories of my installed agentic AI tools. Preview with --dry-run first, then sync with --verify.
```

If you are working in a different workspace, give the full path to `SKILL.md`:

```text
Read /path/to/Agentic-AI-Skills/skills/sync-skills/SKILL.md and run it to sync all skills from /path/to/Agentic-AI-Skills/skills to the global skills directories of my installed agentic AI tools.
```

The agent detects your OS and installed tools, resolves each tool's actual global skills path at runtime (asking if any path is ambiguous), previews with `--dry-run`, runs `sync_skills.py` with explicit `--dest` flags, and verifies the synced copies with `doctor_check.py`.

### Alternative 2: Run the Sync Script Directly

`scripts/sync_skills.py` contains **no hardcoded tool paths**. Preview with `--dry-run`, then pass explicit `--dest "<label>=<path>"` flags (or plain `--dest "<path>"`):

```bash
python3 skills/sync-skills/scripts/sync_skills.py \
  --dest "claude-code=$HOME/.claude/skills" \
  --dest "codex=$HOME/.codex/skills" \
  --dry-run

python3 skills/sync-skills/scripts/sync_skills.py \
  --dest "claude-code=$HOME/.claude/skills" \
  --dest "codex=$HOME/.codex/skills" \
  --verify
```

Windows example (`py -3` or `python`):

```powershell
py -3 skills\sync-skills\scripts\sync_skills.py `
  --dest "cursor=C:\Users\you\.cursor\skills" `
  --dest "codex=C:\Users\you\.codex\skills" `
  --verify
```

*(Replace paths with the actual global skills directories for your OS and installed tools.)*

### Manual Copy

To copy skills manually instead of using `sync-skills`, copy `skills/*` into your tool's global skills directory (replacing `<global-skills-dir>` with the actual path for your OS and tool):

```bash
mkdir -p "<global-skills-dir>"
cp -a skills/* "<global-skills-dir>/"
```

### Verify All Skills

```bash
python3 skills/scaffold-doctor/scripts/doctor_check.py --skills-dir skills
```

---

## How the Skills Intertwine

The skills form a modular lifecycle—use any skill standalone or chain them end-to-end:

```mermaid
flowchart TD
    Sync["sync-skills<br/>(Install / update across tools)"] -.->|makes available globally| Init
    Init["scaffolding-init<br/>(Bootstrap layout + .scaffold/manifest.json)"] --> WS["workspace-init<br/>(Git, toolchains, hooks, smoke check)"]
    WS -->|"missing .env / deps"| Env["env-setup<br/>(Isolated venv + safe .env)"]
    Env --> Doc["scaffold-doctor<br/>(Read-only health & drift audit)"]
    WS --> Doc
    Doc -->|"drift / outdated template"| Upd["scaffold-update<br/>(Ownership-aware upgrade & merge)"]
    Upd --> Doc

    Doc -->|"healthy baseline"| Plan["improvement-plan-with-metrics<br/>(Baselines, targets, guardrails)"]
    Plan --> Impl["devils-advocate-spec-implementation<br/>(Strict-to-spec + adversarial gates)"]
    Impl --> Loop["review-loop<br/>(Delta-first multi-repo review & fix)"]
    Loop -->|"re-check repo health"| Doc
    Loop -->|"CONFIRMED_CLEAN"| Ready["Ready for manual review & commit"]
```

Key handoffs:
- **`scaffolding-init` → `scaffold-update` & `scaffold-doctor`**: `scaffolding-init` creates `.scaffold/manifest.json` with SHA-256 checksums and ownership modes (`managed`, `merge`, `init-only`), which `scaffold-update` uses to merge safely and `scaffold-doctor` uses to detect drift.
- **`workspace-init` ↔ `env-setup` ↔ `scaffold-doctor`**: `workspace-init` verifies git/toolchains/hooks and chains `env-setup` when `.env` or virtualenvs are missing; `scaffold-doctor` reuses `env-setup/scripts/check_env.py` for key-only secret-safe checks.
- **`improvement-plan-with-metrics` → `devils-advocate-spec-implementation` → `review-loop`**: plan measurable work with guardrails, execute strictly to spec with design-fork challenges, then run an adversarial fresh-context review loop across changed or full-repo code before finishing.
- **`sync-skills` → `scaffold-doctor`**: `sync-skills --verify` calls `scaffold-doctor/scripts/doctor_check.py` on every synced destination.

---

## Time & Token Cost Guide

> [!NOTE]
> Numbers below are **rough ballpark ranges** for typical repositories (small to medium projects). Actual time and token usage depend heavily on codebase size, diff size, number of repositories in scope, active model/reasoning tier, test suite runtime, and loop count.

| Skill | Typical Wall-Clock Time | Relative Token Cost | Rough Token Range | Subagents? | Main Cost Driver |
|---|---|---|---|---|---|
| `sync-skills` | 15 sec – 2 min | Very Low | ~1K – 5K | No | Path discovery + dry-run/verify output |
| `scaffold-doctor` | 30 sec – 3 min | Very Low – Low | ~2K – 10K | No | Reading check output & baseline command logs |
| `env-setup` | 1 – 10 min | Low | ~3K – 15K | No | Dependency installs & service checks (mostly wall-clock I/O) |
| `workspace-init` | 1 – 5 min | Low | ~4K – 15K | No | Inspecting configs, hooks, and smoke-test logs |
| `scaffolding-init` | 2 – 10 min | Low – Medium | ~8K – 30K | No | Generating project structure, configs, and smoke tests |
| `scaffold-update` | 2 – 8 min | Low – Medium | ~8K – 25K | No | Reading diffs for `merge` / modified `managed` files |
| `improvement-plan-with-metrics` | 3 – 15 min | Medium | ~15K – 50K | Optional | Profiling/benchmarking evidence and plan writing |
| `devils-advocate-spec-implementation` | 5 – 30+ min | Medium – High | ~25K – 150K+ | Preferred (fresh challenge per fork + final audit) | Spec size, number of non-trivial design forks, test runs |
| `review-loop` | 3 – 45+ min | Medium – Very High | ~20K – 300K+ | Yes (hierarchical per-repo + specialists) | Number of repos, diff/repo size, rounds (1–10), `TIER-HIGH` skeptic passes |

**Ways to keep token cost low:**
- Scope `review-loop` precisely (default change-scoped, or targeted files, ticket IDs, branches, authors, or time windows) rather than `full code` unless you truly need a whole-repo audit.
- Let `review-loop` use progressive reference loading, conditional specialist fan-out, single-repo direct dispatch, and capability-tier routing (`TIER-FAST` for mechanical steps, `TIER-HIGH` reserved for adversarial skeptics, probes, security audits, and full confirmation gates) without ever dropping fresh context.
- Keep `devils-advocate-spec-implementation` scoped to non-trivial decisions—skip the challenge gate for mechanical renames or trivial one-liners.
- Run deterministic helper scripts (`doctor_check.py`, `check_env.py`, `prepare_review_snapshot.py`, `sync_skills.py`) directly rather than asking the agent to manually inspect every file.

---

## Detailed Guide to Each Skill

### `scaffolding-init`
- **What it does:** Bootstraps a new or uninitialized repository with clean layout, git hygiene, baseline tooling, agent customizations, and ownership tracking.
- **How it functions:**
  1. Inspects target directory and gathers stack, package manager, profile (`minimal`, `service`, `library`, `fullstack`), and existing-file policy.
  2. Creates core hygiene files (`.gitignore`, `.editorconfig`, `.gitattributes`, `README.md`, git init if needed).
  3. Sets up idiomatic source/test layout, manifest, `.env.example`, and a passing smoke test.
  4. Creates `.agents/` / `AGENTS.md` project instructions and boundaries.
  5. Writes `.scaffold/manifest.json` with `sha256` checksums and ownership modes (`managed`, `merge`, `init-only`).
  6. Verifies secret ignoring, lint/test baseline, and manifest validity.
- **Bundled files:** `skills/scaffolding-init/references/manifest-schema.md`.
- **Time / tokens:** ~2–10 min, ~8K–30K tokens.
- **Pairs with:** Run `workspace-init` or `env-setup` next; maintain with `scaffold-update` and `scaffold-doctor`.

### `workspace-init`
- **What it does:** Verifies an existing or freshly cloned repo (or worktree) is ready for local development and agentic coding.
- **How it functions:**
  1. Audits git state, branch/worktree layout, and monorepo topology.
  2. Checks pinned runtime/toolchain versions against installed binaries.
  3. Validates agent config files (`.agents/`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/`, `.github/copilot-instructions.md`, `skills.json`, `plugins.json`).
  4. Activates git hooks (`pre-commit`, `husky`, `lefthook`) and notes canonical task runners.
  5. Chains `env-setup` if `.env` or dependencies are missing.
  6. Runs fast non-destructive smoke checks (lockfile check, lint/syntax, quick tests).
- **Bundled files:** `SKILL.md` only.
- **Time / tokens:** ~1–5 min, ~4K–15K tokens.
- **Pairs with:** Usually follows `scaffolding-init` or `git clone`; chains `env-setup` and `scaffold-doctor`.

### `env-setup`
- **What it does:** Provisions isolated runtimes/dependencies and initializes `.env` safely without ever printing or overwriting secrets.
- **How it functions:**
  1. Discovers env templates, dependency manifests, Compose/Docker specs, and system dependencies.
  2. Runs `check_env.py` in audit mode and ensures `.gitignore` ignores `.env` before creating it.
  3. Provisions isolated runtime (`uv`, `venv`, `pnpm`/`npm`, container checks).
  4. Copies `.env.example` → `.env` (or proposes adding missing keys only, never touching existing values).
  5. Re-runs `check_env.py`, verifies imports/entrypoints, and reports backing service health (`UP` / `DOWN` / `NOT CONFIGURED`).
- **Bundled files:** `skills/env-setup/scripts/check_env.py` (stdlib-only, key-names-only).
- **Time / tokens:** ~1–10 min (mostly package downloads), ~3K–15K tokens.
- **Pairs with:** Chained by `workspace-init` and reused by `scaffold-doctor`.

### `scaffold-update`
- **What it does:** Upgrades scaffolded files and agent customization templates without clobbering user modifications.
- **How it functions:**
  1. Loads `.scaffold/manifest.json` (or treats legacy repos as `merge`/`init-only`) and compares on-disk SHA-256 digests.
  2. Produces a dry-run table classifying every candidate as `CREATE`, `UPDATE`, `MERGE`, or `SKIP`.
  3. Shows exact diffs before merging modified `managed` or `merge` files; never overwrites `init-only` files or secrets.
  4. Updates `.scaffold/manifest.json` checksums and template version.
  5. Runs `scaffold-doctor` and project tests to confirm zero regressions.
- **Bundled files:** `SKILL.md` only (references `scaffolding-init/references/manifest-schema.md`).
- **Time / tokens:** ~2–8 min, ~8K–25K tokens.
- **Pairs with:** Uses `scaffolding-init`'s manifest schema and validates with `scaffold-doctor`.

### `scaffold-doctor`
- **What it does:** Read-only diagnostic audit for scaffold drift, broken agent configs/skills, secret/gitignore hygiene, and broken entrypoints.
- **How it functions:**
  1. Runs `doctor_check.py --root .` (and optionally `--skills-dir <dir>`), verifying frontmatter, relative `./` links, JSON validity, manifest drift, tracked secrets, and `.gitignore` coverage.
  2. Checks runtime versions, lockfile sync, `check_env.py` (if `.env.example` exists), and baseline quality commands.
  3. Outputs a structured `[PASS]` / `[WARN]` / `[FAIL]` report.
  4. Remediates **only** with explicit user approval, then re-runs `doctor_check.py`.
- **Bundled files:** `skills/scaffold-doctor/scripts/doctor_check.py` (stdlib-only, read-only).
- **Time / tokens:** ~30 sec–3 min, ~2K–10K tokens.
- **Pairs with:** Reused automatically by `sync-skills --verify`, `scaffold-update`, and post-change health checks.

### `improvement-plan-with-metrics`
- **What it does:** Produces measurable, evidence-backed optimization or refactoring plans instead of vague improvement goals.
- **How it functions:**
  1. Frames system boundary, workload, 1–3 **Primary Metrics**, and 2–4 **Guardrail Metrics**.
  2. Captures reproducible baselines with exact runnable commands (never fabricates numbers—marks unmeasured items explicitly as `UNMEASURED`).
  3. Diagnoses bottlenecks with concrete evidence (profiles, traces, evals, logs).
  4. Defines numeric targets, hard guardrail fail bounds, prioritized initiatives (`Impact × Confidence / Effort`), rollback triggers, and phase gates.
  5. Writes the plan from `references/plan-template.md` and validates completeness.
- **Bundled files:** `skills/improvement-plan-with-metrics/references/plan-template.md`.
- **Time / tokens:** ~3–15 min, ~15K–50K tokens.
- **Pairs with:** Feeds directly into `devils-advocate-spec-implementation` for execution.

### `devils-advocate-spec-implementation`
- **What it does:** Implements an approved spec/plan strictly to contract (`SPEC-REQ-*`) with zero silent drift and adversarial scrutiny at every non-trivial decision.
- **How it functions:**
  1. **Spec Lock:** Assigns stable `SPEC-REQ-*` IDs and flags ambiguities before coding.
  2. **Devil's Advocate Gate:** For every non-trivial choice, sends only `PROPOSAL + SPEC CONTRACT` (no persuasive rationale) to a fresh-context adversarial reviewer (or flags a self-challenged fallback) and logs decisions + rejected alternatives.
  3. **To-Spec Slices:** Implements one vertical requirement at a time with happy-path and boundary tests—no gold-plating.
  4. **Compliance Audit:** Produces a `VERIFIED` Spec Traceability Matrix and runs a final adversarial diff review for spec drift.
- **Bundled files:** `skills/devils-advocate-spec-implementation/references/devils-advocate-prompts.md`.
- **Time / tokens:** ~5–30+ min, ~25K–150K+ tokens (depends on spec size and number of decision forks).
- **Pairs with:** Consumes plans from `improvement-plan-with-metrics` (or PRDs/ADRs); pairs cleanly with `review-loop` afterward.

### `review-loop`
- **What it does:** Runs a bounded (max **10 loops**), adversarial, fresh-context review-and-fix loop across one or more repositories—scoped flexibly by uncommitted/unpushed changes, explicit files/targets, requirements, active chat context, ticket IDs, branches, authors, time windows, commit ranges, or full codebases. **Never commits or pushes.**
- **How it functions:**
  1. **Flexible Scope & Snapshot Prep:** Translates prompt targets/filters into `prepare_review_snapshot.py` (`full-changes`, `scoped`, `delta`, or `full-repo`; stdlib-only, Python 3.8+) to generate isolated per-repo snapshots (`repo_manifest.json`, `repo_file_list.txt`, `status.txt`, `diff.txt` / round-over-round `delta.diff`, raw-byte `eol_bom_report.txt`) with secret redaction, transitive rename taint closure (even under `--target`), diverged `A..B` merge-base handling, clean merge commit diffs, and symlink/junction protection.
  2. **Unified Fresh-Context Review & Parallel Multi-Repo Isolation:** Defaults to **one fresh `TIER-HIGH` unified reviewer per repo/round** (covering adversarial correctness, edge cases, security/hygiene, linked-code breakage, and test gaps in a single pass to avoid 3–4× duplicate context cost). Parallel subagents isolate **2+ repos or distinct objectives**. Separate specialist subagents (`security-auditor`, `test-engineer`, `web-performance-auditor`, `bug-class probe`, `code-simplification`) are **escalation-only**. Author rationale (`CLAIM`) is withheld from reviewers.
  3. **Reconcile & Fix:** Main caller verifies each finding against live files on disk (`CONTRACT_MISREAD` / `ACTIONABLE` / `TRADE_OFF` / `NOISE`) and dispatches separate per-repo fix agents (which never commit, push, or switch branches).
  4. **Delta-First → Full Confirmation Cadence:** Round 1 reviews the full in-scope baseline. Round 2+ checks only files changed since the previous loop **plus** linked callers/configs and adjacent existing code for the same bug class (`baseline_dirty` excludes pre-existing out-of-scope dirty/unpushed files on `delta`-after-`scoped`). When a delta round passes clean, **one fresh full confirmation review** runs before marking `CONFIRMED_CLEAN` (and clean repos exit early in multi-repo runs).
  5. **Max-Loop Final Pass:** If `round` hits `10` without `CONFIRMED_CLEAN`, runs **one final review-only full pass** (no fixes), reports remaining findings, and suggests running `/review-loop` again.
  6. **Hard No-Commit / No-Push Rule & Change Summary:** Always reports a concise **Summary of Changes Made & Why**. **Never** executes `git commit` or `git push` under any condition. If the user explicitly asks to commit, provides **only a suggested commit message**—and **only** when the final verdict is `CONFIRMED_CLEAN`; otherwise reports the final verdict only.
- **Bundled files:** `skills/review-loop/scripts/prepare_review_snapshot.py`, modular references under `skills/review-loop/references/` (`scope-resolution.md`, `model-routing.md`, `prompts.md`, `domain-checklists.md`, `bundled-skills.md`), and self-contained bundled companion skills, reviewer personas, shared checklists, and MIT `LICENSE` under `skills/review-loop/references/bundled/`.
- **Time / tokens:** ~3–45+ min, ~20K–300K+ tokens (typical 2–3 round single-repo scoped review is at the lower end; multi-repo or 8–10 round loops with `TIER-HIGH` reviewers sit at the higher end).
- **Pairs with:** Often follows `devils-advocate-spec-implementation`; complements `scaffold-doctor`. Requires **no external plugins** — all referenced companion skills (`code-review-and-quality`, `doubt-driven-development`, `code-simplification`, `security-and-hardening`, `debugging-and-error-recovery`, `test-driven-development`, `performance-optimization`, `git-workflow-and-versioning` [read-only commit-message/hygiene reference], `devils-advocate-spec-implementation`), personas (`code-reviewer`, `security-auditor`, `test-engineer`, `web-performance-auditor`), and checklists are bundled directly inside `skills/review-loop/references/bundled/`.

### `review-loop-antigravity`
- **What it does:** Antigravity-specific sibling of `review-loop` tailored to Antigravity's built-in subagent personas and current Gemini/Antigravity model snapshot.
- **Key differences from `review-loop`:**
  - **External companion skills** instead of vendored bundles under `references/bundled/`.
  - **Commit/push policy:** Never commits or pushes by default, but allows committing/pushing when the user explicitly requests it **and** the final verdict is `CONFIRMED_CLEAN` (after staging intended non-sensitive files and running a `git diff --staged --name-only` secret check).
  - **Scope modes:** `full-changes` (uncommitted + unpushed) and `full-repo` (does not yet include `review-loop`'s flexible `--mode scoped` filters).
- **Bundled files:** `skills/review-loop-antigravity/scripts/prepare_review_snapshot.py`, `skills/review-loop-antigravity/references/reviewer-prompts.md`, and `skills/review-loop-antigravity/references/model-tiers-and-skills.md`.
- **Pairs with:** Use `review-loop` for the generalized, self-contained, hard no-commit version across any agentic tool; use `review-loop-antigravity` if you specifically want Antigravity-native model routing and optional commit-on-clean behavior.

### `sync-skills`
- **What it does:** Copies skills from this repo (or any `--source` directory) into the global skills directories of installed/selected agentic AI tools without hardcoded tool paths in the script.
- **How it functions:**
  1. The calling agent inspects OS/WSL/environment variables and installed tools, resolves each tool's real global skills path at runtime, and confirms any ambiguous target.
  2. Runs `sync_skills.py --dest "<label>=<path>" --dry-run` to preview without modifying disk.
  3. Runs atomic per-skill replacement (excluding `.git/`, `__pycache__/`, `*.py[cod]`, `.DS_Store`), never touching unrelated skills or plugin directories, and rejects overlapping/symlinked/junctioned destinations.
  4. With `--verify`, runs `scaffold-doctor/scripts/doctor_check.py --skills-dir <dest>` on every synced target.
- **Bundled files:** `skills/sync-skills/scripts/sync_skills.py` (stdlib-only, Python 3.8+, zero hardcoded tool paths).
- **Time / tokens:** ~15 sec–2 min, ~1K–5K tokens.
- **Pairs with:** Installs/updates every skill in this repo and chains `scaffold-doctor` when `--verify` is passed.

---

## Practical End-to-End Workflows

- **New project from scratch:** `scaffolding-init` → `env-setup` → `workspace-init` → `scaffold-doctor`
- **Joining / cloning an existing repo:** `workspace-init` → (chains `env-setup`) → `scaffold-doctor`
- **Upgrading boilerplate across repos:** `scaffold-update` → `scaffold-doctor` → `review-loop`
- **Performance / reliability / quality overhaul:** `improvement-plan-with-metrics` → `devils-advocate-spec-implementation` → `review-loop`
- **Installing or updating these skills across tools:** `sync-skills` (directly from this repo or after pulling updates)

## Safety & Cross-Platform Notes

- **Secrets:** `env-setup` and `check_env.py` report key names only (never values); `prepare_review_snapshot.py` redacts sensitive paths and tracks chained renames transitively; `doctor_check.py` flags tracked sensitive files.
- **Non-destructive defaults:** `sync-skills` leaves unrelated global skills untouched; `scaffold-update` never overwrites user-modified files silently; `review-loop` never commits or pushes under any condition (and `review-loop-antigravity` only commits/pushes if explicitly requested and `CONFIRMED_CLEAN`).
- **Cross-platform:** All bundled Python scripts are stdlib-only and designed for Linux, macOS, and Windows (handling LF/CRLF/BOM checks, `pathlib` paths, and Windows NTFS junctions).

## License

See [LICENSE](./LICENSE).
