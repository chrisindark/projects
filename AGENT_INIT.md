# Universal Agentic Repository Bootstrapper (`AGENT_INIT.md`)

> **How to use this file:**
> 1. Place this file in the root of any new or existing repository (Python, TypeScript/JavaScript, Go, Rust).
> 2. Send the following prompt to any coding agent (Antigravity, Claude Code, Codex, OpenCode, Cursor, Aider):
>    ```text
>    Read AGENT_INIT.md and bootstrap this repository for fast, token-efficient agentic development following the Canonical Repository Recipe.
>    ```

---

## 🎯 Objective

Establish the **Canonical Repository Recipe** across this repository — the exact standardized layout proven on production-grade systems (`echo-gate` and `chain-mcp`).

This recipe ensures:
1. **Identical Documentation Taxonomy**: Predictable paths across any project or language.
2. **Token Overhead Slashed by 70–90%**: 3-tier progressive disclosure instead of monolithic prompt dumps.
3. **Zero Doc Drift**: Machine-verifiable capability registry (`docs/capability-evidence.json`) validated by an automated check script.
4. **Anti-Hallucination Guardrails**: Clear non-negotiable invariants, active priority queue, and a dedicated `docs/limitations.md`.

---

## 🏗️ The Canonical Repository Recipe (Exact Layout)

Every bootstrapped project must follow this structure:

```
<repo-root>/
├── AGENTS.md                  # Tier 0: Lean Cockpit (< 75 lines, ~500 tokens). Always in context.
├── PRIORITIES.md              # Active P0/P1/P2 task queue. Separated from historical roadmaps.
├── CHANGELOG.md               # Active recent releases only.
├── CHANGELOG.archive.md       # Historical releases older than 2-3 versions.
├── README.md                  # Project overview, core capabilities, quickstart.
├── CLAUDE.md                  # Symlink or single line: @AGENTS.md
├── .cursorrules               # Single line: # See AGENTS.md for primary coding invariants and skills
├── ARCHITECTURE.md            # Symlink <-> docs/ARCHITECTURE.md
├── CONFIGURATION.md           # Symlink <-> docs/CONFIGURATION.md
├── API_REFERENCE.md           # Symlink <-> docs/API_REFERENCE.md
├── ROADMAP.md                 # Symlink <-> docs/ROADMAP.md
├── .agents/
│   └── skills/                # Tier 1: On-demand task recipes (50-100 lines each).
│       ├── test-and-verify/
│       │   └── SKILL.md
│       ├── <core-workflow-1>/
│       │   └── SKILL.md
│       └── <core-workflow-2>/
│           └── SKILL.md
├── docs/                      # Tier 2: Deep reference modularized into topic files.
│   ├── README.md              # Documentation sitemap and navigation index.
│   ├── ARCHITECTURE.md        # Components, request lifecycle, data flow.
│   ├── API_REFERENCE.md       # Public API contracts or modular package/route index.
│   ├── CONFIGURATION.md       # Environment variables, config schemas, defaults.
│   ├── DEVELOPMENT.md         # Setup, dev commands, conventions, test scripts.
│   ├── ROADMAP.md             # Historical delivery log and long-term vision.
│   ├── limitations.md         # Catalog of deliberate boundaries, deferred features, and known gaps.
│   ├── capability-evidence.json # Canonical truth registry (claims -> test needles/source exports).
│   └── adr/                   # Numbered Architecture Decision Records.
│       ├── README.md          # ADR index table.
│       ├── 0001-*.md
│       └── 0002-*.md
└── scripts/
    └── check-doc-capabilities.* # Automated script verifying capability-evidence.json against code.
```

---

## 📋 Execution Protocol for the Agent

When instructed to bootstrap a repository, execute these **6 phases**:

### Phase 1: Repository & Stack Discovery
Inspect the project root to detect the language, package manager, and testing frameworks:
- **Python**: Detect `pyproject.toml`, `requirements.txt`, `poetry.lock`, or `uv.lock`. Identify test runner (`pytest`, `unittest`) and linter (`ruff`).
- **TypeScript / Node**: Detect `package.json`, `pnpm-workspace.yaml`, `tsconfig.json`. Identify test runner (`vitest`, `jest`) and linters (`eslint`, `prettier`).
- **Go**: Detect `go.mod`. Identify test runner (`go test ./...`) and linters (`golangci-lint`).
- **Rust**: Detect `Cargo.toml`. Identify runner (`cargo test`) and linters (`cargo clippy`).

Audit existing files:
- Identify "Context Monsters" (> 20 KB files, sprawling changelogs, monolithic API docs).
- Locate existing core capabilities described in `README.md`.

---

### Phase 2: Create Lean `AGENTS.md` (< 75 lines)
Generate a root `AGENTS.md` strictly under 75 lines following this template:

```markdown
# Instructions for Coding Agents

## Non-Negotiable Invariants
1. **Verification Before Completion**: Never declare a task complete without executing and reporting actual test results.
2. **Strict Scope Control**: Implement one bounded priority item at a time from `PRIORITIES.md`. Do not batch unrequested changes.
3. **Security Invariants**: Never embed secrets or credentials in source or artifacts. Respect authorization and trust boundaries.
4. **Known Gaps (Do Not Fix Silently)**: Check `docs/limitations.md` before modifying edge cases or architectural boundaries.

## Progressive Disclosure & Skills
Do NOT load entire documentation files into context upfront. Activate the skill matching your current task:
- `test-and-verify`: Executing test suites and quality gates (`.agents/skills/test-and-verify/SKILL.md`)
- `<feature-skill-1>`: [Description] (`.agents/skills/<feature-skill-1>/SKILL.md`)
- `<feature-skill-2>`: [Description] (`.agents/skills/<feature-skill-2>/SKILL.md`)

## Quick Architecture & Layout Index
- Entry Point: `<main-entry-file>`
- Core Logic: `<core-module-dir>`
- Active Backlog: `PRIORITIES.md`
- Documentation Index: `docs/README.md`
- Limitations & Gaps: `docs/limitations.md`
- Decision Records: `docs/adr/` (read only the relevant ADR by number)

## Verification Cheatsheet
- Fast Lint/Check: `<command>`
- Unit Tests: `<command>`
- Doc Truth Check: `<command-to-run-doc-check>`
- Full Quality Gate: `<command>`
```

---

### Phase 3: Create Active `PRIORITIES.md` & Archive Changelog
1. **`PRIORITIES.md`**:
   - Create `PRIORITIES.md` at root with Project Status, Baseline Command, and tables/lists for **P0 (Blockers)**, **P1 (Credibility/Correctness)**, **P2 (Hardening)**, and **Deferred**.
   - If migrating an existing project, extract active tasks from `README.md` or `ROADMAP.md` into `PRIORITIES.md`, leaving historical records in `docs/ROADMAP.md`.
2. **Changelog Optimization**:
   - If `CHANGELOG.md` > 15 KB, archive entries older than the last 2-3 releases into `CHANGELOG.archive.md`.
   - Add a reference link to `CHANGELOG.archive.md` at the bottom of `CHANGELOG.md`.

---

### Phase 4: Scaffold Core Progressive Disclosure Skills (`.agents/skills/`)
Generate 3 to 5 task skills under `.agents/skills/<skill-name>/SKILL.md`:
1. `test-and-verify`: Exact commands for unit tests, linting, and quality verification.
2. `<primary-domain-workflow>`: Adding a route, tool, handler, or service.
3. `release-or-migration`: Version bump / changeset SOP or database migration SOP.

Each skill must include:
- `When to Use` (clear activation trigger)
- `Where Things Live` (exact file paths)
- `Step-by-Step SOP`
- `Invariants & Traps` (anti-patterns to avoid)
- `Exact Verification Commands`

---

### Phase 5: Build Canonical `docs/` Matrix & Symmetry Symlinks
1. Ensure `docs/` contains:
   - `docs/README.md`: Sitemap table linking all documentation.
   - `docs/ARCHITECTURE.md`: High-level components, lifecycle, and data flow.
   - `docs/API_REFERENCE.md`: Public API/tool contracts (or index to package API docs).
   - `docs/CONFIGURATION.md`: Environment variables and settings.
   - `docs/DEVELOPMENT.md`: Setup, dev commands, conventions.
   - `docs/ROADMAP.md`: Historical landed records and long-term plans.
   - `docs/limitations.md`: Catalog of intentional boundaries, deferred features, and known gaps.
   - `docs/adr/README.md` + initial records (`0001-*.md`).
2. **Symmetry Symlinks**:
   - Ensure `ARCHITECTURE.md`, `CONFIGURATION.md`, `API_REFERENCE.md`, and `ROADMAP.md` exist at **both** root and inside `docs/` using relative symlinks (e.g. `ln -sf docs/ARCHITECTURE.md ARCHITECTURE.md` or vice versa).

---

### Phase 6: Machine-Verifiable Doc Truth Check (`capability-evidence.json`)
1. Create `docs/capability-evidence.json` registering the project's core capabilities:
   ```json
   {
     "$schema": "https://json-schema.org/draft-07/schema#",
     "capabilities": [
       {
         "id": "<capability-id>",
         "readmeCapability": "<Exact bullet in README.md>",
         "doc": "README.md",
         "claim": "<Substring in doc>",
         "source": "<source-file-path>",
         "export": "<exported-function-or-class>",
         "test": "<test-file-path>",
         "testNeedle": "<substring-in-test-file>"
       }
     ]
   }
   ```
2. Create `scripts/check-doc-capabilities.*` (`.py` for Python, `.mjs` for JS/TS, `.go` for Go) that parses `docs/capability-evidence.json` and asserts:
   - Every claim substring exists in the referenced doc.
   - Every exported symbol exists in the referenced source file.
   - Every test needle exists in the referenced test file.
3. Wire the check script into the project's test runner or `package.json` (`pnpm docs:check` / `poetry run python scripts/check_doc_capabilities.py`).

---

## 🛡️ Verification Gate
Before finishing, the agent must:
1. Verify `AGENTS.md` is strictly under 75 lines.
2. Run the newly created doc check script and confirm exit code 0.
3. Run the project's unit test command to confirm no regressions.
4. Verify multi-agent aliases (`CLAUDE.md`, `.cursorrules`).
