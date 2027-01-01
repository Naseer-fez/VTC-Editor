# Engine 2 (Anti-DOM v1.0) — Agent Orchestration Guide (`run_workflow` / `/teamwork`)

Execution-ready multi-agent orchestration blueprint for Antigravity `run_workflow` and `/teamwork` across Phases 1–4 of the deterministic Anti-DOM v1.0 compiler (`D:\CODE\Html\Editor\compiler\`).
All agent names, disjoint file ownerships, IR contracts, diagnostic codes, CLI flags, and verification gates align 100% with `00-MASTER-PLAN.md` through `04-PHASE-VERIFICATION-REGRESSION.md` and `D:\CODE\Html\Editor\schema\compiler-rules.md`.

---

## 1. End-to-End Orchestration Topology & Pre-Flight Checklist

### 1.1 Four-Phase Fan-Out / Fan-In Topology

```mermaid
flowchart TD
    Pre["Pre-Flight: User Sign-Off + Env Check"] --> P1A

    subgraph P1["Phase 1: Preparation (inherit)"]
        P1A["Scaffold-Config-Agent"]
        P1B["Audit-DocSync-Agent"]
        P1C["Core-Contracts-Agent"]
        P1A & P1B & P1C --> P1D["Fixtures-Blueprint-Agent"]
        P1D --> G1{"Phase 1 Exit Gate"}
    end

    G1 -->|Pass| P2A

    subgraph P2["Phase 2: Core Layers L0-L4 (branch/share for A-E; strict isolation for F)"]
        P2A["Track-A-L0-Validator"]
        P2B["Track-B-L1-Positioning"]
        P2C["Track-C-L2-Components"]
        P2D["Track-D-L3-PositionMaker"]
        P2E["Track-E-L4-Proportions"]
        P2F["Track-F-Independent-Tests"]
        P2A & P2B & P2C & P2D & P2E & P2F --> P2G["Track-G-Integration-Review (inherit)"]
        P2G --> G2{"Phase 2 Exit Gate"}
    end

    G2 -->|Pass| P3A

    subgraph P3["Phase 3: Emitter & CLI L5 (inherit)"]
        P3A["Emitter-Core-Agent"]
        P3B["Emitter-Styles-Agent"]
        P3C["Emitter-Reactivity-Agent"]
        P3D["Emitter-CLI-Stub-Agent"]
        P3A & P3B & P3C & P3D --> P3E["Emitter-Test-Review-Agent"]
        P3E --> G3{"Phase 3 Exit Gate"}
    end

    G3 -->|Pass| P4A

    subgraph P4["Phase 4: Verification & Regression (inherit)"]
        P4A["Verify-Yoga-Agent"]
        P4B["Verify-Playwright-Agent"]
        P4C["Verify-Contrast-Agent"]
        P4A & P4B & P4C --> P4D["Verify-Regression-Agent"]
        P4D --> P4E["Release-Gate-Agent (read-only)"]
        P4E --> G4{"Phase 4 Release Gate"}
    end
```

### 1.2 Pre-Flight Checklist (Blocking Before Phase 1 Kickoff)

Do NOT launch Phase 1 agents until every item below is verified:

1. **User Sign-Off on Open Architecture Assumptions (`00-MASTER-PLAN.md` §7)**:
   - [x] **Package Boundary**: **CONFIRMED** — self-contained `D:\CODE\Html\Editor\compiler\package.json` (`"@antidom/compiler"`, `"type": "module"`) rather than a root `D:\CODE\Html\Editor\package.json`.
   - [ ] **`compiler-rules.md` Sync Approval**: **PENDING** — awaiting explicit user approval before surgical sync of `D:\CODE\Html\Editor\schema\compiler-rules.md` in Phase 1 (updating stale notes on `Grid`/`Stack`/`Dynamic`, `Banner` `supportsHugHeight`, `Shape` 6 interaction states, `9` `defaultReturnReference: true` widgets, and `ui.setTheme` / `?__antidom_theme` in §6/§7) while leaving `D:\CODE\Html\Editor\Docs\` untouched.
   - [x] **Framework ESM Import Resolution**: **CONFIRMED** — single-line `export const DEFAULT_FRAMEWORK_IMPORT = '../../Framework/UI.js';` in `compiler\src\layers\l5-emitter\index.js` (relative default when running from `D:\CODE\Html\Editor\`; changeable in one line), overridable via `--framework-import <specifier>`.
   - [x] **Biome Formatting Strategy**: **CONFIRMED** — `D:\CODE\Html\Editor\compiler\biome.json` with `biome format --write` as an optional post-pass (primary `Page.ui.js` emission uses clean structured templates without `astring` or Babel).
   - [x] **Playwright Browser Binary**: **CONFIRMED** — `npx playwright install chromium` (~150 MB) approved for Phase 4 (`[T4.0]`), with `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` supported as an optional override.
   - [x] **`ui.setTheme` / `?__antidom_theme` Hook**: **CONFIRMED** — include `ui.setTheme(themeName)` in `ui.*` and `?__antidom_theme=<themeName>` in gated `--verify-hooks`.
2. **Environment & Source-of-Truth Verification (Windows PowerShell 5.1)**:
   - [ ] Node.js `v24+` available: `node -v` (`v24.12.0` or newer).
   - [ ] Authoritative schemas & examples present: `foreach ($p in @('D:\CODE\Html\Editor\schema\app.schema.json','D:\CODE\Html\Editor\schema\page.schema.json','D:\CODE\Html\Editor\schema\widgets.schema.json','D:\CODE\Html\Editor\widgets.json')) { if (-not (Test-Path $p)) { throw "Missing $p" } }; 'ALL_PRESENT'` returns `ALL_PRESENT`.
   - [ ] `widgets.json` declares `"registryVersion": "2.0.0"` (32 widgets, 16 shapes, 10 strokes, 6 builtins) and examples declare `"schemaVersion": "1.0"`.

### 1.3 Workspace Isolation & Shared-File Collision Rules

| Scope | Recommended `Workspace` Mode | Rationale & Merge Rules |
|---|---|---|
| **Phase 1** (`Scaffold-Config-Agent`, `Audit-DocSync-Agent`, `Core-Contracts-Agent`, `Fixtures-Blueprint-Agent`) | `inherit` | Strictly disjoint files (`package.json`/`biome.json`/`vitest.config.js` vs `schema/compiler-rules.md` vs `src/ir/types.js`/`diagnostics.js`/`utils/*` vs `tests/fixtures/**`). Immediate shared availability for Phase 2. |
| **Phase 2 Tracks A–E** (`Track-A` through `Track-E`) | `branch` or `share` worktree (fallback `inherit` if VCS worktree unavailable) | Isolates parallel layer edits (`src/layers/l0-*.js`..`l4-*.js`) and per-track `vitest` runs without polluting sibling tracks. Orchestrator merges verified diffs back before `Track-G-Integration-Review` runs. |
| **Phase 2 `Track-F-Independent-Tests`** | `branch` (or `inherit` with read ACL policy) | **Strict Isolation Rule**: Must NEVER read `src/layers/l0-*.js` through `l4-*.js` or Track A–E test files. Reads ONLY `schema/compiler-rules.md`, `00-MASTER-PLAN.md` (§4.1–§4.2), `src/ir/types.js`, `src/diagnostics.js`, `widgets.json`, `schema/*.schema.json`, and `tests/fixtures/**`. |
| **Phase 2 `Track-G-Integration-Review`** | `inherit` | Runs AFTER Tracks A–F merge into the working tree; owns `compiler/src/index.js` (L0–L4 wiring) and `tests/integration/pipeline-l0-l4.test.js`. |
| **Phase 3** (`Emitter-*`) | `inherit` | All 5 agents have strictly disjoint paths under `src/layers/l5-emitter/`, `bin/antidom.js`, `src/verify/harness.html`, and `tests/`. **Collision Guard**: Only `Emitter-CLI-Stub-Agent` touches `compiler/src/index.js` (extending L0–L4 exports with `compilePage`/`verifyPage` wiring), and only after Phase 2 Exit Gate locks L0–L4. |
| **Phase 4** (`Verify-*`, `Release-Gate-Agent`) | `inherit` | `Verify-Yoga-Agent`, `Verify-Playwright-Agent`, `Verify-Contrast-Agent` write disjoint `src/verify/*` modules; `Verify-Regression-Agent` runs after fan-in; `Release-Gate-Agent` is strictly read-only. |

### 1.4 `PEERS.md` Tracking Protocol

Maintain `<teamwork_state_dir>/PEERS.md` as the live coordination ledger for every active phase:

- **Required Columns**: `Agent Name` | `Conversation ID` | `Phase` | `Workspace Mode` | `Owned File(s)` | `Status` (`RUNNING` / `BLOCKED` / `DONE` / `REPAIR`) | `Handoff Artifact`.
- **Cross-Boundary Rule**: No agent may ever edit a file outside its `Owned File(s)` entry. If a peer discovers an interface mismatch, it records the blocker in `PEERS.md`, messages the owning peer's `Conversation ID` + Orchestrator via `send_message`, and pauses until the owner updates the contract or file.

### 1.5 Hard Immutability Boundaries (Non-Negotiable Across Phases 1–4)

- **NEVER modify `D:\CODE\Html\Framework\`**: Read-only ground truth across all 4 phases. Any Framework mismatch (e.g., `Stack.js` `pinEdges` object vs array, `Button` `defaultVariant: ""`, `Text` `color` via `fill`, `Card` `safePadding`, 7 widgets lacking `processTypography()`) MUST be handled in the compiler (`l2-components.js` / `l5-emitter/`), never by patching Framework files.
- **NEVER modify `D:\CODE\Html\Editor\Docs\`**: Read-only historical context; `D:\CODE\Html\Editor\schema\` (`*.schema.json`, `compiler-rules.md`) and `widgets.json` override v0.1 prose.
- **Locked Engine 2 v1.0 Invariants**: Zero raw JS in JSON, zero `eval`, zero computer vision (CV), zero `relativeBounds` stored in JSON, zero `innerHTML` in emitted `Page.ui.js`, `Page.logic.js` never overwritten once created, and strict Windows PowerShell 5.1 `;` command chaining (zero double-ampersand or double-pipe POSIX chaining).

---

## 2. Standard Subagent Brief Template

Copy and populate the template below for every subagent spawned via `invoke_subagent`:

```markdown
## Subagent Assignment Brief

- **Agent Name**: `<Exact Agent Name from 00-MASTER-PLAN.md §6>`
- **Phase**: `<Phase 1 | Phase 2 | Phase 3 | Phase 4>`
- **Workspace Mode**: `<inherit | branch | share>`
- **Owned File(s)** *(ONLY files you are permitted to create/modify)*:
  - `D:\CODE\Html\Editor\compiler\<path-1>`
  - `D:\CODE\Html\Editor\compiler\<path-2>`
- **Read-Only Inputs**:
  - `D:\CODE\Html\Editor\schema\compiler-rules.md`
  - `D:\CODE\Html\Editor\schema\app.schema.json`, `page.schema.json`, `widgets.schema.json`
  - `D:\CODE\Html\Editor\widgets.json`
  - `<Additional phase-specific read-only files, e.g., compiler/src/ir/types.js>`
- **Frozen IR / Contract Constraints**:
  - IR types (`compiler/src/ir/types.js`) and diagnostic codes (`compiler/src/diagnostics.js`) are FROZEN; do NOT alter field names, severity, or layer output shapes without Orchestrator halt-and-amend approval.
  - Hard boundaries: NEVER modify `D:\CODE\Html\Framework\` or `D:\CODE\Html\Editor\Docs\`. Never invent Framework APIs, classes, options, or CSS classes.
  - Output determinism & safety: Pure ESM (`"type": "module"`), LF (`\n`) line endings, zero `eval`, zero `innerHTML`, zero CV, strict `ajv` `strict: true` semantics.
- **Exact Tasks**:
  1. `[Task] -> <Agent Name> -> <Owned File(s)> -> <Input/Output> -> Verify: [<PowerShell 5.1 command / assertion>]`
  2. `<...>`
- **PowerShell 5.1 Verification Command** *(use `;` chaining only; never POSIX double-ampersand or double-pipe operators)*:
  ```powershell
  Set-Location D:\CODE\Html\Editor\compiler; <exact verification command>; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
  ```
- **Handoff Artifact**:
  - Return via `send_message` to Orchestrator: (1) touched file list, (2) exact verification command output + pass/fail counts, (3) any cross-boundary blocker or `W_*` observation.
```

### 2.1 Special Addendum: `Track-F-Independent-Tests` (Strict Implementation Isolation)

Append this block verbatim when briefing `Track-F-Independent-Tests` in Phase 2:

```markdown
### STRICT ISOLATION ADDENDUM — `Track-F-Independent-Tests`
- **FORBIDDEN READS**: You are STRICTLY FORBIDDEN from reading, importing, inspecting, or running `grep` against any Track A–E implementation file or unit test:
  - `compiler/src/layers/l0-validator.js`
  - `compiler/src/layers/l1-positioning.js`
  - `compiler/src/layers/l2-components.js`
  - `compiler/src/layers/l3-position-maker.js`
  - `compiler/src/layers/l4-proportions.js`
  - `compiler/tests/unit/l0-validator.test.js` through `l4-proportions.test.js`
- **ALLOWED INPUTS ONLY**: `D:\CODE\Html\Editor\schema\compiler-rules.md`, `00-MASTER-PLAN.md` (§4.1–§4.2), `compiler/src/ir/types.js`, `compiler/src/diagnostics.js`, `D:\CODE\Html\Editor\widgets.json`, `D:\CODE\Html\Editor\schema\*.schema.json`, `D:\CODE\Html\Editor\schema\examples\*.json`, and `compiler/tests/fixtures/**`.
- **PURPOSE**: Write black-box contract assertions in `compiler/tests/unit/ir-contracts-independent.test.js` against the public layer entrypoints (`validateLayer0` in `src/layers/l0-validator.js`, `runPositioning` in `src/layers/l1-positioning.js`, `resolveComponents` in `src/layers/l2-components.js`, `makePositions` in `src/layers/l3-position-maker.js`, `computeProportions` in `src/layers/l4-proportions.js`, and `validateProject` in `src/index.js`, against frozen IR contracts in `src/ir/types.js` and `00-MASTER-PLAN.md` §4.2) so Track A–E bugs cannot be masked by implementation-coupled tests.
```

### 2.2 Special Addendum: `Release-Gate-Agent` (Strictly Read-Only Final Audit)

Append this block verbatim when briefing `Release-Gate-Agent` in Phase 4:

```markdown
### READ-ONLY RELEASE AUDIT ADDENDUM — `Release-Gate-Agent`
- **ZERO WRITES TO SOURCE/TESTS/DOCS**: You MUST NOT edit any `.js`, `.json`, `.html`, or `.md` file in `D:\CODE\Html\Editor\` or `D:\CODE\Html\Framework\`.
- **MANDATORY AUDIT CHECKS**:
  1. Confirm `D:\CODE\Html\Framework\` and `D:\CODE\Html\Editor\Docs\` have zero modifications (via `git status` / timestamps / hash baseline).
  2. Execute `Set-Location D:\CODE\Html\Editor\compiler; npm run check:all` and confirm exit code `0` across all 5 sequential checks (`lint`, `format:check`, `test:unit`, `test:integration`, `test:verify`).
  3. Inspect `verification-report.json` outputs for `page.login.json`, `page.users.json`, and all Phase 4 extended/bug-repro fixtures: verify `schemaVersion === "1.0"`, `passed === true`, and `unexecutedChecks.length === 0`.
  4. Verify determinism (double compile produces byte-identical `Page.ui.js`) and `Page.logic.js` non-overwrite preservation.
  5. Emit explicit `GO` or `NO-GO` decision with failing rule/file citations if `NO-GO`.
```

---

## 3. Retry, Escalation & Repair Routing Rules

### 3.1 Retry Budget & Escalation Policy

| Scope | Max Automated Retries | Trigger Condition | Escalation Target & Action |
|---|---|---|---|
| **Single Agent Task** | `2` retries (`3` total attempts) | Unit test failure, Biome lint/format failure, or syntax error inside agent's owned files | Re-invoke the **same owning agent** with the failing stderr, diagnostic code, and diff context. After 2 failed repairs, mark `BLOCKED` and escalate to Orchestrator / User. |
| **Phase Exit Gate** | `2` repair cycles per gate | Fan-in integration test failure, Track F independent contract mismatch, or CLI exit-code failure | Orchestrator inspects failure root cause, routes a targeted repair brief ONLY to the single responsible owning agent(s) in `00-MASTER-PLAN.md` §6, re-runs fan-in check + gate. If still failing after 2 gate cycles, halt workflow and escalate to User with full diagnostic bundle. |
| **Phase 4 Release Gate** | `2` bug-fix + regression cycles | Playwright `V_*` failure, `yoga-layout` delta mismatch, or `npm run check:all` non-zero exit | Route repair to owning layer/emitter/verifier agent + require `Verify-Regression-Agent` to add a named regression fixture in `tests/verify/bug-repros.test.js` before re-running `Release-Gate-Agent`. |

### 3.2 IR Contract Lock Rule (`src/ir/types.js` + `00-MASTER-PLAN.md` §4.1)

- **Lock Point**: Once Phase 1 Exit Gate passes, `D:\CODE\Html\Editor\compiler\src\ir\types.js` and `D:\CODE\Html\Editor\compiler\src\diagnostics.js` are **FROZEN** for Phases 2, 3, and 4.
- **No Ad-Hoc Mutations**: No Track A–G, Emitter, or Verify agent may add, rename, or remove IR fields (`_l1`, `_l2`, `_l3`, `_l4`, `EmitResult`, `VerificationReport`) or diagnostic codes locally.
- **Halt-and-Amend Procedure** (if a genuine IR gap is uncovered during Phases 2–4):
  1. Immediately **HALT** all parallel agents in the current phase (`manage_subagents` / wait for barrier).
  2. Escalate to the Orchestrator (and User if public CLI/report schema or `compiler-rules.md` changes) with exact justification.
  3. Re-open Phase 1 `Core-Contracts-Agent` to update `src/ir/types.js` and/or `src/diagnostics.js` (and `00-MASTER-PLAN.md` §4.1–§4.2).
  4. Re-run Phase 1 contract tests (`Set-Location D:\CODE\Html\Editor\compiler; npm run test:unit -- tests/unit/contracts-utils.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`) and `Track-F-Independent-Tests` (`Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/ir-contracts-independent.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`) BEFORE resuming downstream tracks.

### 3.3 Strict-Mode Warning Promotion Handling

- **Canonical Strict-Promoted Rules (`00-MASTER-PLAN.md` §4.2)**:
  - `W_HUG_BOUNDS_MISMATCH` (L1)
  - `W_CONTAINMENT_PARENT_OVERFLOW` / `W_CONTAINMENT_CANVAS_OVERFLOW` / `W_CONTAINMENT_DYNAMIC_OVERFLOW` (L1)
  - `W_LAYOUT_MISMATCH` (L1)
  - `W_SIBLING_OVERLAP` (L1)
  - `W_ROW_OVERFLOW` (L4)
- **Diagnostic vs Exit-Code Semantics**:
  - Layers L1–L4 ALWAYS emit the original `W_*` code (`severity: 'warning'`) so `diagnostics.js` retains a single canonical code per condition.
  - The CLI / pipeline (`src/index.js`, `bin/antidom.js`, `src/verify/index.js`) promotes those 5 rule families to exit code `1` **only when `--strict` is set**.
- **Repair Routing**:
  - If a valid non-strict fixture emits a `W_*` diagnostic and fails under `--strict` *unexpectedly*, verify whether the fixture itself violates containment/overflow/hug math (`tests/fixtures/valid/` vs `tests/fixtures/invalid/strict-*.json`) rather than suppressing the warning in L1/L4.
  - If L1/L4 falsely triggers a promoted warning on compliant geometry (e.g., forgetting `safePadding` or breakpoint merged `padding`), route repair to `Track-B-L1-Positioning` or `Track-E-L4-Proportions`.

### 3.4 Cross-Track Interface Boundary Conflict Resolution

1. **Detect**: Agent A reports that Agent B's module exports or produces data violating `src/ir/types.js` or `widgets.json` (e.g., `Track-C-L2-Components` `typographySplit` vs `Emitter-Styles-Agent` CSS fallback selectors, or `Track-D-L3-PositionMaker` `stackLayers` vs `Emitter-Core-Agent` `Stack.js` `pinEdges` object conversion).
2. **Freeze & Log**: Neither agent modifies the other's files. Both log the mismatch in `PEERS.md` and send a message to the Orchestrator citing the exact IR field and `00-MASTER-PLAN.md` section.
3. **Adjudicate**: Orchestrator resolves against precedence order: `ORIGINAL_REQUEST.md` / `schema/*.schema.json` / `widgets.json` / live `Framework/*.js` -> `schema/compiler-rules.md` -> `00-MASTER-PLAN.md` -> `src/ir/types.js`.
4. **Route**: Orchestrator dispatches a single targeted repair brief to the canonical owner from `00-MASTER-PLAN.md` §6, then re-runs the downstream consumer's unit + integration test.

---

## 4. Phase-by-Phase Status Tracking Checklist

Every task below follows `[Task] -> Owner Agent -> Owned File(s) -> Input/Output -> Verify: [exact command/assertion]`.

### Phase 1: Preparation & Contracts

- [ ] [Scaffold ESM package, scripts (`test`, `test:unit`, `test:integration`, `test:verify`, `lint`, `format:check`, `check:all` using Node `child_process` sequential execution), Biome config, and Vitest config] -> `Scaffold-Config-Agent` -> `D:\CODE\Html\Editor\compiler\package.json`, `D:\CODE\Html\Editor\compiler\biome.json`, `D:\CODE\Html\Editor\compiler\vitest.config.js` -> Input: `00-MASTER-PLAN.md` §3; Output: installable ESM compiler package (`ajv`, `ajv-formats`, `vitest`, `@biomejs/biome`; deferred `yoga-layout`, `playwright`) -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm install; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node -e "import('./package.json',{with:{type:'json'}}).then(m=>{const s=m.default.scripts; if(['check:all','lint','format:check'].some(k=>!s[k])) process.exit(1);})"; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npx biome check package.json biome.json vitest.config.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Audit Framework APIs vs `widgets.json` (32 widgets, 16 shapes, 10 strokes, 6 builtins, 9 `defaultReturnReference: true` widgets, `Stack` object `pinEdges`, `Button` `defaultVariant: ""`, `Text` color via `fill`, `Card` `safePadding`, 7 typography-gap widgets) and sync the 4 drift items + `9` ref count + `ui.setTheme`/`?__antidom_theme` in `compiler-rules.md`] -> `Audit-DocSync-Agent` -> `D:\CODE\Html\Editor\schema\compiler-rules.md`, `D:\CODE\Html\Editor\compiler\tests\unit\registry-audit.test.js` -> Input: `D:\CODE\Html\Framework\UI.js`, `D:\CODE\Html\Framework\Components\**`, `D:\CODE\Html\Editor\widgets.json`, `D:\CODE\Html\Editor\schema\widgets.schema.json`; Output: synced `compiler-rules.md` + automated registry-vs-Framework parity test -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/registry-audit.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement frozen IR JSDoc contracts + `deepFreeze`/clone helpers (`ValidatedIR`..`VerificationReport`), canonical diagnostic registry (`E_*`, `W_*`, `V_*` + strict-promoted list), and core utilities (`path.js`, `tokens.js`, `ast-cycles.js`, `codegen-helpers.js`)] -> `Core-Contracts-Agent` -> `D:\CODE\Html\Editor\compiler\src\ir\types.js`, `D:\CODE\Html\Editor\compiler\src\diagnostics.js`, `D:\CODE\Html\Editor\compiler\src\utils\path.js`, `D:\CODE\Html\Editor\compiler\src\utils\tokens.js`, `D:\CODE\Html\Editor\compiler\src\utils\ast-cycles.js`, `D:\CODE\Html\Editor\compiler\src\utils\codegen-helpers.js` -> Input: `00-MASTER-PLAN.md` §4.1–§4.2, `D:\CODE\Html\Editor\schema\compiler-rules.md`; Output: frozen IR types & shared utils -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check src/ir/types.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/diagnostics.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/utils/path.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/utils/tokens.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/utils/ast-cycles.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/utils/codegen-helpers.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Author >= 15 positive and negative fixture pairs (`valid/` covering `login`, `users`, `responsive-layouts`, `grid-stack-loader`, `repeat-computed`, `components`; `invalid/` mapped 1:1 to `E_*` & `W_*` codes) plus contract unit tests for `ir/types.js`, `diagnostics.js`, and `utils/*`] -> `Fixtures-Blueprint-Agent` -> `D:\CODE\Html\Editor\compiler\tests\fixtures\valid\**`, `D:\CODE\Html\Editor\compiler\tests\fixtures\invalid\**`, `D:\CODE\Html\Editor\compiler\tests\unit\contracts-utils.test.js` -> Input: `D:\CODE\Html\Editor\schema\examples\*.json`, `compiler/src/ir/types.js`, `compiler/src/diagnostics.js`, `compiler/src/utils/*`; Output: fixture corpus + passing contract/util unit tests -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/contracts-utils.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Phase 1 Exit Gate: Validate `widgets.json` against `widgets.schema.json`, pass Biome check + all Phase 1 unit tests, freeze `src/ir/types.js` & `src/diagnostics.js`] -> Orchestrator -> Read-only gate over Phase 1 deliverables -> Input: Phase 1 files; Output: `Phase1-Scaffold` tag / IR lock -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`

### Phase 2: Core Layers (`L0`–`L4`)

- [ ] [Implement Layer 0 (`limits.maxFileBytes` pre-parse, Ajv Draft 2020-12 `strict: true`, unique IDs & `_`-prefix guard, widget/variant/children checks, `forbiddenAttributeKeys` & `E_ATTR_RAW_JS_FORBIDDEN`, `$token`/`route`/`safeUrl`/`componentReference` + DFS cycle checks, `states`/`Dynamic`/`form`/scope checks, `emitSignal`+`stateWatchers` combined DFS cycle detection, `a11y` & `signal` warnings)] -> `Track-A-L0-Validator` -> `D:\CODE\Html\Editor\compiler\src\layers\l0-validator.js`, `D:\CODE\Html\Editor\compiler\tests\unit\l0-validator.test.js` -> Input: raw `{ appPath, pagePath, widgetsPath }` + `src/ir/types.js` + `src/diagnostics.js`; Output: frozen `ValidatedIR` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement Layer 1 (derive `relativeBounds` from `bounds` vs `canvas` / parent content box & `Dynamic` parent, per-breakpoint `responsive.<bp>.bounds` vs `breakpoints[bp].canvas`, containment warnings `W_CONTAINMENT_*`, non-`Stack` sibling overlap `W_SIBLING_OVERLAP`, `layout` cross-check `W_LAYOUT_MISMATCH`, `hug` contradiction `W_HUG_BOUNDS_MISMATCH`)] -> `Track-B-L1-Positioning` -> `D:\CODE\Html\Editor\compiler\src\layers\l1-positioning.js`, `D:\CODE\Html\Editor\compiler\tests\unit\l1-positioning.test.js` -> Input: `ValidatedIR`; Output: frozen `PositionedIR` with `node._l1` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l1-positioning.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement Layer 2 (widget/builtin/`componentReference` resolution, `Button` empty variant -> `'rectangle'`, `events` -> `eventsVsActions`, `supportedInteractionStates` 6-state vs CSS/ARIA split, `typography` 3-way split across `Text`, `InteractiveBehaviour`, and 7 non-implementing widgets + inner form selectors, `TEXT_HREF_NON_ANCHOR`, `DEFAULT_FILL_APPLIED`, `W_TABLE_ROW_LENGTH`)] -> `Track-C-L2-Components` -> `D:\CODE\Html\Editor\compiler\src\layers\l2-components.js`, `D:\CODE\Html\Editor\compiler\tests\unit\l2-components.test.js` -> Input: `PositionedIR`; Output: frozen `ResolvedIR` with `node._l2` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement Layer 3 (`Group` -> inferred `Row`/`Column`/`Grid`/`Stack` wrapper preserving `Group.id` as `id` while setting `wrapperId: "_<kind>_<n>"` & `isCompilerWrapper: true`, `shapeSafePadding` subtraction `innerFlowPadding = max(0, specPad - safePad)` + `W_SAFE_PADDING_CLIP`, `Stack` layer metadata, `responsiveLayouts.<bp>` `_bp_*` skeletons)] -> `Track-D-L3-PositionMaker` -> `D:\CODE\Html\Editor\compiler\src\layers\l3-position-maker.js`, `D:\CODE\Html\Editor\compiler\tests\unit\l3-position-maker.test.js` -> Input: `ResolvedIR`; Output: frozen `LayoutIR` with `node._l3` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l3-position-maker.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement Layer 4 (category sizing defaults Root/Containers/Leaves/Fixed, `percent` vs parent content box, `flexShrink` `0`/`1`, `overflow` + `min-width: 0`/`min-height: 0` injection, Tier 1 `responsive.<bp>` shallow merge & `null` constraint clearing, non-wrapping `Row` overflow check `W_ROW_OVERFLOW` across every breakpoint)] -> `Track-E-L4-Proportions` -> `D:\CODE\Html\Editor\compiler\src\layers\l4-proportions.js`, `D:\CODE\Html\Editor\compiler\tests\unit\l4-proportions.test.js` -> Input: `LayoutIR`; Output: frozen `SizedIR` with `node._l4` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l4-proportions.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Author strictly isolated black-box IR contract tests from `compiler-rules.md` + `00-MASTER-PLAN.md` §4.1–§4.2 + `src/ir/types.js` + `tests/fixtures/**` (ZERO reads of Track A–E files)] -> `Track-F-Independent-Tests` -> `D:\CODE\Html\Editor\compiler\tests\unit\ir-contracts-independent.test.js` -> Input: `schema/compiler-rules.md`, `00-MASTER-PLAN.md` §4.1–§4.2, `src/ir/types.js`, `src/diagnostics.js`, `tests/fixtures/**`; Output: independent L0–L4 contract test suite -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/ir-contracts-independent.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Integrate L0–L4 pipeline in `src/index.js`, assert `SizedIR` snapshots on `app.json` + `page.login.json` + `page.users.json` with 0 `E_*` errors, and conduct cross-layer code review] -> `Track-G-Integration-Review` -> `D:\CODE\Html\Editor\compiler\src\index.js`, `D:\CODE\Html\Editor\compiler\tests\integration\pipeline-l0-l4.test.js` -> Input: merged `l0`–`l4` modules + Track F suite; Output: working L0–L4 pipeline + integration suite -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/ir-contracts-independent.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npx vitest run tests/integration/pipeline-l0-l4.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Phase 2 Exit Gate: Merge worktrees (if used), pass Biome check + all L0–L4 unit, Track F independent, and L0–L4 integration tests] -> Orchestrator -> Read-only gate over Phase 2 deliverables -> Input: Phase 2 files; Output: verified `SizedIR` pipeline -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npx vitest run tests/integration/pipeline-l0-l4.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`

### Phase 3: Layer 5 Emitter, Runtime & CLI

- [ ] [Implement Layer 5 orchestrator & widget emitter (`UI.create*` with `reference: false`, `autoAppend: false`, explicit `mountTarget`, native `Row`/`Column`/`Grid`/`Stack`/`Dynamic`/`Loader`, `Banner` `size: "auto"` for `hug`, `Stack` `string[]`->object `pinEdges`, `Button` default `'rectangle'`, `Text` `color`->`fill`, `Card`/`Dialog` `containerMethod`, `data-antidom-id` & `data-compiler-wrapper`, `componentReference` ESM import/props/slots/mount/destroy)] -> `Emitter-Core-Agent` -> `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\index.js`, `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\widget-emitter.js` -> Input: `SizedIR`; Output: deterministic widget instantiation JS + `EmitResult` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check src/layers/l5-emitter/index.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/widget-emitter.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement CSS emitter (`--tok-*` tokens on `:root` & `[data-theme="<name>"]`, typography split + CSS fallback for 7 non-implementing widgets & verified inner form selectors + 4 `InteractiveBehaviour` props, 6 interaction states CSS/ARIA fallbacks, Tier 1 `@media` rules, `prefers-reduced-motion`) and Tier 2 `responsiveLayouts` `window.matchMedia` DOM reparenting runtime] -> `Emitter-Styles-Agent` -> `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\css-emitter.js`, `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\responsive-runtime.js` -> Input: `SizedIR`; Output: deterministic CSS block + `matchMedia` controller JS -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check src/layers/l5-emitter/css-emitter.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/responsive-runtime.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement reactivity runtime (`states`, `stateBindings`, `stateWatchers`, `signals`/`reactions`, `lifecycle`, `eventsVsActions` Option A wrapper, all 22 action types, `delayMs` tracked timers, `dataModel` + XSS-safe `textContent` `$bind`/`$template`/`$computed`, `repeat` + `emptyStateNodeId`, `Table` `dataColumns` 2D projection) and `Page.ui.js` `mountPage` template exposing full `ui.*` API (incl. `ui.setTheme`) + `--verify-hooks` gate] -> `Emitter-Reactivity-Agent` -> `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\reactivity-runtime.js`, `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\ui-runtime-template.js` -> Input: `SizedIR`; Output: deterministic runtime/reactivity code -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check src/layers/l5-emitter/reactivity-runtime.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/ui-runtime-template.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement non-overwriting `Page.logic.js` stub generator (`handlers` + `computed`, logging `W_LOGIC_STUB_SKIPPED` if file exists), CLI (`validate`, `compile`, `verify` with `--strict`, `--out`, `--app`, `--widgets`, `--mode`, `--verify-hooks`, `--framework-import`, `--format`, `--contrast`, `--report`, `--json`, exit codes `0`/`1`/`2`), `src/index.js` L5/CLI wiring, and `src/verify/harness.html`] -> `Emitter-CLI-Stub-Agent` -> `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\logic-stub-generator.js`, `D:\CODE\Html\Editor\compiler\bin\antidom.js`, `D:\CODE\Html\Editor\compiler\src\index.js`, `D:\CODE\Html\Editor\compiler\src\verify\harness.html` -> Input: `SizedIR` + `EmitResult`; Output: working CLI & developer stub generator -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check bin/antidom.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node bin/antidom.js validate ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Write L5 unit tests, end-to-end compile/determinism/non-overwrite/XSS/CLI exit-code integration tests, and golden `Page.ui.js` / `Page.logic.js` snapshots for `login` and `users`] -> `Emitter-Test-Review-Agent` -> `D:\CODE\Html\Editor\compiler\tests\unit\l5-*.test.js`, `D:\CODE\Html\Editor\compiler\tests\integration\compile-e2e.test.js`, `D:\CODE\Html\Editor\compiler\tests\golden\*.snap.js` -> Input: `l5-emitter/*`, `bin/antidom.js`, `schema/examples/*`, `tests/fixtures/**`; Output: L5 unit + integration + golden snapshot suites -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l5-*.test.js tests/integration/compile-e2e.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Phase 3 Exit Gate: Verify `Page.ui.js` parses cleanly (`node --check`), byte-identical double-compile determinism, `Page.logic.js` non-overwrite, XSS safety, and all Phase 1–3 checks] -> Orchestrator -> Read-only gate over Phase 3 deliverables -> Input: Phase 3 files + `schema/examples/*`; Output: verified `compile` & `validate` CLI -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npm run test:integration; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`

### Phase 4: Verification, Regression & Release Gate

- [ ] [Implement `yoga-layout` pre-browser geometry verifier across every breakpoint and container tree, emitting `V_YOGA_DELTA` and unit tests] -> `Verify-Yoga-Agent` -> `D:\CODE\Html\Editor\compiler\src\verify\yoga-verifier.js`, `D:\CODE\Html\Editor\compiler\tests\verify\yoga-verifier.test.js` -> Input: `SizedIR` + `yoga-layout`; Output: structural flexbox delta check -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/verify/yoga-verifier.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement Playwright real-browser verifier (no CV) checking every node across every breakpoint at `breakpoint.canvas`, every `Dynamic` view, and every `repeat` template + `emptyStateNodeId`, plus `verification-report.json` v1.0 schema validator & `src/verify/index.js` orchestrator] -> `Verify-Playwright-Agent` -> `D:\CODE\Html\Editor\compiler\src\verify\playwright-verifier.js`, `D:\CODE\Html\Editor\compiler\src\verify\index.js`, `D:\CODE\Html\Editor\compiler\src\verify\report-schema.js` -> Input: compiled `Page.ui.js` + `harness.html` + `SizedIR`; Output: `VerificationReport` (`verification-report.json` v1.0) -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; node --check src/verify/playwright-verifier.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/verify/index.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/verify/report-schema.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement WCAG contrast ratio auditor (`checkContrast: true` / `--contrast`) emitting `V_CONTRAST_FAIL` diagnostics and unit tests] -> `Verify-Contrast-Agent` -> `D:\CODE\Html\Editor\compiler\src\verify\contrast-auditor.js`, `D:\CODE\Html\Editor\compiler\tests\verify\contrast-auditor.test.js` -> Input: computed foreground/background colors from Playwright DOM; Output: contrast audit results + unit tests -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/verify/contrast-auditor.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Implement browser E2E verification tests (`login`, `users`, `responsive-layouts`, `grid-stack-loader`, `repeat-computed`, `components`), all 9 named historic dry-run bug-repro fixtures (#1 `Group` ID loss, #2 `Banner` `hug` height, #3 `Button` empty variant, #4 `Stack` `pinEdges` array, #5 `Text` color via `typography`, #6 `Card` `safePadding`/setContent, #7 `show`/`hide` vs `stateBindings.visible`, #8 `E_CYCLE_SIGNAL_WATCHER_COMBINED`, #9 `Dialog`/`Nav` typography CSS fallback), and Framework drift check] -> `Verify-Regression-Agent` -> `D:\CODE\Html\Editor\compiler\tests\verify\browser-e2e.test.js`, `D:\CODE\Html\Editor\compiler\tests\verify\bug-repros.test.js`, `D:\CODE\Html\Editor\compiler\tests\verify\drift-check.test.js` -> Input: `src/verify/*`, `D:\CODE\Html\Framework\UI.js`, `D:\CODE\Html\Editor\widgets.json`; Output: full Phase 4 verification & regression suite -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run test:verify; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`
- [ ] [Phase 4 Release Gate: Read-only audit confirming `D:\CODE\Html\Framework\` and `D:\CODE\Html\Editor\Docs\` untouched, `npm run check:all` exits `0`, `verification-report.json` v1.0 passes with `unexecutedChecks: []`, and `antidom verify` exits `0` on `login` and `users`] -> `Release-Gate-Agent` -> Read-only audit across `D:\CODE\Html\Editor\compiler\` -> Input: entire compiled & verified repo; Output: signed-off `verification-report.json` + GO/NO-GO release verdict -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run check:all; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node bin/antidom.js verify ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json --mode both --contrast --strict --report .\login-report.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node bin/antidom.js verify ..\schema\examples\page.users.json --app ..\schema\examples\app.json --widgets ..\widgets.json --mode both --contrast --strict --report .\users-report.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node -e "import('node:fs').then(fs=>{for(const f of ['./login-report.json','./users-report.json']){const r=JSON.parse(fs.readFileSync(f,'utf8'));if([r.schemaVersion==='1.0',r.passed,r.errors.length===0,r.unexecutedChecks.length===0].includes(false))throw 'Gate failed: '+f;}})"; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`

---

## 5. `run_workflow` Python Pseudocode Skeleton

The Python pseudocode below encodes the exact phase barriers, parallel fan-outs, strict isolation constraints, IR lock escalation, retry/repair routing, and PowerShell 5.1 verification commands for an Antigravity `run_workflow` controller.

```python
from __future__ import annotations
from dataclasses import dataclass, field
from typing import Callable, Literal
import subprocess

EDITOR_ROOT = r"D:\CODE\Html\Editor"
COMPILER_DIR = r"D:\CODE\Html\Editor\compiler"
FRAMEWORK_DIR = r"D:\CODE\Html\Framework"
DOCS_DIR = r"D:\CODE\Html\Editor\Docs"

MAX_RETRIES = 2
STRICT_PROMOTED_WARNINGS = frozenset({
    "W_HUG_BOUNDS_MISMATCH",
    "W_ROW_OVERFLOW",
    "W_CONTAINMENT_PARENT_OVERFLOW",
    "W_CONTAINMENT_CANVAS_OVERFLOW",
    "W_CONTAINMENT_DYNAMIC_OVERFLOW",
    "W_LAYOUT_MISMATCH",
    "W_SIBLING_OVERLAP",
})


@dataclass(frozen=True)
class AgentSpec:
    name: str
    phase: int
    workspace: Literal["inherit", "branch", "share"]
    owned_files: tuple[str, ...]
    read_only_inputs: tuple[str, ...]
    tasks: tuple[str, ...]
    verify_cmd: str
    handoff_artifact: str
    addendum: str = ""


@dataclass
class GateResult:
    passed: bool
    exit_code: int
    stdout: str
    stderr: str
    failing_agent: str | None = None
    ir_contract_breach: bool = False


def run_ps(command: str, cwd: str = COMPILER_DIR) -> tuple[int, str, str]:
    """Execute a Windows PowerShell 5.1 command using ';' chaining with ErrorActionPreference='Stop'."""
    if "&" * 2 in command or "|" * 2 in command:
        raise ValueError(f"Forbidden POSIX chaining operator in PowerShell 5.1 command: {command}")
    full_command = f"$ErrorActionPreference = 'Stop'; {command}"
    proc = subprocess.run(
        ["powershell", "-NoProfile", "-ExecutionPolicy", "Bypass", "-Command", full_command],
        cwd=cwd,
        capture_output=True,
        text=True,
    )
    return proc.returncode, proc.stdout, proc.stderr


def assert_immutable_boundaries() -> None:
    """Hard boundary check: Framework/ and Docs/ must never be modified."""
    for protected_dir in (FRAMEWORK_DIR, DOCS_DIR):
        code, out, _ = run_ps(f"git status --porcelain -- '{protected_dir}'", cwd=EDITOR_ROOT)
        if code == 0 and out.strip():
            raise RuntimeError(f"HARD BOUNDARY VIOLATION: protected path modified: {protected_dir}\n{out}")


def build_brief(spec: AgentSpec, repair_context: str = "") -> str:
    fence = "`" * 3
    owned = "\n".join(f"  - `{p}`" for p in spec.owned_files)
    inputs = "\n".join(f"  - `{p}`" for p in spec.read_only_inputs)
    tasks = "\n".join(f"  {i + 1}. {t}" for i, t in enumerate(spec.tasks))
    repair_block = f"\n- **Repair Context**:\n{fence}\n{repair_context}\n{fence}\n" if repair_context else ""
    return f"""## Subagent Assignment Brief
- **Agent Name**: `{spec.name}`
- **Phase**: `Phase {spec.phase}`
- **Workspace Mode**: `{spec.workspace}`
- **Owned File(s)**:
{owned}
- **Read-Only Inputs**:
{inputs}
- **Frozen IR / Contract Constraints**:
  - `compiler/src/ir/types.js` and `compiler/src/diagnostics.js` are frozen after Phase 1.
  - NEVER modify `{FRAMEWORK_DIR}` or `{DOCS_DIR}`.
  - Pure Node.js ESM; zero `eval`, zero `innerHTML`, zero CV; PowerShell 5.1 `;` commands only.
- **Exact Tasks**:
{tasks}
- **PowerShell 5.1 Verification Command**:
{fence}powershell
Set-Location {COMPILER_DIR}; {spec.verify_cmd}; if ($LASTEXITCODE -ne 0) {{ exit $LASTEXITCODE }}
{fence}
- **Handoff Artifact**: `{spec.handoff_artifact}`{repair_block}
{spec.addendum}
"""


def invoke_agent_with_retry(spec: AgentSpec, invoke_fn: Callable[[AgentSpec, str], dict]) -> dict:
    """Invoke a single subagent and retry up to MAX_RETRIES times on verify failure."""
    repair_context = ""
    for attempt in range(1, MAX_RETRIES + 2):
        brief = build_brief(spec, repair_context=repair_context)
        result = invoke_fn(spec, brief)
        assert_immutable_boundaries()
        code, out, err = run_ps(spec.verify_cmd)
        if code == 0:
            return result
        repair_context = f"Attempt {attempt} failed (exit {code}).\nSTDOUT:\n{out}\nSTDERR:\n{err}"
    raise RuntimeError(f"Agent `{spec.name}` exhausted {MAX_RETRIES} retries.\n{repair_context}")


def fan_out_parallel(specs: list[AgentSpec], invoke_fn: Callable[[AgentSpec, str], dict]) -> dict[str, dict]:
    """Dispatch independent agents in parallel and wait at the fan-in barrier."""
    # In Antigravity /teamwork, launch via invoke_subagent(...) for each spec, then await all messages.
    results: dict[str, dict] = {}
    for spec in specs:
        results[spec.name] = invoke_agent_with_retry(spec, invoke_fn)
    return results


def escalate_ir_lock(reason: str, contracts_agent: AgentSpec, track_f_agent: AgentSpec, invoke_fn) -> None:
    """Halt downstream work, amend frozen IR + 00-MASTER-PLAN.md §4.1, and re-verify Phase 1 + Track F contracts."""
    print(f"[IR LOCK ESCALATION] Halting downstream tracks: {reason}")
    invoke_agent_with_retry(contracts_agent, invoke_fn)
    code, out, err = run_ps("npx vitest run tests/unit/contracts-utils.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }")
    if code != 0:
        raise RuntimeError(f"IR lock re-verification failed on contracts-utils:\n{out}\n{err}")
    invoke_agent_with_retry(track_f_agent, invoke_fn)


def run_gate(gate_name: str, verify_cmd: str, infer_owner_fn: Callable[[str, str], str | None]) -> GateResult:
    assert_immutable_boundaries()
    code, out, err = run_ps(verify_cmd)
    if code == 0:
        return GateResult(passed=True, exit_code=0, stdout=out, stderr=err)
    failing_agent = infer_owner_fn(out, err)
    ir_breach = "ir/types.js" in err or "IR_CONTRACT_MISMATCH" in out
    return GateResult(
        passed=False,
        exit_code=code,
        stdout=out,
        stderr=err,
        failing_agent=failing_agent,
        ir_contract_breach=ir_breach,
    )


def retry_with_repair(
    gate_name: str,
    verify_cmd: str,
    agent_map: dict[str, AgentSpec],
    infer_owner_fn: Callable[[str, str], str | None],
    invoke_fn: Callable[[AgentSpec, str], dict],
    contracts_agent: AgentSpec | None = None,
    track_f_agent: AgentSpec | None = None,
) -> GateResult:
    """Run phase gate; on failure route targeted repair to owning agent (max MAX_RETRIES cycles)."""
    for cycle in range(1, MAX_RETRIES + 2):
        gate = run_gate(gate_name, verify_cmd, infer_owner_fn)
        if gate.passed:
            print(f"[GATE PASS] {gate_name} (cycle {cycle})")
            return gate
        if gate.ir_contract_breach and contracts_agent and track_f_agent:
            escalate_ir_lock(gate.stderr, contracts_agent, track_f_agent, invoke_fn)
            continue
        if cycle > MAX_RETRIES or not gate.failing_agent or gate.failing_agent not in agent_map:
            raise RuntimeError(f"[GATE FAIL] {gate_name} could not auto-repair:\n{gate.stdout}\n{gate.stderr}")
        owner = agent_map[gate.failing_agent]
        print(f"[GATE REPAIR] {gate_name} -> routing cycle {cycle} to `{owner.name}`")
        repair_brief = build_brief(owner, repair_context=f"{gate.stdout}\n{gate.stderr}")
        invoke_fn(owner, repair_brief)
    raise RuntimeError(f"[GATE FAIL] {gate_name} exhausted retries.")


def run_phase_1(invoke_fn) -> tuple[dict[str, AgentSpec], AgentSpec]:
    scaffold = AgentSpec(
        name="Scaffold-Config-Agent",
        phase=1,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\package.json",
            f"{COMPILER_DIR}\\biome.json",
            f"{COMPILER_DIR}\\vitest.config.js",
        ),
        read_only_inputs=(r"D:\CODE\Html\Editor\compiler-plan\01-PHASE-PREPARATION.md",),
        tasks=("Create ESM package.json with canonical scripts (check:all using Node sequential execSync), biome.json, vitest.config.js; install ajv, ajv-formats, vitest, @biomejs/biome.",),
        verify_cmd="npm install; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; npx biome check package.json biome.json vitest.config.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }",
        handoff_artifact="Phase1-Package-Scaffold",
    )
    audit_sync = AgentSpec(
        name="Audit-DocSync-Agent",
        phase=1,
        workspace="inherit",
        owned_files=(
            rf"{EDITOR_ROOT}\schema\compiler-rules.md",
            f"{COMPILER_DIR}\\tests\\unit\\registry-audit.test.js",
        ),
        read_only_inputs=(rf"{FRAMEWORK_DIR}\UI.js", rf"{EDITOR_ROOT}\widgets.json", rf"{EDITOR_ROOT}\schema\widgets.schema.json"),
        tasks=("Sync 4 drift items + 9 defaultReturnReference count + ui.setTheme/?__antidom_theme in compiler-rules.md; write Framework-vs-widgets.json audit test.",),
        verify_cmd="npx vitest run tests/unit/registry-audit.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }",
        handoff_artifact="Synced-Compiler-Rules",
    )
    contracts = AgentSpec(
        name="Core-Contracts-Agent",
        phase=1,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\src\\ir\\types.js",
            f"{COMPILER_DIR}\\src\\diagnostics.js",
            f"{COMPILER_DIR}\\src\\utils\\path.js",
            f"{COMPILER_DIR}\\src\\utils\\tokens.js",
            f"{COMPILER_DIR}\\src\\utils\\ast-cycles.js",
            f"{COMPILER_DIR}\\src\\utils\\codegen-helpers.js",
        ),
        read_only_inputs=(rf"{EDITOR_ROOT}\schema\compiler-rules.md", rf"{EDITOR_ROOT}\schema\page.schema.json", rf"{EDITOR_ROOT}\schema\app.schema.json"),
        tasks=("Author frozen JSDoc IR contracts + deepFreeze, canonical diagnostics registry, and path/tokens/ast-cycles/codegen-helpers utils.",),
        verify_cmd=(
            "node --check src/ir/types.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node --check src/diagnostics.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node --check src/utils/path.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node --check src/utils/tokens.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node --check src/utils/ast-cycles.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node --check src/utils/codegen-helpers.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        handoff_artifact="Frozen-IR-Contracts",
    )
    fixtures = AgentSpec(
        name="Fixtures-Blueprint-Agent",
        phase=1,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\tests\\fixtures\\valid\\**",
            f"{COMPILER_DIR}\\tests\\fixtures\\invalid\\**",
            f"{COMPILER_DIR}\\tests\\unit\\contracts-utils.test.js",
        ),
        read_only_inputs=(f"{COMPILER_DIR}\\src\\ir\\types.js", f"{COMPILER_DIR}\\src\\diagnostics.js", rf"{EDITOR_ROOT}\schema\examples\*.json"),
        tasks=("Create >= 15 positive/negative fixture pairs and contract/util unit tests.",),
        verify_cmd="npx vitest run tests/unit/contracts-utils.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }",
        handoff_artifact="Phase1-Fixtures-Corpus",
    )

    fan_out_parallel([scaffold, audit_sync, contracts], invoke_fn)
    invoke_agent_with_retry(fixtures, invoke_fn)

    phase1_map = {a.name: a for a in (scaffold, audit_sync, contracts, fixtures)}
    retry_with_repair(
        gate_name="Phase-1-Exit-Gate",
        verify_cmd=(
            "npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        agent_map=phase1_map,
        infer_owner_fn=lambda o, e: "Audit-DocSync-Agent" if "registry-audit" in o else "Core-Contracts-Agent",
        invoke_fn=invoke_fn,
    )
    return phase1_map, contracts


def run_phase_2(invoke_fn, contracts_agent: AgentSpec) -> AgentSpec:
    track_f_addendum = (
        "STRICT ISOLATION: NEVER read src/layers/l0-*.js..l4-*.js or tests/unit/l0-*.js..l4-*.js. "
        "Read ONLY schema/compiler-rules.md, 00-MASTER-PLAN.md §4.1-§4.2, src/ir/types.js, src/diagnostics.js, widgets.json, schema/*.json, tests/fixtures/**."
    )
    tracks = [
        AgentSpec("Track-A-L0-Validator", 2, "branch", (f"{COMPILER_DIR}\\src\\layers\\l0-validator.js", f"{COMPILER_DIR}\\tests\\unit\\l0-validator.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js", f"{COMPILER_DIR}\\src\\diagnostics.js"), ("Implement L0 schema & semantic validator + DFS cycle detection.",), "npx vitest run tests/unit/l0-validator.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L0-ValidatedIR"),
        AgentSpec("Track-B-L1-Positioning", 2, "branch", (f"{COMPILER_DIR}\\src\\layers\\l1-positioning.js", f"{COMPILER_DIR}\\tests\\unit\\l1-positioning.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js",), ("Implement L1 derived relativeBounds, containment, overlap, layout, hug checks.",), "npx vitest run tests/unit/l1-positioning.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L1-PositionedIR"),
        AgentSpec("Track-C-L2-Components", 2, "branch", (f"{COMPILER_DIR}\\src\\layers\\l2-components.js", f"{COMPILER_DIR}\\tests\\unit\\l2-components.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js", rf"{EDITOR_ROOT}\widgets.json"), ("Implement L2 widget/componentRef resolution, Button default, 6-state & 3-way typography split.",), "npx vitest run tests/unit/l2-components.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L2-ResolvedIR"),
        AgentSpec("Track-D-L3-PositionMaker", 2, "branch", (f"{COMPILER_DIR}\\src\\layers\\l3-position-maker.js", f"{COMPILER_DIR}\\tests\\unit\\l3-position-maker.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js", rf"{EDITOR_ROOT}\widgets.json"), ("Implement L3 Group->Row/Column/Grid/Stack lowering preserving Group.id + safePadding math.",), "npx vitest run tests/unit/l3-position-maker.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L3-LayoutIR"),
        AgentSpec("Track-E-L4-Proportions", 2, "branch", (f"{COMPILER_DIR}\\src\\layers\\l4-proportions.js", f"{COMPILER_DIR}\\tests\\unit\\l4-proportions.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js",), ("Implement L4 sizing defaults, responsive merge, flexShrink/min-zero, Row overflow check.",), "npx vitest run tests/unit/l4-proportions.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L4-SizedIR"),
        AgentSpec("Track-F-Independent-Tests", 2, "branch", (f"{COMPILER_DIR}\\tests\\unit\\ir-contracts-independent.test.js",), (rf"{EDITOR_ROOT}\schema\compiler-rules.md", r"D:\CODE\Html\Editor\compiler-plan\00-MASTER-PLAN.md", f"{COMPILER_DIR}\\src\\ir\\types.js", f"{COMPILER_DIR}\\tests\\fixtures\\**"), ("Author black-box contract tests against validateLayer0, runPositioning, resolveComponents, makePositions, computeProportions, and validateProject without reading Track A-E code.",), "npx vitest run tests/unit/ir-contracts-independent.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "Track-F-Contract-Suite", addendum=track_f_addendum),
    ]
    fan_out_parallel(tracks, invoke_fn)

    track_g = AgentSpec(
        name="Track-G-Integration-Review",
        phase=2,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\src\\index.js",
            f"{COMPILER_DIR}\\tests\\integration\\pipeline-l0-l4.test.js",
        ),
        read_only_inputs=(f"{COMPILER_DIR}\\src\\layers\\l*.js", rf"{EDITOR_ROOT}\schema\examples\*.json"),
        tasks=("Wire L0-L4 in src/index.js; verify SizedIR on app.json + page.login.json + page.users.json with 0 E_* errors.",),
        verify_cmd=(
            "npx vitest run tests/unit/ir-contracts-independent.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npx vitest run tests/integration/pipeline-l0-l4.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        handoff_artifact="Frozen-L0-L4-Pipeline",
    )
    invoke_agent_with_retry(track_g, invoke_fn)

    phase2_map = {a.name: a for a in (*tracks, track_g)}
    retry_with_repair(
        gate_name="Phase-2-Exit-Gate",
        verify_cmd=(
            "npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npx vitest run tests/integration/pipeline-l0-l4.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        agent_map=phase2_map,
        infer_owner_fn=lambda o, e: "Track-A-L0-Validator" if "l0-validator" in o else "Track-G-Integration-Review",
        invoke_fn=invoke_fn,
        contracts_agent=contracts_agent,
        track_f_agent=tracks[-1],
    )
    return tracks[-1]


def run_phase_3(invoke_fn, contracts_agent: AgentSpec, track_f_agent: AgentSpec) -> None:
    emitters = [
        AgentSpec("Emitter-Core-Agent", 3, "inherit", (f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\index.js", f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\widget-emitter.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js", rf"{FRAMEWORK_DIR}\UI.js"), ("Emit Page.ui.js UI.create* calls (reference:false, autoAppend:false, Banner auto, Stack pinEdges, componentReference).",), "node --check src/layers/l5-emitter/index.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/widget-emitter.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L5-Widget-Emitter"),
        AgentSpec("Emitter-Styles-Agent", 3, "inherit", (f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\css-emitter.js", f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\responsive-runtime.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js",), ("Emit --tok-* tokens, themes, 7-widget & form-control CSS typography fallback, 6 interaction states, Tier 1 @media & Tier 2 matchMedia.",), "node --check src/layers/l5-emitter/css-emitter.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/responsive-runtime.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L5-Styles-Responsive"),
        AgentSpec("Emitter-Reactivity-Agent", 3, "inherit", (f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\reactivity-runtime.js", f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\ui-runtime-template.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js",), ("Emit Tier 1-3 reactivity, signals/watchers, XSS-safe $bind/$template/$computed, repeat, Table projection, ui.* API & --verify-hooks.",), "node --check src/layers/l5-emitter/reactivity-runtime.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/layers/l5-emitter/ui-runtime-template.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "L5-Reactivity-Runtime"),
        AgentSpec("Emitter-CLI-Stub-Agent", 3, "inherit", (f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\logic-stub-generator.js", f"{COMPILER_DIR}\\bin\\antidom.js", f"{COMPILER_DIR}\\src\\index.js", f"{COMPILER_DIR}\\src\\verify\\harness.html"), (f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\index.js",), ("Implement non-overwriting Page.logic.js stubber, CLI validate/compile/verify (exit codes 0/1/2), src/index.js L5 wiring, harness.html.",), "node --check bin/antidom.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node bin/antidom.js validate ..\\schema\\examples\\page.login.json --app ..\\schema\\examples\\app.json --widgets ..\\widgets.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "CLI-And-Stubs"),
    ]
    fan_out_parallel(emitters, invoke_fn)

    test_review = AgentSpec(
        name="Emitter-Test-Review-Agent",
        phase=3,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\tests\\unit\\l5-*.test.js",
            f"{COMPILER_DIR}\\tests\\integration\\compile-e2e.test.js",
            f"{COMPILER_DIR}\\tests\\golden\\*.snap.js",
        ),
        read_only_inputs=(f"{COMPILER_DIR}\\src\\layers\\l5-emitter\\*.js", f"{COMPILER_DIR}\\bin\\antidom.js"),
        tasks=("Write L5 unit tests, byte-identical determinism/non-overwrite/XSS/CLI integration tests, and golden snapshots.",),
        verify_cmd="npx vitest run tests/unit/l5-*.test.js tests/integration/compile-e2e.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }",
        handoff_artifact="Phase3-Golden-And-E2E-Tests",
    )
    invoke_agent_with_retry(test_review, invoke_fn)

    phase3_map = {a.name: a for a in (*emitters, test_review)}
    retry_with_repair(
        gate_name="Phase-3-Exit-Gate",
        verify_cmd=(
            "npm run lint; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run format:check; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run test:unit; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "npm run test:integration; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        agent_map=phase3_map,
        infer_owner_fn=lambda o, e: "Emitter-CLI-Stub-Agent" if "antidom.js" in o else "Emitter-Core-Agent",
        invoke_fn=invoke_fn,
        contracts_agent=contracts_agent,
        track_f_agent=track_f_agent,
    )


def run_phase_4(invoke_fn, contracts_agent: AgentSpec, track_f_agent: AgentSpec) -> None:
    # Ensure Phase 4 deps (declared in Phase 1 package.json) are installed and approved Chromium binary (~150 MB) is present.
    code, out, err = run_ps(
        "npm install; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
        "npx playwright install chromium; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
    )
    if code != 0:
        raise RuntimeError(f"Phase 4 prerequisite install failed:\n{out}\n{err}")

    verifiers = [
        AgentSpec("Verify-Yoga-Agent", 4, "inherit", (f"{COMPILER_DIR}\\src\\verify\\yoga-verifier.js", f"{COMPILER_DIR}\\tests\\verify\\yoga-verifier.test.js"), (f"{COMPILER_DIR}\\src\\ir\\types.js",), ("Implement pre-browser yoga-layout verifier + unit tests.",), "npx vitest run tests/verify/yoga-verifier.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "Yoga-Verifier"),
        AgentSpec("Verify-Playwright-Agent", 4, "inherit", (f"{COMPILER_DIR}\\src\\verify\\playwright-verifier.js", f"{COMPILER_DIR}\\src\\verify\\index.js", f"{COMPILER_DIR}\\src\\verify\\report-schema.js"), (f"{COMPILER_DIR}\\src\\verify\\harness.html",), ("Implement Playwright verifier (all bps, Dynamic views, repeat+empty) & verification-report.json v1.0.",), "node --check src/verify/playwright-verifier.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/verify/index.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check src/verify/report-schema.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "Playwright-Verifier"),
        AgentSpec("Verify-Contrast-Agent", 4, "inherit", (f"{COMPILER_DIR}\\src\\verify\\contrast-auditor.js", f"{COMPILER_DIR}\\tests\\verify\\contrast-auditor.test.js"), (f"{COMPILER_DIR}\\src\\diagnostics.js",), ("Implement WCAG contrast auditor & unit tests.",), "npx vitest run tests/verify/contrast-auditor.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }", "Contrast-Auditor"),
    ]
    fan_out_parallel(verifiers, invoke_fn)

    regression = AgentSpec(
        name="Verify-Regression-Agent",
        phase=4,
        workspace="inherit",
        owned_files=(
            f"{COMPILER_DIR}\\tests\\verify\\browser-e2e.test.js",
            f"{COMPILER_DIR}\\tests\\verify\\bug-repros.test.js",
            f"{COMPILER_DIR}\\tests\\verify\\drift-check.test.js",
        ),
        read_only_inputs=(f"{COMPILER_DIR}\\src\\verify\\*.js", rf"{FRAMEWORK_DIR}\UI.js", rf"{EDITOR_ROOT}\widgets.json"),
        tasks=("Write browser E2E suite, all 9 named historic dry-run bug-repro tests, and Framework drift check.",),
        verify_cmd="npm run test:verify; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }",
        handoff_artifact="Phase4-Regression-Suite",
    )
    invoke_agent_with_retry(regression, invoke_fn)

    release_gate = AgentSpec(
        name="Release-Gate-Agent",
        phase=4,
        workspace="inherit",
        owned_files=(),
        read_only_inputs=(f"{COMPILER_DIR}\\**", f"{FRAMEWORK_DIR}\\**", f"{DOCS_DIR}\\**"),
        tasks=("Read-only final audit: run npm run check:all, run antidom verify on login & users (--mode both --contrast --strict --report), verify unexecutedChecks: [] and Framework/Docs cleanliness.",),
        verify_cmd=(
            "npm run check:all; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node bin/antidom.js verify ..\\schema\\examples\\page.login.json --app ..\\schema\\examples\\app.json --widgets ..\\widgets.json --mode both --contrast --strict --report .\\login-report.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node bin/antidom.js verify ..\\schema\\examples\\page.users.json --app ..\\schema\\examples\\app.json --widgets ..\\widgets.json --mode both --contrast --strict --report .\\users-report.json; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; "
            "node -e \"import('node:fs').then(fs=>{for(const f of ['./login-report.json','./users-report.json']){const r=JSON.parse(fs.readFileSync(f,'utf8'));if([r.schemaVersion==='1.0',r.passed,r.errors.length===0,r.unexecutedChecks.length===0].includes(false))throw 'Gate failed: '+f;}})\"; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"
        ),
        handoff_artifact="Release-SignOff-Report",
        addendum="STRICT READ-ONLY: Do NOT modify any file. Emit GO or NO-GO verdict only.",
    )
    invoke_agent_with_retry(release_gate, invoke_fn)

    phase4_map = {a.name: a for a in (*verifiers, regression, release_gate)}
    retry_with_repair(
        gate_name="Phase-4-Release-Gate",
        verify_cmd=release_gate.verify_cmd,
        agent_map=phase4_map,
        infer_owner_fn=lambda o, e: "Verify-Playwright-Agent" if "playwright" in o.lower() else "Verify-Regression-Agent",
        invoke_fn=invoke_fn,
        contracts_agent=contracts_agent,
        track_f_agent=track_f_agent,
    )


def run_workflow(invoke_fn: Callable[[AgentSpec, str], dict]) -> None:
    """Top-level Antigravity /teamwork workflow entrypoint for Engine 2 Phases 1-4."""
    assert_immutable_boundaries()
    _, contracts_agent = run_phase_1(invoke_fn)
    track_f_agent = run_phase_2(invoke_fn, contracts_agent)
    run_phase_3(invoke_fn, contracts_agent, track_f_agent)
    run_phase_4(invoke_fn, contracts_agent, track_f_agent)
    print("Engine 2 v1.0 multi-agent workflow completed: ALL 4 PHASES PASSED.")
```
