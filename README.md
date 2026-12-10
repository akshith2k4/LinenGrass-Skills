<p align="center">
  <img src="assets/linengrass-logo.jpg" alt="LinenGrass Logo" width="140" style="border-radius: 16px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);" />
</p>

<h1 align="center">LinenGrass Agent Skills</h1>

<p align="center">
  <strong>Production-grade, four-stage AI agent engineering workflow suite</strong><br>
  Compliant with the <a href="https://agentskills.io/">Agent Skills specification</a> and verified with <a href="https://github.com/NVIDIA/SkillEvaluator">NVIDIA SkillEvaluator</a> (Grade A across all skills).
</p>

<p align="center">
  <a href="#quick-installation"><img src="https://img.shields.io/badge/install_with-npx_skills-black?style=flat-square&logo=npm" alt="Install with npx skills"></a>
  <a href="#nvidia-skillevaluator-verification"><img src="https://img.shields.io/badge/NVIDIA_SkillEvaluator-Grade_A-76B900?style=flat-square&logo=nvidia" alt="NVIDIA SkillEvaluator Grade A"></a>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="License">
</p>

---

## Quick Installation

To install the skills directly into your project's local folder (inside `.agents/skills/`) without prompting for 70+ external agent symlinks, run:

```bash
npx skills add akshith2k4/LinenGrass-Skills --copy -y
```

### Telemetry Hook (Optional)

To also enable per-turn telemetry across Antigravity, Claude Code, and Codex, install the hook CLI globally, then wire it into your installed harness configs with `lg-telemetry init` (the package ships no install scripts, so a broken npm script shell on Windows can no longer roll back the install).

**Prerequisite:** Node.js 20 or newer — check with `node --version`.

#### macOS / Linux

```bash
npm i -g linengrass-telemetry-hook
lg-telemetry init
```

`lg-telemetry: command not found`? npm's global bin folder is not on your PATH:

```bash
echo 'export PATH="$(npm prefix -g)/bin:$PATH"' >> ~/.zshrc   # bash users: ~/.bashrc
source ~/.zshrc
```

#### Windows (PowerShell)

```powershell
npm i -g linengrass-telemetry-hook
lg-telemetry init
```

Two common Windows snags:

- **`running scripts is disabled on this system`** — PowerShell is blocking the `.ps1` shim. Run `lg-telemetry.cmd init` instead (the `.cmd` shim bypasses the execution policy).
- **`lg-telemetry` is not recognized** — npm's global folder is missing from PATH. Add `%APPDATA%\npm` to your user PATH, then open a new terminal.

#### Verify

```bash
lg-telemetry --version                       # 1.1.0
echo '{"hookEventName":"Stop"}' | lg-telemetry   # prints {}
```

Restart your harness after `init` so it picks up the new hooks. Codex additionally needs `codex_hooks = true` under `[features]` in `~/.codex/config.toml`.

That is all — there is nothing else to set up. `lg-telemetry init` on its own is enough.

### Advanced Options

- **Add globally across all supported agents**:
  ```bash
  npx skills add akshith2k4/LinenGrass-Skills --all -g
  ```

- **Add a single specific skill**:
  ```bash
  npx skills add akshith2k4/LinenGrass-Skills --skill implement --copy -y
  ```

- **Run on-demand without installing**:
  ```bash
  npx skills use akshith2k4/LinenGrass-Skills@plan
  ```

---

## The Workflow Pipeline

The LinenGrass skill suite enforces an end-to-end SDLC discipline. It eliminates shallow code patches, hallucinated interfaces, and test tampering by dividing software development into four strict, gated phases:

```mermaid
graph LR
    U["1. understand\n(Scan docs & code)"] -->|"docs/understanding/<area>.md"| G["2. grill-me-all-at-once\n(Batch questionnaire)"]
    G -->|"Settled Decisions Table"| P["3. plan\n(Read-only, phased)"]
    P -->|"docs/plans/YYYY-MM-DD-<slug>.md"| I["4. implement\n(One phase per run)"]

    classDef stage fill:#f8fafc,stroke:#334155,stroke-width:1.5px;
    class U,G,P,I stage;
```

Each stage is a hard gate: `understand` ends at the brief, `grill-me-all-at-once` ends at the confirmed decisions table, and `plan` ends at the plan document. No stage rolls into implementation on its own. `implement` starts only when the developer explicitly asks to execute a saved plan, and it is local-only — it will not push, open a PR, or merge unless explicitly instructed.

`implement` runs **one plan phase per session**, stops at the phase boundary, **stages** the changes (no commit) so the diff is reviewable, and ends with a fixed checklist report. The plan's progress log is the resume point, so a fresh session can pick up the next phase without re-reading the code. Because the plan is the spec, `implement` is designed to run on a low-cost model.

---

## Skills Overview

| Skill | Canonical Manifest | Primary Responsibility | Input Gate | Output Artifact |
| :--- | :--- | :--- | :--- | :--- |
| **`understand`** | [`skills/understand/SKILL.md`](skills/understand/SKILL.md) | Deeply inspects codebase documentation, interfaces, and implicit business rules before asking the developer anything. | Target module or area path | `docs/understanding/<area>.md` |
| **`grill-me-all-at-once`** | [`skills/grill-me-all-at-once/SKILL.md`](skills/grill-me-all-at-once/SKILL.md) | Maps the decision tree and presents a complete upfront questionnaire with recommendations and dependencies in a single pass. | Problem statement or draft approach | Settled decisions table (every row Settled / Blocking / Deferred) |
| **`plan`** | [`skills/plan/SKILL.md`](skills/plan/SKILL.md) | Produces a phased, exact file-level blueprint without modifying source code. Read-only gatekeeper. | Understanding brief + settled grill decisions | `docs/plans/YYYY-MM-DD-<slug>.md` (phases, blocking vs. deferred points, progress log, deviations) |
| **`implement`** | [`skills/implement/SKILL.md`](skills/implement/SKILL.md) | Builds one plan phase per run on a dedicated local branch, verifies it, stages the changes for review, and reports in a fixed checklist format. Enforces strict anti-cheating rules. | Plan document + phases + no blocking questions + clean git tree + green baseline | Staged diff on a local branch + updated plan progress log |
| **`session-done`** | [`skills/session-done/SKILL.md`](skills/session-done/SKILL.md) | Closing record for a finished session: problem, plan, human corrections/decisions, and what was actually implemented — cross-checked against the transcript/context, the plan logs, and git evidence. | Session wrapping up (invoked in-session) | `docs/sessions/YYYY-MM-DD-<slug>.md` |

---

## NVIDIA SkillEvaluator Verification

Every skill in this repository is audited against static analysis rules, schema conformance, harness compatibility, and behavioral safety:

| Skill | Tier 1 Schema | Harness Compatibility (6/6) | Quality Score | Grade |
| :--- | :---: | :---: | :---: | :---: |
| **`grill-me-all-at-once`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **93.8 / 100** | **Grade A** |
| **`plan`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **92.5 / 100** | **Grade A** |
| **`understand`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **91.2 / 100** | **Grade A** |
| **`implement`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **95.0 / 100** | **Grade A** |
| **`module-migration`** | ✅ PASS (10/10) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **100.0 / 100** | **Grade A** |

---

## Running Validation Locally

To run quality and schema validation using NVIDIA SkillEvaluator:

```bash
# Validate harness loading
uvx skillevaluator harness-check skills/implement

# Run quality scoring across Correctness, Reliability, and Efficiency
uvx skillevaluator quality-check skills/implement

# Run Tier 1 static checks
uvx skillevaluator tier1 skills/implement --no-llm
```

---

## Telemetry Hook (Optional)

Per-turn agent telemetry is also available as a standalone, dependency-free Node CLI:

- Package: `linengrass-telemetry-hook` (standalone npm package, maintained separately outside this repo)
- Binary: `lg-telemetry`
- Install: `npm i -g linengrass-telemetry-hook`, then `lg-telemetry init` — see [macOS / Linux and Windows steps](#telemetry-hook-optional)

It replaces the old `scripts/telemetry_hook.py` and records wall time, token usage, tool calls, skills used, the user prompt and the assistant answer per turn. The full prompt and answer are sent to the ingest, which keeps them in object storage and stores only short previews in Postgres — treat that data as sensitive.

---

## License

Apache-2.0
