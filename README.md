<p align="center">
  <img src="assets/linengrass-logo.jpg" alt="LinenGrass Logo" width="140" style="border-radius: 16px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);" />
</p>

<h1 align="center">LinenGrass Agent Skills</h1>

<p align="center">
  <strong>Production-grade, three-stage AI agent engineering workflow suite</strong><br>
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

The LinenGrass skill suite enforces an end-to-end SDLC discipline. It eliminates shallow code patches, hallucinated interfaces, and test tampering by dividing software development into three strict, gated phases (`understand → plan → implement`), with `entity-domain-design` invoked as a sub-skill inside `plan` for backend domain modeling:

```mermaid
graph LR
    U["1. understand\n(Business discovery &\nPM flow alignment)"] -->|"docs/understanding/<area>.md\n(Final Flow + Business Decisions)"| P["2. plan\n(Technical audit, reuse,\ndomain modeling & phased plan)"]
    P -->|"docs/plans/YYYY-MM-DD-<slug>.md"| I["3. implement\n(One phase per run)"]

    classDef stage fill:#f8fafc,stroke:#334155,stroke-width:1.5px;
    class U,P,I stage;
```

Each stage is a hard gate: `understand` ends at the business understanding brief, confirmed Final User Flow, and Business Decisions Table; `plan` performs all technical discovery, reuse audit, technical questions, and major-change approvals (invoking `entity-domain-design` as its domain-modeling sub-skill when needed) and ends at the plan document. No stage rolls into implementation on its own. `implement` starts only when the developer explicitly asks to execute a saved plan, and it is local-only — it will not push, open a PR, or merge unless explicitly instructed.

### Backend → Frontend Handoff (backend-driven features)

When backend work has frontend/UI impact, the backend flow ends with `frontend-handoff`:

```mermaid
graph LR
    U["understand"] --> P["plan"] --> I["implement"] --> VB["verify-backend"]
    VB --> FH["frontend-handoff\n(self-contained handoff document)"]
    FH -->|"docs/handoffs/<area>-frontend.md\n(manual paste into frontend repo)"| US["understand-frontend\n(Mode A: small grill only)"]
    US --> PU["plan-ui\n(mock HTML + UI plan)"] --> I2["implement"] --> VF["verify-frontend"]

    classDef stage fill:#f8fafc,stroke:#334155,stroke-width:1.5px;
    class U,P,I,VB,FH,US,PU,I2,VF stage;
```

`frontend-handoff` runs in the backend repo after `verify-backend` (or after `plan` as a clearly marked draft when requested). It compiles one self-contained `docs/handoffs/<area>-frontend.md` containing the business context/decisions, roles & permissions, statuses/enums, existing-module impact, error shapes, and every frontend-consumable API endpoint with request/response bodies and examples. The developer copies that document manually into the frontend repo, then runs:

1. `understand-frontend` — **Mode A (small grill):** asks only frontend/UI questions on top of the handoff; never re-asks backend-settled business flow or API shapes → `docs/understanding/<area>-ui.md`
2. `plan-ui` — reads the handoff as the authoritative API contract; produces mock HTML + UI plan
3. `implement` (one phase per run)
4. `verify-frontend` (live browser verification)

For the Android React Native app the same handoff feeds the mobile track instead: `understand-mobile` (Mode A small grill) → `plan-mobile-ui` (phone-frame mockup + mobile UI plan) → `implement` → `verify-mobile`.

> **Interactive walkthrough:** open [`guide/mobile-track.html`](guide/mobile-track.html) for a stage-by-stage tour of the Android/React Native track using one concrete feature.
>
> **Valyx onboarding walkthrough:** open [`guide/valyx-call-first-flow.html`](guide/valyx-call-first-flow.html) for a visual, six-step tour of call-first collections in Valyx using the -3 Linen Delivery Count Dispute sample case.
>
> **T3 Code walkthrough:** open [`guide/t3-code-explainer.html`](guide/t3-code-explainer.html) for a technical architecture and remote-workflow explainer of T3 Code.

### Frontend Track (FLASH web first — standalone / frontend-only tasks)

A matching frontend track runs on top of the shared `implement`, `code-review`, and `session-done` skills:

```mermaid
graph LR
    UF["understand-frontend\n(PM/UX discovery\nusers, roles, pipelines, flows)"] -->|"docs/understanding/<area>-ui.md\n(Final Flow + UX Decisions)"| PU["plan-ui\n(browser-observed flow,\nUI/state reuse gate, design)"]
    PU -->|"docs/plans/YYYY-MM-DD-<slug>.md"| I["implement\n(one phase per run)"]
    I --> CR["code-review"]
    CR --> VF["verify-frontend\n(live browser verification)"]

    classDef stage fill:#f8fafc,stroke:#334155,stroke-width:1.5px;
    class UF,PU,I,CR,VF stage;
```

In **Mode B (standalone / frontend-only)**, `understand-frontend` is strictly business/UX-only and traces every relevant user-facing pipeline and sub-pipeline just like `understand`. In **Mode A (backend handoff)**, it reads `docs/handoffs/<area>-frontend.md` as authoritative and runs only the small frontend grill (screen roles/visibility, screens/entry/navigation, UI states/copy, existing-module UI changes, mockup-first review). `plan-ui` opens the running UI in a browser first, completes the mandatory **UI Reuse & State Gate** (component/design-token/state/service reuse), proposes the per-screen UI and design, and writes the same phased, resumable plan contract. `verify-frontend` verifies the result live in a browser with screenshot, console, and network evidence and a capped fix-and-reverify loop.

### Mobile Track (Android / React Native — Linengrass Customer App)

A parallel mobile track runs on the same shared `implement`, `code-review`, and `session-done` skills, with Android-specific discovery, planning, and verification:

```mermaid
graph LR
    UM["understand-mobile\n(PM/UX discovery +\ndevice/permission states)"] -->|"docs/understanding/<area>-mobile.md\n(Final Flow + Mobile UX Decisions)"| PMU["plan-mobile-ui\n(ADB-observed flow,\nmobile reuse & state gate, design)"]
    PMU -->|"docs/mockups/<slug>.html\n+ docs/plans/YYYY-MM-DD-<slug>.md"| I["implement\n(one phase per run)"]
    I --> CR["code-review"]
    CR --> VM["verify-mobile\n(live Android ADB verification)"]

    classDef stage fill:#f8fafc,stroke:#334155,stroke-width:1.5px;
    class UM,PMU,I,CR,VM stage;
```

- **`understand-mobile`** — business/UX-only discovery for Android (Expo/React Native): users, roles, device and operating context (phone ownership, network, camera/media permissions), pipelines/sub-pipelines, Android-visible states (permission denied, offline, hardware back, restart), existing-module impact, and mockup-first decision. Mode A is the small grill on top of a pasted `frontend-handoff` document.
- **`plan-mobile-ui`** — opens the running app on an Android emulator/device via `adb` (screenshots, `uiautomator` dump, logcat, Metro logs), completes the mandatory **Mobile UI Reuse & State Gate** across theme/Paper components, shared and feature components, routes/navigation, hooks, API modules, repositories, and Zustand/AsyncStorage state, proposes the per-screen design with a phone-frame HTML mockup (Phase 0 when mockup-first), asks technical/design questions upfront, and writes a phased plan with an Android verification matrix. Read-only on source.
- **`verify-mobile`** — exercises the change live on an emulator or physical device with `adb` screenshot, UI hierarchy, logcat, and Metro evidence; verifies roles, validation, loading/empty/error/offline states, runtime permission grant/deny recovery, hardware back, accessibility smoke checks, and device settings restore; runs a capped 3-attempt fix-and-reverify loop. Expo web preview and unit tests never count as Android proof.
- **Guidelines & references:** `skills/plan-mobile-ui/references/` holds the mobile engineering guidelines (`linengrass-mobile-engineering-guidelines.md`), reuse gate, design checklist, plan template, and self-review gate; `skills/verify-mobile/references/android-verification-toolkit.md` holds the ADB command cheat sheet.

`implement` runs **one plan phase per session**, stops at the phase boundary, **stages** the changes (no commit) so the diff is reviewable, and ends with a fixed checklist report. The plan's progress log is the resume point, so a fresh session can pick up the next phase without re-reading the code. Because the plan is the spec, `implement` is designed to run on a low-cost model.

---

## Skills Overview

| Skill | Canonical Manifest | Primary Responsibility | Input Gate | Output Artifact |
| :--- | :--- | :--- | :--- | :--- |
| **`understand`** | [`skills/understand/SKILL.md`](skills/understand/SKILL.md) | Business-only discovery: reads docs and code for business context, existing pipelines/sub-pipelines, and implicit business rules, then acts as a product manager to draft the end-to-end User/Operational Flow, ask all business questions upfront in one pass, and confirm the final flow and Business Decisions Table. No technical analysis. | Target module or business problem | `docs/understanding/<area>.md` (business vocabulary, current/final flow, Business Decisions Table) |
| **`understand-frontend`** | [`skills/understand-frontend/SKILL.md`](skills/understand-frontend/SKILL.md) | PM/UX-style frontend discovery with two modes: **Mode B (standalone)** — full user/role/pipeline discovery, current/Final User Flow, physical/commercial handoffs, user-visible state/copy expectations, all business/UX questions upfront; **Mode A (backend handoff / small grill)** — reads pasted `docs/handoffs/<area>-frontend.md` as authoritative and asks only frontend-only decisions (screen roles/visibility, screens/entry/navigation, UI states/copy, existing-module UI changes, mockup-first review), never re-asking backend-settled flow/API decisions. Strictly non-technical. | Target frontend area or product problem (Mode B), or pasted `docs/handoffs/<area>-frontend.md` (Mode A) | `docs/understanding/<area>-ui.md` (users/roles, pipelines, final flow, UX decisions table; Mode A records handoff reference + small-grill decisions) |
| **`understand-mobile`** | [`skills/understand-mobile/SKILL.md`](skills/understand-mobile/SKILL.md) | PM/UX-style Android mobile discovery with two modes: **Mode B (standalone)** — full user/role/device-context discovery, pipelines, current/Final User Flow, Android-visible states (runtime permissions, offline, hardware back, restart), physical/commercial handoffs, all business/UX questions upfront; **Mode A (handoff / small grill)** — reads pasted `docs/handoffs/<area>-frontend.md` as authoritative and asks only mobile/UI decisions (screen placement, UI states/copy, existing-module mobile changes, mockup-first review), never re-asking backend-settled flow/API decisions. Strictly non-technical. | Target mobile area or product problem (Mode B), or pasted `docs/handoffs/<area>-frontend.md` (Mode A) | `docs/understanding/<area>-mobile.md` (device context, users/roles, pipelines, final flow, mobile UX decisions table; Mode A records handoff reference + small-grill decisions) |
| **`plan`** | [`skills/plan/SKILL.md`](skills/plan/SKILL.md) | Builder/engineer stage: performs all technical discovery, maps every affected module/layer (mandatory Module & Layer Impact Map), checks reusability via the Reality & Reuse Gate (4-layer inspection + 3-pattern small-change test), asks all technical questions upfront, escalates major changes for explicit developer approval, invokes `entity-domain-design` as its domain-modeling sub-skill when needed (passing `linengrass-ai-domain-context.md`), and produces a phased exact file-level blueprint without modifying source code. Read-only gatekeeper. | Understanding brief + confirmed Final User Flow + Business Decisions Table | `docs/plans/YYYY-MM-DD-<slug>.md` (confirmed flow summary, decisions, module impact map, reuse proof, phases, blocking vs. deferred points, progress log, deviations) |
| **`plan-ui`** | [`skills/plan-ui/SKILL.md`](skills/plan-ui/SKILL.md) | Frontend builder/designer stage: opens the running UI in a browser to observe the real flow, audits code/design-system/component/state reuse via the mandatory UI Reuse & State Gate (with `ui-reuse-and-state-gate.md`), proposes per-screen UI & design (layout, components, tokens, states, a11y, responsive), asks all technical/design questions upfront, gets major-change approvals, and produces a phased frontend plan with an enumerated browser verification matrix. When `docs/handoffs/<area>-frontend.md` is present it is the authoritative API/business contract (no invented endpoints; mock fallback needs explicit approval). Also enforces existing-module impact alignment and mockup-first/Phase 0 review. Read-only on source. | Confirmed `docs/understanding/<area>-ui.md` + running app/browser tool (+ `docs/handoffs/<area>-frontend.md` for backend-driven features) | `docs/plans/YYYY-MM-DD-<slug>.md` (design spec, screen & route impact map, UI/state reuse proof, phases, browser matrix, progress log, deviations) |
| **`plan-mobile-ui`** | [`skills/plan-mobile-ui/SKILL.md`](skills/plan-mobile-ui/SKILL.md) | Mobile builder/designer stage for Android React Native (Expo): observes the running app on an emulator/device via `adb` (screenshots, `uiautomator` dump, logcat, Metro logs), completes the mandatory Mobile UI Reuse & State Gate (theme/Paper components, shared/feature components, expo-router navigation, hooks, API modules, repositories, Zustand/AsyncStorage state), proposes per-screen mobile UI/design (layout, bottom sheets, states including offline and OS permission denied, device behavior, accessibility), gets mockup-first/Phase 0 approval and major-change sign-off, and writes a phased plan with an enumerated Android verification matrix. Reads `docs/handoffs/<area>-frontend.md` as the authoritative API contract when present. Read-only on source. | Confirmed `docs/understanding/<area>-mobile.md` + reachable Android emulator/device and running dev build (+ `docs/handoffs/<area>-frontend.md` for backend-driven features) | `docs/mockups/<slug>.html` (when mockup-first) + `docs/plans/YYYY-MM-DD-<slug>.md` (design spec, screen & route impact map, UI/state reuse proof, phases, Android verification matrix, progress log, deviations) |
| **`entity-domain-design`** *(sub-skill of `plan`)* | [`skills/entity-domain-design/SKILL.md`](skills/entity-domain-design/SKILL.md) | Domain-modeling sub-skill invoked by `plan` for backend changes touching entities, lifecycles, relationships, or domain boundaries. Consumes the Linengrass AI Domain & Codebase Context (`linengrass-ai-domain-context.md`), classifies concepts, models ownership/lifecycles, and completes the mandatory Reality & Reuse Gate plus AI Domain Context Check including the per-new-entity approval table. | `plan` technical audit + business brief + AI domain context | Approved domain model + completed Reality & Reuse Gate & AI Domain Context Check inside `plan` |
| **`implement`** | [`skills/implement/SKILL.md`](skills/implement/SKILL.md) | Builds one plan phase per run on a dedicated local branch, verifies it, stages the changes for review, and reports in a fixed checklist format. Enforces strict anti-cheating rules. | Plan document + phases + no blocking questions + clean git tree + green baseline | Staged diff on a local branch + updated plan progress log |
| **`frontend-handoff`** | [`skills/frontend-handoff/SKILL.md`](skills/frontend-handoff/SKILL.md) | Backend → frontend handoff compiler: run in the backend repo after `understand` → `plan` → `implement` → `verify-backend` when the change has frontend/UI impact (or after `plan` as a marked draft when requested). Compiles one self-contained document: business context & decisions, roles/permissions, statuses/enums, business rules, existing-module impact, and every frontend-consumable API endpoint with request/response structures, errors and examples. Read-only on source. | Backend understanding brief + plan + implemented/verified endpoint evidence (or explicit early-draft request) | `docs/handoffs/<area>-frontend.md` (template: `skills/frontend-handoff/references/frontend-handoff-template.md`) — manually pasted into the frontend repo for the web track (`understand-frontend` small grill → `plan-ui` mock HTML + UI plan) or the mobile track (`understand-mobile` small grill → `plan-mobile-ui` phone-frame mockup + mobile UI plan) |
| **`verify-frontend`** | [`skills/verify-frontend/SKILL.md`](skills/verify-frontend/SKILL.md) | Live browser verification of frontend UI changes using a connected browser automation tool/MCP against the running app (zero secret exposure). Verifies roles, validation, loading/empty/error states, responsive behavior, console/network errors, captures screenshots as evidence, and runs a capped 3-attempt fix-and-reverify loop. | Frontend change set + plan/browser matrix + running app & browser tool | Verification results table with evidence + in-scope fixes |
| **`verify-mobile`** | [`skills/verify-mobile/SKILL.md`](skills/verify-mobile/SKILL.md) | Live Android verification of React Native (Expo) UI changes using a connected emulator or physical device via `adb` (or Android MCP) against the running dev build and Metro (zero secret exposure). Verifies roles, validation, loading/empty/error/offline states, runtime permission grant/deny recovery, hardware back, accessibility/label smoke checks, device settings restore, and logcat/Metro cleanliness; captures screenshots and UI hierarchy as evidence and runs a capped 3-attempt fix-and-reverify loop. Expo web preview and unit tests never count as Android proof. | Mobile change set + plan/Android matrix + reachable emulator/device & app/Metro session | Verification results table with evidence + in-scope fixes |
| **`session-done`** | [`skills/session-done/SKILL.md`](skills/session-done/SKILL.md) | Closing record for a finished session: problem, plan, human corrections/decisions, and what was actually implemented — cross-checked against the transcript/context, the plan logs, and git evidence. | Session wrapping up (invoked in-session) | `docs/sessions/YYYY-MM-DD-<slug>.md` |

---

## NVIDIA SkillEvaluator Verification

Every skill in this repository is audited against static analysis rules, schema conformance, harness compatibility, and behavioral safety:

| Skill | Tier 1 Schema | Harness Compatibility (6/6) | Quality Score | Grade |
| :--- | :---: | :---: | :---: | :---: |
| **`plan`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **92.5 / 100** | **Grade A** |
| **`understand`** | ✅ PASS (8/8) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **91.2 / 100** | **Grade A** |
| **`understand-frontend`** | ✅ PASS (9/9) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **97.8 / 100** | **Grade A** |
| **`plan-ui`** | ✅ PASS (9/9) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **97.8 / 100** | **Grade A** |
| **`verify-frontend`** | ✅ PASS (9/9) | ✅ Claude Code, Codex, Copilot CLI, Hermes, OpenClaw, OpenCode | **100.0 / 100** | **Grade A** |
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
