# Engine 2 Compiler — Master Plan (`00-MASTER-PLAN.md`)

Execution-ready master architecture, frozen inter-layer IR contracts, phase gates, agent ownership, and pre-Phase-1 risk/sign-off ledger for **Engine 2** (deterministic Anti-DOM v1.0 compiler for `D:\CODE\Html\Editor\`).

**Plan Suite Index:**
- `00-MASTER-PLAN.md` (this document) — End-to-end architecture, IR contracts, phase gates, agent roster, risks & sign-offs
- `01-PHASE-PREPARATION.md` — Phase 1: Framework audit, `compiler-rules.md` sync, `compiler\` scaffold, shared contracts, fixture corpus
- `02-PHASE-CORE-LAYERS.md` — Phase 2: Layers 0–4 parallel/staged implementation, Track F independent tests, Track G integration
- `03-PHASE-EMITTER.md` — Phase 3: Layer 5 `Page.ui.js` / `Page.logic.js` codegen, tokens/responsive/reactivity runtime, CLI
- `04-PHASE-VERIFICATION-REGRESSION.md` — Phase 4: `yoga-layout` + Playwright verification, contrast audit, bug repros, release gate
- `05-AGENT-ORCHESTRATION-GUIDE.md` — Antigravity `run_workflow` / `/teamwork` orchestration blueprint & Python pseudocode

---

## 1. Architecture & Pipeline Diagram

```mermaid
flowchart TD
    subgraph P1["Phase 1: Preparation (Staged Parallel -> Gate 1)"]
        P1A["Scaffold-Config-Agent<br/>package.json, biome.json, vitest.config.js"]
        P1B["Audit-DocSync-Agent<br/>schema/compiler-rules.md sync + registry-audit.test.js"]
        P1C["Core-Contracts-Agent<br/>ir/types.js, diagnostics.js, utils/*"]
        P1D["Fixtures-Blueprint-Agent<br/>valid/** & invalid/** fixtures + contracts-utils.test.js"]
        G1{{"Phase 1 Gate<br/>widgets.schema.json + utils unit tests pass"}}
        P1A --> G1
        P1B --> P1D
        P1C --> P1D
        P1D --> G1
    end

    subgraph P2["Phase 2: Core Layers L0-L4 (Staged + Parallel -> Gate 2)"]
        TA["Track-A-L0-Validator<br/>l0-validator.js"]
        TB["Track-B-L1-Positioning<br/>l1-positioning.js"]
        TC["Track-C-L2-Components<br/>l2-components.js"]
        TD["Track-D-L3-PositionMaker<br/>l3-position-maker.js"]
        TE["Track-E-L4-Proportions<br/>l4-proportions.js"]
        TF["Track-F-Independent-Tests<br/>ir-contracts-independent.test.js<br/>(isolated from Track A-E code)"]
        TG["Track-G-Integration-Review<br/>src/index.js + pipeline-l0-l4.test.js"]
        G2{{"Phase 2 Gate<br/>L0-L4 + Track F + Track G pass"}}
        TA --> TB --> TC --> TD --> TE --> TG
        TF --> TG
        TG --> G2
    end

    subgraph P3["Phase 3: Emitter & CLI L5 (Parallel Fan-Out -> Gate 3)"]
        E1["Emitter-Core-Agent<br/>l5-emitter/index.js, widget-emitter.js"]
        E2["Emitter-Styles-Agent<br/>css-emitter.js, responsive-runtime.js"]
        E3["Emitter-Reactivity-Agent<br/>reactivity-runtime.js, ui-runtime-template.js"]
        E4["Emitter-CLI-Stub-Agent<br/>logic-stub-generator.js, bin/antidom.js, harness.html"]
        E5["Emitter-Test-Review-Agent<br/>l5 tests, compile-e2e.test.js, golden snapshots"]
        G3{{"Phase 3 Gate<br/>node --check, determinism, non-overwrite, XSS pass"}}
        E1 --> E5
        E2 --> E5
        E3 --> E5
        E4 --> E5
        E5 --> G3
    end

    subgraph P4["Phase 4: Verification & Regression (Parallel -> Release Gate)"]
        V1["Verify-Yoga-Agent<br/>yoga-verifier.js"]
        V2["Verify-Playwright-Agent<br/>playwright-verifier.js, verify/index.js, report-schema.js"]
        V3["Verify-Contrast-Agent<br/>contrast-auditor.js"]
        V4["Verify-Regression-Agent<br/>browser-e2e, bug-repros, drift-check"]
        G4{{"Release Gate (Release-Gate-Agent)<br/>npm run check:all = 0 & verification-report.json v1.0"}}
        V1 --> V2
        V3 --> V2
        V2 --> V4
        V4 --> G4
    end

    G1 --> P2
    G2 --> P3
    G3 --> P4

    subgraph IR["Frozen Inter-Layer IR Pipeline (deepFreeze between stages)"]
        direction LR
        IN["Input JSON<br/>app.json, page.<id>.json, widgets.json"]
        L0["L0 Validator<br/>ValidatedIR"]
        L1["L1 Positioning<br/>PositionedIR"]
        L2["L2 Component Understander<br/>ResolvedIR"]
        L3["L3 Position Maker<br/>LayoutIR"]
        L4["L4 Proportions Engine<br/>SizedIR"]
        L5["L5 Emitter<br/>Page.ui.js + Page.logic.js"]
        VER["Verifier<br/>verification-report.json v1.0"]
        IN --> L0 --> L1 --> L2 --> L3 --> L4 --> L5 --> VER
    end
```

---

## 2. Locked Engine 2 v1.0 Invariants & Verified Ground Truth Summary

### 2.1 Locked Architectural Invariants
- **Output boundary**: `Page.ui.js` is compiler-owned (deterministic ES module; safe to overwrite on recompile). `Page.logic.js` is developer-owned (created only if missing; never overwritten on recompile; exports `handlers` and `computed` functions).
- **Schema & registry versions**: `schemaVersion: "1.0"` on `app.json` and `page.<id>.json`; `registryVersion: "2.0.0"` on `widgets.json` (`32` widgets, `16` shapes, `10` strokes, `6` builtins, `16` `shapeSafePadding` entries). Unsupported major version is an `E_SCHEMA_VERSION_UNSUPPORTED` error.
- **Hard prohibitions**: Zero raw JS, zero `eval`, zero `new Function`, zero `innerHTML`, zero computer vision (CV), and zero `relativeBounds` stored in source JSON (Layer 1 derives `relativeBounds` from `bounds` and parent content box / `canvas`).
- **Strict Ajv validation**: Ajv Draft `2020-12` (`strict: true`) + `ajv-formats`; unknown keys are rejected everywhere (`additionalProperties: false`) outside `extensions`, `attributes`, and `payload`.
- **Two-tier responsive model**:
  - Arbitrary user-defined `app.json.breakpoints` + `defaultBreakpoint`.
  - **Tier 1 (`responsive.<bp>`)**: Shallow merge per sub-object (`layout`, `sizing`, `typography`, `style`); `null` on `minWidth`/`maxWidth`/`minHeight`/`maxHeight`/`aspectRatio` clears the inherited constraint; emitted as CSS `@media` rules.
  - **Tier 2 (`responsiveLayouts.<bp>`)**: Optional page-level layout skeletons where each existing widget ID appears at most once as `{ "ref": "<id>" }` alongside `_bp_*` layout-only wrappers; emitted as a `window.matchMedia` controller that reparents live DOM nodes (preserving focus, input values, and event listeners; zero duplicate nodes/listeners).
- **Three dynamic behaviour tiers + cycle detection**:
  - **Tier 1**: Basic HTML listeners (`events` uniform object wrapper routed via `eventsVsActions`) + local actions (22 action strings across 13 `oneOf` branches in `page.schema.json`) + standalone `Dynamic`.
  - **Tier 2**: Optional `states` (`boolean | enum | string | number`) + `stateBindings` + state-bound `Dynamic` (`enum` matching `Object.keys(dynamic.views)` 1:1).
  - **Tier 3**: `stateWatchers`, `lifecycle` (`onMount`/`onUnmount`), typed `signals`/`reactions`, `if` conditionals, `delayMs` timers, state mutations (`setState`/`toggleState`/`resetState`/`incrementState`/`decrementState`), and `transition` presets (honoring `prefers-reduced-motion`).
  - **Static DFS cycle detection**: Detects cycles across `emitSignal -> reactions -> emitSignal`, `stateWatchers -> state mutations -> stateWatchers`, and combined signal/watcher feedback loops before Layer 1.
- **Data & bindings (`dataModel` vs `states`)**:
  - `dataModel` holds application/collection data; `states` holds reactive UI state.
  - Strictly read-only bindings: `{ "$bind": "path", "fallback"? }` (`data.*`, `state.*`, `item.*`, `index`, `event.*`), XSS-safe `{ "$template": "...{dotted.path}..." }` (`textContent` interpolation only), `{ "$computed": "fnName", "args"?: [...] }` (implicit bridge to `Page.logic.js` `computed.<fnName>`), `repeat` (no forced `maxItems` or nesting cap; renders `emptyStateNodeId` when empty), and `Table` `dataColumns` 2D-array projection.
- **Typography, styling & `Group` lowering**:
  - First-class `typography` + `style`, resolving `{ "$token": "typography.<path>" }` presets and `{ preset, ...overrides }` from `app.json.tokens` / `themes`.
  - Splits `Text.processTypography` vs `InteractiveBehaviour.applyTypographyStyles` (`lineHeight`/`textAlign`/`textTransform`/`fontStyle` CSS fallback on non-`Text` widgets), plus full CSS fallback for the 7 widgets lacking `processTypography()` (`Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, `Footer`) and inner form field selectors.
  - `Group` is IR-only (`status: "ir-only"`): Layer 3 replaces `Group` with an inferred `Row`/`Column`/`Grid`/`Stack` wrapper carrying `data-compiler-wrapper="_<kind>_<n>"` while preserving original `Group.id` on `data-antidom-id`.
- **Tech stack**: Node.js ESM (`v24+`; `v24.12.0` verified installed), `ajv` (`2020-12` + `strict: true`) + `ajv-formats`, `yoga-layout`, `playwright`, `vitest`, `biome` (optional formatting pass; structured JS/CSS templates preferred over `astring`/Babel).

### 2.2 Verified Framework & Doc-vs-Registry Drift Summary

#### A. Four Known Doc-vs-Registry Drift Items (Verified Against `Framework/` & `widgets.json`)

| Stale Claim (`compiler-rules.md` / `Docs/`) | Verified Live Framework Reality (`D:\CODE\Html\Framework\`) | `widgets.json` (`2.0.0`) Status | Phase 1 Sync Action |
|---|---|---|---|
| `compiler-rules.md` §4: `Grid`, `Stack`, `Dynamic` (and `Docs` `Loader`) missing -> emit polyfills | All 4 exist (`GridGateway.js`, `StackGateway.js`, `DynamicGateway.js`, `LoaderGateway.js`) and export on `UI.createGrid`/`Stack`/`Dynamic`/`Loader` | Already synced (`existsInFramework: true, status: "implemented"`) | Update `compiler-rules.md` §4 to mandate native `UI.createGrid`/`Stack`/`Dynamic`/`Loader` calls |
| `compiler-rules.md` §2: `Banner` has `supportsHugHeight: false` -> `hug` is Error | `Banner.js` + `banner.css` supports `size: 'fixed' \| 'compact' \| 'auto'` (`auto` -> `height: auto; min-height: 64px`; default `fixed` -> `175px`) | Already synced (`supportsHugHeight: true`, `fixedHeightPx: 175`) | Update `compiler-rules.md` §2: keep generic `supportsHugHeight === false` error, remove stale `Banner` ban, emit `size: "auto"` on `hug` |
| `compiler-rules.md` §6: `Shape` supports only `hover`/`active`/`selected` | `Shape.js` `getEffectiveVisuals()` supports all 6: `selected`, `focus`, `hover`, `active`, `invalid`, `disabled` | Already synced (`supportedInteractionStates` has all 6 on all 23 shaped widgets) | Update `compiler-rules.md` §6: emit Framework `states` for all 6 on shaped widgets + CSS/ARIA fallbacks on non-shaped widgets |
| `ORIGINAL_REQUEST.md` note: `Form` is `actions`-only | `Form.js` + `FormGateway.js` accepts both `actions` (`submit`, `reset`, `change`, `input`, `invalid`) and `events` (`_bindFormListeners` + `_bindUserEvents`) | Already synced (`eventsVsActions.mode: "mixed"`, 5 mapped keys) | Confirm in `compiler-rules.md` §6 that `Form` uses `eventsVsActions.mode: "mixed"` with the uniform Option A wrapper |

#### B. Newly Discovered Framework Code Discrepancies & Gotchas

1. **`defaultReturnReference: true` count is 9, not 6**: `compiler-rules.md` §4 cites 6 widgets, but `widgets.json` has **9** (`Table`, `Row`, `Column`, `Grid`, `Stack`, `Dynamic`, `Link`, `Image`, `List`). Always read dynamically from `widgets.json` and pass `reference: false` on every `UI.create*` call.
2. **`Button` empty `defaultVariant: ""`**: `ButtonGateway.js` sets `defaultVariant: ""`, causing `UI.createButton(attrs)` to fail `Gateway.create` with `"variantType must be a non-empty string"`. Layer 2/5 must resolve empty `node.variant` to `widgetDef.defaultVariant || widgetDef.safePadding?.defaultShape || 'rectangle'`.
3. **`Stack` `pinEdges` type mismatch**: `page.schema.json` defines `sizing.pinEdges` as `string[]` (`["top", "right"]`), while `Stack.js` `_applyChildLayerOpts()` rejects arrays and requires `{ top: true, right: true }`. Layer 5 must convert `string[]` to an object map.
4. **`Text` `color` via `fill`**: `Text.processTypography()` processes 8 CSS props and ignores `color`; `Text.processFill()` sets `element.style.color`. Layer 2/5 must route `typography.color` on `Text` to `attributes.fill` (or CSS).
5. **`Card` `processLayout`, `safePadding`, and `setContent()`**: `Card.processLayout()` only reads `direction` (`top-bottom|left-right|right-left|ballot`) and `gap` (not `alignItems`/`justifyContent`/`padding`), and `ShapedCard.render()` overwrites `.fw-card__content.style.padding` via `resolveEffectiveSafePadding()` unless `attributes.padding` or `useSafePadding: false` is passed. Also `Card.setContent()` replaces body content whereas `children` attribute / `Card.append()` appends children.
6. **`Banner` fixed default height**: `banner.css` defaults `--fw-banner-height: 175px`. Emit `size: "auto"` on `sizing.height: "hug"`, `size: "compact"` when height is `112px`, or `dimensions` on `fixed`.
7. **`autoAppend: true` default in `Gateway.js`**: Pass `autoAppend: false` (or `mountTarget: null`) on child `UI.create*` calls to prevent intermediate `document.body` mounting before parent attachment; mount root explicitly into `mountTarget`.
8. **`Table` native `columns` vs `dataColumns`**: `Table.js` supports object arrays via `columns`, while `page.schema.json` uses node-level `dataColumns` + `attributes.data`. Layer 5 retains `dataColumns` 2D-array projection for uniform `Table.setData(projectedRows)` updates.
9. **`Input` delegation (`resolveDelegate`)**: `InputGateway.js` delegates `type: 'textarea'|'select'|'checkbox'|'radio'` to the target widget and strips `type`. L0/L2 must validate against the delegated widget schema or warn clearly.
10. **7 schema-`typography` widgets lacking `processTypography()` + inner form selectors**: `Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, and `Footer` declare `typography` in `widgets.json` without implementing `processTypography()` in JS, and `Input`/`Textarea`/`Select`/`Checkbox`/`Radio` only apply typography on `_contentWrap`. Layer 5 `css-emitter.js` must emit CSS fallback rules targeting their verified `.fw-*` content/field/label selectors.
11. **Workspace state**: `D:\CODE\Html\Editor\` currently contains only `Docs/`, `schema/`, `scripts/`, and `widgets.json` (no `package.json`, `biome.json`, or `index.html`).

---

## 3. Exact Directory Structure (`D:\CODE\Html\Editor\compiler\`)

```text
D:\CODE\Html\Editor\compiler\
├── package.json
├── biome.json
├── vitest.config.js
├── bin\
│   └── antidom.js                        # CLI entrypoint (validate, compile, verify)
├── src\
│   ├── index.js                          # Public programmatic API (compilePage, validateProject, verifyPage)
│   ├── diagnostics.js                    # Canonical error/warning code registry & formatter
│   ├── ir\
│   │   └── types.js                      # Frozen JSDoc typedefs & deepFreeze/clone helpers for L0..L5 IR
│   ├── utils\
│   │   ├── path.js                       # Dotted path parser/resolver ($bind, $template, $token, dataColumns)
│   │   ├── tokens.js                     # Token & theme resolver (tokens -> --tok-* CSS custom properties)
│   │   ├── ast-cycles.js                 # Generic DFS cycle detector (components, signals, stateWatchers)
│   │   └── codegen-helpers.js            # Structured JS/CSS template builders, safe string/identifier escaping
│   ├── layers\
│   │   ├── l0-validator.js               # Layer 0: limits, Ajv Draft 2020-12, semantic cross-checks, cycle checks
│   │   ├── l1-positioning.js             # Layer 1: derived relativeBounds, containment, overlap, layout cross-check
│   │   ├── l2-components.js              # Layer 2: widget & componentReference resolution, defaults, shape/events meta
│   │   ├── l3-position-maker.js          # Layer 3: Group -> Row/Column/Grid/Stack lowering, inferred gap/padding, safePadding math
│   │   ├── l4-proportions.js             # Layer 4: responsive sizing defaults, flexShrink, overflow min-width:0, Row overflow check
│   │   └── l5-emitter\
│   │       ├── index.js                  # Layer 5 orchestrator -> { uiCode, logicStubCode, logicCreated, diagnostics }
│   │       ├── css-emitter.js            # --tok-* tokens, themes, Tier 1 @media, CSS interaction fallbacks, typography fallback
│   │       ├── widget-emitter.js         # UI.create* calls, Banner auto, Stack pinEdges, Card/Dialog container dispatch
│   │       ├── responsive-runtime.js     # Tier 2 responsiveLayouts window.matchMedia DOM reparenting controller
│   │       ├── reactivity-runtime.js     # states, stateBindings, stateWatchers, signals/reactions, events, lifecycle, repeat, Table projection
│   │       ├── ui-runtime-template.js    # Page.ui.js ESM wrapper (ui.* API + --verify-hooks)
│   │       └── logic-stub-generator.js   # Non-overwriting Page.logic.js stub generator (handlers + computed)
│   └── verify\
│       ├── index.js                      # Verification orchestrator (structural + visual) -> verification-report.json v1.0
│       ├── harness.html                  # Blank HTML harness loading Page.ui.js + Framework UI.js for Playwright
│       ├── yoga-verifier.js              # Pre-browser yoga-layout flexbox geometry check across breakpoints
│       ├── playwright-verifier.js        # Real-browser Playwright check (all bps, Dynamic views, repeat + empty state)
│       ├── contrast-auditor.js           # WCAG contrast ratio audit when checkContrast: true
│       └── report-schema.js              # verification-report.json v1.0 builder & Ajv validator
└── tests\
    ├── fixtures\
    │   ├── valid\                        # Positive fixtures (login, users, responsive-layouts, grid-stack-loader, repeat-computed, components)
    │   └── invalid\                      # Negative fixtures mapped 1:1 to E_* and W_* diagnostic codes
    ├── unit\                             # Per-layer & utils unit tests (L0..L5, independent Track F contract tests)
    ├── integration\                      # End-to-end compile pipeline + determinism + non-overwrite + XSS + CLI tests
    ├── golden\                           # Golden Page.ui.js / Page.logic.js snapshots
    └── verify\                           # Yoga + Playwright structural/visual + historic dry-run bug-repro tests
```

### Canonical `compiler/package.json` `scripts` Contract

```json
{
  "name": "@antidom/compiler",
  "version": "1.0.0",
  "type": "module",
  "bin": {
    "antidom": "./bin/antidom.js"
  },
  "scripts": {
    "test": "vitest run",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration",
    "test:verify": "vitest run tests/verify",
    "lint": "biome check src tests bin",
    "format:check": "biome format --check src tests bin",
    "check:all": "node -e \"import('node:child_process').then(({execSync})=>{for(const c of ['npm run lint','npm run format:check','npm run test:unit','npm run test:integration','npm run test:verify'])execSync(c,{stdio:'inherit'});})\""
  }
}
```
> Note: `check:all` uses `node -e` sequential execution so it runs identically in Windows PowerShell 5.1, `cmd.exe`, and POSIX shells without `&&`.

---

## 4. Frozen Inter-Layer IR Contract, Diagnostic Taxonomy & Runtime/CLI Summary

### 4.1 Frozen Inter-Layer IR Contract Table

Every layer is pure over cloned input objects, returns `{ ir, diagnostics }`, and calls `deepFreeze(ir)` in dev/test mode (`NODE_ENV !== 'production'` or `--strict`).

| Stage | Input | Output IR Shape & New/Mutated Fields | Invariants & Mutation Rules |
|---|---|---|---|
| **Input** | `appPath`, `pagePath`, `widgetsPath` | Raw parsed JSON `{ app, page, widgets }` | Read-only. `limits.maxFileBytes` enforced BEFORE `JSON.parse`. |
| **L0 Validator** | Raw JSON | `ValidatedIR`: `{ schemaVersion: "1.0", app, page, widgets, tokenIndex, scopeIndex, diagnostics }` | Ajv `strict: true` passes on all 3 files; `errors.length === 0` (aborts before L1 on any `E_*`). All `$token`, route, component, state, signal, scope IDs, and DFS cycles verified. Input JSON never mutated. |
| **L1 Positioning** | `ValidatedIR` | `PositionedIR`: cloned tree + `node._l1 = { relativeBounds: { relativeTo, x, y, width, height }, contentBox: { x, y, width, height }, responsiveBoxes: { [bp]: { relativeBounds, contentBox } }, layoutCheck, containmentOk }` | `relativeBounds` NEVER written back to source JSON. Root uses `canvas`; children & `Dynamic` view roots use parent content box (`bounds - mergedPadding`). Emits `W_CONTAINMENT_*`, `W_SIBLING_OVERLAP`, `W_LAYOUT_MISMATCH`, `W_HUG_BOUNDS_MISMATCH`. |
| **L2 Component Understander** | `PositionedIR` | `ResolvedIR`: cloned tree + `node._l2 = { kind: 'widget'\|'builtin'\|'componentRef', widgetName, createMethod, variant, isContainer, containerMethod, defaultReturnReference, hasShapeSupport, safePaddingEntry, eventsVsActions, componentMeta, resolvedAttributes, interactionStateSplit: { frameworkStates, cssFallbackStates }, typographySplit: { processMethodProps, cssFallbackProps, innerSelectors }, hasDefaultFillApplied }` | Resolves empty `Button` variant (`rectangle`); preserves `componentReference` intact (with `app.components[name]` metadata, `props`, `slots`); maps `events` via `eventsVsActions`; splits `supportedInteractionStates` vs CSS/ARIA; splits `typography` across `Text`, `InteractiveBehaviour`-enabled widgets, and the 7 non-implementing widgets + inner form selectors; checks `Table` `dataColumns`. Never silently drops states. |
| **L3 Position Maker** | `ResolvedIR` | `LayoutIR`: cloned tree; replaces `widget === "Group"` with wrapper `{ id: node.id, wrapperId: "_<kind>_<n>", originalGroupId: node.id, isCompilerWrapper: true, widget: "Row"\|"Column"\|"Grid"\|"Stack", layout, bounds, children }` + `node._l3 = { effectiveLayout, innerFlowPadding, safePaddingSubtracted, stackLayers, responsiveLayoutSkeletons }` | `Group.id` preserved on `data-antidom-id`; `wrapperId` (`_row_1`, etc.) stamped on `data-compiler-wrapper`. For shaped containers with `layout.padding`, `innerFlowPadding = max(0, specPad - safePad)` (`W_SAFE_PADDING_CLIP` if `<`). Infers `gap`/`padding` when omitted on `Group`/containers. |
| **L4 Proportions Engine** | `LayoutIR` | `SizedIR`: cloned tree + `node._l4 = { sizingByBp: { [bp]: { widthMode, heightMode, widthCss, heightCss, flex, flexShrink, minWidth, maxWidth, minHeight, maxHeight, aspectRatio, overflow, alignHorizontal, alignVertical, pinEdges, injectMinZero } }, rowOverflowChecks }` | Applies category defaults (Root `fill`/`hug` + `minHeight: 100vh`; Containers `fill`/`hug`; `Text`/`Link` `hug`/`hug`; Fixed/Replaced `fixed`/`fixed`). `percent` resolved against parent content box. `flexShrink`: `0` (`fixed`/`hug`), `1` (`fill`/`flex`). Injects `min-width: 0`/`min-height: 0` on `flex: 1` or `overflow: auto`. Emits `W_ROW_OVERFLOW` (`E_*` in `--strict`). |
| **L5 Emitter** | `SizedIR` | `EmitResult`: `{ uiCode, cssBlock, logicStubCode, logicCreated, manifest: { ids, states, dataKeys, signals, handlers, computed, dynamicIds, repeatIds, componentRefs, breakpoints } }` | Pure deterministic `\n` LF emission. Writes `Page.ui.js` (always overwrites) and `Page.logic.js` (only if absent). Uses `textContent` exclusively. Emits static ESM import for `componentReference`, `Banner` `size: "auto"` on `hug`, `Stack` `pinEdges` array->object, `Text` `color` -> `fill`, CSS fallback typography on 7 non-implementing widgets + inner form selectors. |
| **Verifier** | `EmitResult` + `SizedIR` | `VerificationReport` (`verification-report.json` v1.0) | Structural (`yoga-layout` + DOM presence/containment/overlap/overflow) + Visual (`getBoundingClientRect` deltas, typography, optional contrast, screenshots). |

### 4.2 Canonical Diagnostic Taxonomy Summary

Diagnostic object shape: `{ code, severity: 'error' | 'warning', layer: 'L0'|'L1'|'L2'|'L3'|'L4'|'L5'|'VERIFY', nodeId: string | null, breakpoint: string | null, path: string, message: string }`.
In `--strict` mode, strict-promoted warnings (`W_HUG_BOUNDS_MISMATCH`, `W_ROW_OVERFLOW`, `W_CONTAINMENT_PARENT_OVERFLOW`, `W_CONTAINMENT_CANVAS_OVERFLOW`, `W_CONTAINMENT_DYNAMIC_OVERFLOW`, `W_LAYOUT_MISMATCH`, `W_SIBLING_OVERLAP`) fail compilation with exit code `1`.

- **L0**: `E_LIMIT_*` (`FILE_BYTES`, `NODES`, `DEPTH`, `DYNAMIC_DEPTH`, `SIGNAL_CHAIN`, `TRANSITION_DEPTH`), `E_SCHEMA_*` (`VERSION_UNSUPPORTED`, `AJV_VALIDATION`), `E_ID_*` (`DUPLICATE`, `RESERVED_PREFIX`), `E_WIDGET_*` (`UNKNOWN`, `VARIANT_INVALID`, `CHILDREN_FORBIDDEN`), `E_ATTR_*` (`UNKNOWN_KEY`, `FORBIDDEN_KEY`, `TYPE_MISMATCH`, `RAW_JS_FORBIDDEN`), `E_TOKEN_*` (`MISSING`, `TYPE_MISMATCH`), `E_BP_*` (`UNKNOWN`, `DEFAULT_MISSING`, `RANGE_CONFLICT`, `REF_DUPLICATE`, `REF_UNKNOWN`), `E_NAV_*` (`ROUTE_UNKNOWN`, `URL_UNSAFE`), `E_COMP_*` (`UNKNOWN`, `CYCLE`, `SLOT_UNKNOWN`), `E_SCOPE_*` (`TARGET_NOT_FOUND`, `CROSS_BOUNDARY`), `E_FORM_*` (`INVALID_STATE_TYPE`, `REGEX_INVALID`), `E_DYN_*` (`STATE_NOT_ENUM`, `VIEWS_MISMATCH`, `DEFAULT_VIEW_MISSING`, `VIEW_UNKNOWN`), `E_STATE_*` (`UNKNOWN`, `TYPE_MISMATCH`, `VISIBILITY_CONFLICT`), `E_CYCLE_*` (`SIGNAL`, `STATE_WATCHER`, `SIGNAL_WATCHER_COMBINED`), `E_BIND_ROOT_INVALID`, `E_TEMPLATE_SYNTAX_INVALID`, `E_TABLE_DATACOLUMNS_REQUIRED`, `E_HUG_UNSUPPORTED`, `W_A11Y_*` (`MISSING_LABEL`, `MISSING_ALT`, `HEADING_SKIPPED`, `ORDER_DIVERGENCE`), `W_SIGNAL_*` (`UNUSED`, `NO_REACTIONS`, `NO_EMITTER`).
- **L1**: `W_CONTAINMENT_PARENT_OVERFLOW`, `W_CONTAINMENT_CANVAS_OVERFLOW`, `W_CONTAINMENT_DYNAMIC_OVERFLOW`, `W_SIBLING_OVERLAP`, `W_LAYOUT_MISMATCH`, `W_HUG_BOUNDS_MISMATCH`.
- **L2**: `TEXT_HREF_NON_ANCHOR`, `DEFAULT_FILL_APPLIED`, `W_TABLE_ROW_LENGTH`, `W_STATE_UNSUPPORTED`.
- **L3**: `W_SAFE_PADDING_CLIP`, `W_GROUP_INFER_FALLBACK`.
- **L4**: `W_ROW_OVERFLOW`, `W_MIN_MAX_CONFLICT`.
- **L5**: `E_EMIT_SYNTAX_CHECK`, `W_LOGIC_STUB_SKIPPED`.
- **VERIFY**: `V_PRESENCE_MISSING`, `V_PRESENCE_DUPLICATE`, `V_CONTAINMENT_OVERFLOW`, `V_SIBLING_OVERLAP`, `V_ROW_OVERFLOW`, `V_YOGA_DELTA`, `V_DELTA_EXCEEDED`, `V_CONTRAST_FAIL`, `V_RUNTIME_ERROR`.

### 4.3 `ui.*` Runtime API, `verification-report.json` v1.0 & CLI Summary

- **Emitted `Page.ui.js` API** (`mountPage(mountTarget, options = {})` -> `ui`):
  `ui.get(id)`, `ui.getState(name)`, `ui.setState(name, value)`, `ui.resetState(name)`, `ui.getData(key)`, `ui.setData(key, value)`, `ui.on(signalName, cb)`, `ui.emit(signalName, payload)`, `ui.setHandlers(handlers)`, `ui.setComputed(computed)`, `ui.setTheme(themeName)`, `ui.destroy()`.
- **Gated `--verify-hooks` (dev only; disabled in `--mode production`)**: Attaches `window.__ANTIDOM_UI__ = ui` and reads `?__antidom_state=<name>:<val>`, `?__antidom_view=<id>:<view>`, and `?__antidom_theme=<themeName>`.
- **`verification-report.json` v1.0**: `{ schemaVersion: "1.0", pageId, mode: "structural"|"visual"|"both", passed, breakpoints, errors, warnings, unexecutedChecks, nodeDeltas: [{ id, breakpoint, view, repeatKey, rect, specBounds, deltaX, deltaY, deltaWidth, deltaHeight, relativeDelta, passed }] }`.
- **CLI (`node bin/antidom.js`)**:
  - `validate <page.json> --app <app.json> [--widgets <widgets.json>] [--strict] [--json]`
  - `compile <page.json> --app <app.json> [--widgets <widgets.json>] --out <dir> [--strict] [--mode dev|production] [--verify-hooks] [--framework-import <specifier>] [--format]`
  - `verify <page.json> --app <app.json> [--widgets <widgets.json>] [--out <dir>] [--mode structural|visual|both] [--strict] [--contrast] [--report <path>]`
  - **Exit codes**: `0` = pass, `1` = validation/compile/verification failure (or strict warning), `2` = CLI usage / file-not-found / I/O error.

---

## 5. Phase Gate Matrix (Actionable Tasks & Gates)

Every gate below follows `[Task] -> Owner Agent -> Owned File(s) -> Input/Output -> Verify: [exact command/assertion]`:

| Phase | Entry Criteria | Blocking Exit Criteria & Actionable Gate Check | Warning / Non-Blocking | Handoff Artifact | Rollback / Retry |
|---|---|---|---|---|---|
| **Phase 1: Preparation** | User sign-off on Section 7 open assumptions | `[Run Phase 1 Gate] -> Audit-DocSync-Agent + Fixtures-Blueprint-Agent -> compiler\package.json, schema\compiler-rules.md, compiler\src\ir\types.js, compiler\src\diagnostics.js, compiler\src\utils\*, compiler\tests\fixtures\valid\**, compiler\tests\fixtures\invalid\** -> Validated widgets.json (2.0.0), synced compiler-rules.md, frozen IR typedefs & passing unit tests (Fixtures-Blueprint-Agent executes after Core-Contracts-Agent & Audit-DocSync-Agent) -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/registry-audit.test.js tests/unit/contracts-utils.test.js` (exits `0`; >= 15 valid/invalid fixtures pass Ajv `strict: true`) | Deferred `yoga-layout` and `playwright` install until Phase 4 | `Phase1-Scaffold` + frozen `ir/types.js` + `diagnostics.js` + fixture corpus | Revert failing scaffold/doc-sync commit; re-run `npx vitest run` |
| **Phase 2: Core Layers (L0–L4)** | Phase 1 Gate passed | `[Run Phase 2 Gate] -> Track-G-Integration-Review -> compiler\src\index.js, compiler\src\layers\l0..l4*.js, compiler\tests\unit\*, compiler\tests\integration\pipeline-l0-l4.test.js -> Frozen SizedIR for app.json + page.login.json + page.users.json with 0 E_* errors -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit tests/integration/pipeline-l0-l4.test.js` (exits `0`; Track F independent contract suite passes with zero knowledge of Track A–E internals) | Non-strict `W_*` diagnostics logged and asserted in fixtures | Frozen `L0..L4` modules + `SizedIR` snapshots | Isolate failing Track branch; fix implementation against frozen `ir/types.js` without mutating IR schema |
| **Phase 3: Emitter & CLI (L5)** | Phase 2 Gate passed | `[Run Phase 3 Gate] -> Emitter-Test-Review-Agent -> compiler\src\layers\l5-emitter\*, compiler\bin\antidom.js, compiler\tests\golden\*, compiler\tests\integration\compile-e2e.test.js -> Deterministic Page.ui.js + non-overwritten Page.logic.js + CLI exit codes 0/1/2 -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l5-*.test.js tests/integration/compile-e2e.test.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check .\tests\golden\login.ui.snap.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node --check .\tests\golden\users.ui.snap.js` (exits `0`; double-compile byte-identical; `Page.logic.js` preserved; XSS strings escaped) | Optional `biome format --check` notice if `--format` omitted | Working `validate` / `compile` CLI + golden `Page.ui.js` snapshots | Diff against golden snapshots; fix emitter template and regenerate `Page.ui.js` |
| **Phase 4: Verification & Regression** | Phase 3 Gate passed; `yoga-layout` & `playwright` ready | `[Run Phase 4 Release Gate] -> Release-Gate-Agent -> compiler\src\verify\*, compiler\tests\verify\* -> verification-report.json v1.0 (passed: true, unexecutedChecks: []) + full check suite -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npm run check:all` (exits `0`: lint + format:check + unit + integration + verify across all breakpoints, Dynamic views, repeat + empty states, bug repros, and Framework drift check) | `V_CONTRAST_FAIL` warnings when `--contrast` is enabled on non-blocking runs | `verification-report.json` v1.0 + signed release checklist | Add a named regression fixture in `tests/verify/bug-repros.test.js`, fix root defect, re-run `npm run check:all` |

---

## 6. Agent Roster & Disjoint File-Ownership Matrix

| Phase | Agent Name | Owned File(s) (Strictly Disjoint) |
|---|---|---|
| **1** | `Scaffold-Config-Agent` | `compiler\package.json`, `compiler\biome.json`, `compiler\vitest.config.js` |
| **1** | `Audit-DocSync-Agent` | `schema\compiler-rules.md` (drift sync only), `compiler\tests\unit\registry-audit.test.js` |
| **1** | `Core-Contracts-Agent` | `compiler\src\ir\types.js`, `compiler\src\diagnostics.js`, `compiler\src\utils\path.js`, `compiler\src\utils\tokens.js`, `compiler\src\utils\ast-cycles.js`, `compiler\src\utils\codegen-helpers.js` |
| **1** | `Fixtures-Blueprint-Agent` | `compiler\tests\fixtures\valid\**`, `compiler\tests\fixtures\invalid\**`, `compiler\tests\unit\contracts-utils.test.js` |
| **2** | `Track-A-L0-Validator` | `compiler\src\layers\l0-validator.js`, `compiler\tests\unit\l0-validator.test.js` |
| **2** | `Track-B-L1-Positioning` | `compiler\src\layers\l1-positioning.js`, `compiler\tests\unit\l1-positioning.test.js` |
| **2** | `Track-C-L2-Components` | `compiler\src\layers\l2-components.js`, `compiler\tests\unit\l2-components.test.js` |
| **2** | `Track-D-L3-PositionMaker` | `compiler\src\layers\l3-position-maker.js`, `compiler\tests\unit\l3-position-maker.test.js` |
| **2** | `Track-E-L4-Proportions` | `compiler\src\layers\l4-proportions.js`, `compiler\tests\unit\l4-proportions.test.js` |
| **2** | `Track-F-Independent-Tests` | `compiler\tests\unit\ir-contracts-independent.test.js` (writes from `compiler-rules.md` + `ir/types.js` + `fixtures/` ONLY; never reads Track A–E code) |
| **2** | `Track-G-Integration-Review` | `compiler\src\index.js` (L0–L4 wiring), `compiler\tests\integration\pipeline-l0-l4.test.js` |
| **3** | `Emitter-Core-Agent` | `compiler\src\layers\l5-emitter\index.js`, `compiler\src\layers\l5-emitter\widget-emitter.js` |
| **3** | `Emitter-Styles-Agent` | `compiler\src\layers\l5-emitter\css-emitter.js`, `compiler\src\layers\l5-emitter\responsive-runtime.js` |
| **3** | `Emitter-Reactivity-Agent` | `compiler\src\layers\l5-emitter\reactivity-runtime.js`, `compiler\src\layers\l5-emitter\ui-runtime-template.js` |
| **3** | `Emitter-CLI-Stub-Agent` | `compiler\src\layers\l5-emitter\logic-stub-generator.js`, `compiler\bin\antidom.js`, `compiler\src\index.js` (L5/CLI wiring), `compiler\src\verify\harness.html` |
| **3** | `Emitter-Test-Review-Agent` | `compiler\tests\unit\l5-*.test.js`, `compiler\tests\integration\compile-e2e.test.js`, `compiler\tests\golden\*.snap.js` |
| **4** | `Verify-Yoga-Agent` | `compiler\src\verify\yoga-verifier.js`, `compiler\tests\verify\yoga-verifier.test.js` |
| **4** | `Verify-Playwright-Agent` | `compiler\src\verify\playwright-verifier.js`, `compiler\src\verify\index.js`, `compiler\src\verify\report-schema.js` |
| **4** | `Verify-Contrast-Agent` | `compiler\src\verify\contrast-auditor.js`, `compiler\tests\verify\contrast-auditor.test.js` |
| **4** | `Verify-Regression-Agent` | `compiler\tests\verify\browser-e2e.test.js`, `compiler\tests\verify\bug-repros.test.js`, `compiler\tests\verify\drift-check.test.js` |
| **4** | `Release-Gate-Agent` | Read-only audit across all deliverables; runs `npm run check:all` & validates `verification-report.json` |

---

## 7. Cross-Cutting Risks & Sign-Off Decisions

All Phase 1 sign-off decisions and risk mitigations are tracked below (**5/6 confirmed**; **#2 pending explicit approval**):

| # | Decision Item | Status | Locked Choice |
|---|---|---|---|
| 1 | **Package Boundary** | **CONFIRMED** | Self-contained `D:\CODE\Html\Editor\compiler\package.json` (`"@antidom/compiler"`, ESM). Do NOT add a root `D:\CODE\Html\Editor\package.json` workspace. |
| 2 | **Syncing `schema\compiler-rules.md`** | **PENDING** | Awaiting explicit user approval before `Audit-DocSync-Agent` edits `D:\CODE\Html\Editor\schema\compiler-rules.md` (`D:\CODE\Html\Editor\Docs\` stays untouched). |
| 3 | **Framework ESM `--framework-import`** | **CONFIRMED** | Default relative specifier `../../Framework/UI.js` (for running from `D:\CODE\Html\Editor\`), defined as a single-line constant `export const DEFAULT_FRAMEWORK_IMPORT = '../../Framework/UI.js';` in `compiler\src\layers\l5-emitter\index.js` for trivial one-line edits later, and overridable via `--framework-import <specifier>`. |
| 4 | **Biome Config & Formatting Pass** | **CONFIRMED** | Use `compiler\biome.json` + optional `biome format --write` post-pass over structured JS/CSS templates (no `astring`/Babel). |
| 5 | **Playwright Chromium Binary** | **CONFIRMED** | Approved to run `npx playwright install chromium` (~150 MB) in Phase 4 (`[T4.0]`), with `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` supported as an optional override. |
| 6 | **`ui.setTheme` / `?__antidom_theme` Hook** | **CONFIRMED** | Include `ui.setTheme(themeName)` in the `ui.*` runtime API and `?__antidom_theme=<themeName>` in gated `--verify-hooks` to cover `app.json.themes` / `defaultTheme`. |

Actionable verification tasks for the decisions above and Framework quirk mitigations:

1. **Package Boundary (`compiler\package.json` — CONFIRMED)**
   `[Create Isolated compiler\package.json Boundary] -> Scaffold-Config-Agent -> D:\CODE\Html\Editor\compiler\package.json -> Create self-contained "@antidom/compiler" ESM package (keeping D:\CODE\Html\Editor\ root clean; no root workspace) -> Verify: if (-not (Test-Path D:\CODE\Html\Editor\compiler\package.json)) { exit 1 }; node -e "JSON.parse(require('fs').readFileSync('D:\\CODE\\Html\\Editor\\compiler\\package.json','utf8'))"`
2. **Syncing `schema\compiler-rules.md` (Leaving `Docs\` Untouched — PENDING)**
   `[Approve & Execute compiler-rules.md Drift Sync] -> Audit-DocSync-Agent -> D:\CODE\Html\Editor\schema\compiler-rules.md -> Blocked on explicit user confirmation: update 4 verified drift items (Grid/Stack/Dynamic/Loader native UI calls, Banner size:"auto" hug support, Shape 6 native states, Form mixed wrapper) + 9 defaultReturnReference widgets + ui.setTheme/?__antidom_theme without modifying D:\CODE\Html\Editor\Docs\ -> Verify: git status --short D:\CODE\Html\Editor\Docs` (zero changes in `Docs/`)
3. **Biome Config & Optional Formatting Pass (`astring`/Babel Excluded — CONFIRMED)**
   `[Create biome.json & Structured Templates + Optional Biome Pass] -> Scaffold-Config-Agent + Emitter-Core-Agent -> compiler\biome.json, compiler\src\utils\codegen-helpers.js -> Deterministic readable ES module output via structured templates (no astring/Babel AST dependency) with optional --format Biome post-pass -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx biome check src tests bin`
4. **Playwright Chromium Binary Install (CONFIRMED)**
   `[Provision Chromium Binary for Phase 4] -> Verify-Playwright-Agent -> compiler\package.json / local browser cache -> Run npx playwright install chromium (~150 MB) in Phase 4 [T4.0] (honoring PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH if set) -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx playwright install chromium; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; node -e "import('playwright').then(async ({chromium})=>{const b=await chromium.launch();await b.close();console.log('OK')})"`
5. **Framework ESM `--framework-import` Resolution (CONFIRMED)**
   `[Configure Single-Line DEFAULT_FRAMEWORK_IMPORT & CLI Flag] -> Emitter-Core-Agent + Emitter-CLI-Stub-Agent -> compiler\src\layers\l5-emitter\index.js, compiler\bin\antidom.js, compiler\src\verify\harness.html -> Define single-line export const DEFAULT_FRAMEWORK_IMPORT = '../../Framework/UI.js'; (relative to D:\CODE\Html\Editor\ outputs) so it can be changed in one line later, plus --framework-import <specifier> CLI override -> Verify: Set-Location D:\CODE\Html\Editor\compiler; node .\bin\antidom.js compile ..\schema\examples\page.login.json --app ..\schema\examples\app.json --out .\tmp-out --framework-import /Framework/UI.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; Select-String -Path .\tmp-out\Page.ui.js -Pattern "from '/Framework/UI.js'"`
6. **`ui.setTheme` / `?__antidom_theme` & Framework Quirks Mitigation (CONFIRMED)**
   `[Emit ui.setTheme / ?__antidom_theme & Enforce Framework Quirk Guards] -> Emitter-Reactivity-Agent + Track-C-L2-Components + Emitter-Core-Agent + Emitter-Styles-Agent + Verify-Regression-Agent -> reactivity-runtime.js, ui-runtime-template.js, l2-components.js, widget-emitter.js, css-emitter.js, bug-repros.test.js -> Emit ui.setTheme(themeName) + gated ?__antidom_theme=<themeName> AND handle: (a) Button defaultVariant:"" -> 'rectangle'; (b) Stack pinEdges string[] -> object map; (c) Text typography.color -> attributes.fill; (d) Card safePadding/setContent/processLayout; (e) 7 widgets lacking processTypography() (Dialog, Accordion, Nav, Header, Main, Section, Footer) + inner form field selectors -> Verify: Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/verify/bug-repros.test.js`
