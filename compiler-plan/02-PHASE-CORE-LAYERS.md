# Phase 2 Plan: Core Compiler Layers (`L0`–`L4`)

Phase 2 implements the five pure, deterministic IR transformation layers (`l0-validator.js` through `l4-proportions.js`) plus independent black-box contract tests and `L0`–`L4` integration wiring inside `D:\CODE\Html\Editor\compiler\`.

- **Entry Criteria**: Phase 1 Exit Gate passed (`compiler/package.json`, `compiler/biome.json`, `compiler/vitest.config.js`, synced `schema/compiler-rules.md`, frozen `src/ir/types.js`, `src/diagnostics.js`, `src/utils/*`, and `tests/fixtures/` all passing `vitest run`).
- **Frozen Invariant**: Every layer operates purely functionally on cloned inputs, returns `{ ir, diagnostics }`, and calls `deepFreeze(ir)` in dev/test mode (`NODE_ENV !== 'production'` or `--strict`). Source JSON objects (`app`, `page`, `widgets`) are never mutated; `relativeBounds` is never written back to JSON.

---

## 1. Staged + Parallel Multi-Agent Workflow & Execution Graph

### 1.1 Execution Topology (`mermaid`)

Tracks A–F launch immediately after the Phase 1 Exit Gate against the frozen `src/ir/types.js` and `src/diagnostics.js` contracts. Code authoring across Tracks A–E proceeds in parallel against `ir/types.js` typedefs and mocked/fixture stage outputs, while runtime IR handoffs flow sequentially (`L0 -> L1 -> L2 -> L3 -> L4`) into `Track-G-Integration-Review`. `Track-F-Independent-Tests` runs strictly black-box from `schema/compiler-rules.md`, `00-MASTER-PLAN.md` (§4.1–§4.2), `src/ir/types.js`, and `tests/fixtures/` without ever reading Track A–E source files.

```mermaid
flowchart TD
    P1([Phase 1 Exit Gate<br/>Frozen ir/types.js, diagnostics.js, utils/*, fixtures/*]) --> FANOUT{Parallel Track Launch}

    FANOUT --> TA[Track-A-L0-Validator<br/>src/layers/l0-validator.js]
    FANOUT --> TB[Track-B-L1-Positioning<br/>src/layers/l1-positioning.js]
    FANOUT --> TC[Track-C-L2-Components<br/>src/layers/l2-components.js]
    FANOUT --> TD[Track-D-L3-PositionMaker<br/>src/layers/l3-position-maker.js]
    FANOUT --> TE[Track-E-L4-Proportions<br/>src/layers/l4-proportions.js]
    FANOUT --> TF[Track-F-Independent-Tests<br/>Black-Box: rules + ir/types.js + fixtures ONLY]

    TA -->|Handoff: ValidatedIR| TB
    TB -->|Handoff: PositionedIR| TC
    TC -->|Handoff: ResolvedIR| TD
    TD -->|Handoff: LayoutIR| TE

    TA --> TG[Track-G-Integration-Review<br/>src/index.js + pipeline-l0-l4.test.js]
    TB --> TG
    TC --> TG
    TD --> TG
    TE --> TG
    TF -->|Contract Assertions| TG

    TG --> P2GATE{Phase 2 Exit Gate<br/>All L0-L4 + Track F + Track G Pass}
```

### 1.2 Worktree / Branch Isolation & Merge Order

| Track | Git Branch / Worktree | Base Branch | Merge Order | Isolation Rule |
|---|---|---|---|---|
| `Track-A-L0-Validator` | `phase2/track-a-l0` | `phase1/scaffold` | 1 | Edits only owned L0 files |
| `Track-B-L1-Positioning` | `phase2/track-b-l1` | `phase1/scaffold` | 2 | Edits only owned L1 files |
| `Track-C-L2-Components` | `phase2/track-c-l2` | `phase1/scaffold` | 3 | Edits only owned L2 files |
| `Track-D-L3-PositionMaker` | `phase2/track-d-l3` | `phase1/scaffold` | 4 | Edits only owned L3 files |
| `Track-E-L4-Proportions` | `phase2/track-e-l4` | `phase1/scaffold` | 5 | Edits only owned L4 files |
| `Track-F-Independent-Tests` | `phase2/track-f-contracts` | `phase1/scaffold` | 6 | Reads zero `src/layers/l*.js` files |
| `Track-G-Integration-Review` | `phase2/integration` | `phase1/scaffold` | 7 (integrates 1–6) | Merges 1–6 sequentially; wires `src/index.js` |

### 1.3 Inter-Track Handoff Payloads

| Handoff Edge | Payload Name | Exact Contract Shape (`src/ir/types.js`) | Gate Condition |
|---|---|---|---|
| `Input -> Track A` | Raw File Paths / Buffers | `{ appPath, pagePath, widgetsPath, strict }` | `limits.maxFileBytes` checked before `JSON.parse` |
| `Track A -> Track B` | `ValidatedIR` | `{ schemaVersion: "1.0", app, page, widgets, tokenIndex, scopeIndex, diagnostics }` | `errors.length === 0` (aborts before L1 on any `E_*`) |
| `Track B -> Track C` | `PositionedIR` | Cloned tree + `node._l1 = { relativeBounds: { relativeTo, x, y, width, height }, contentBox: { x, y, width, height }, responsiveBoxes: { [bp]: { relativeBounds, contentBox } }, layoutCheck, containmentOk }` | Source JSON untouched; `relativeBounds` only in `_l1` |
| `Track C -> Track D` | `ResolvedIR` | Cloned tree + `node._l2 = { kind, widgetName, createMethod, variant, isContainer, containerMethod, defaultReturnReference, hasShapeSupport, safePaddingEntry, eventsVsActions, componentMeta, resolvedAttributes, interactionStateSplit, typographySplit, hasDefaultFillApplied }` | All 32 widgets / 6 builtins / `componentReference` resolved |
| `Track D -> Track E` | `LayoutIR` | Cloned tree; `Group` replaced by wrapper `{ id, wrapperId, originalGroupId, isCompilerWrapper: true, widget, layout, bounds, children }` + `node._l3 = { effectiveLayout, innerFlowPadding, safePaddingSubtracted, stackLayers, responsiveLayoutSkeletons }` | `Group.id` preserved on `id` / `originalGroupId`; `wrapperId` matches `^_<kind>_<n>$` |
| `Track E -> Track G` | `SizedIR` | Cloned tree + `node._l4 = { sizingByBp: { [bp]: { widthMode, heightMode, widthCss, heightCss, flex, flexShrink, minWidth, maxWidth, minHeight, maxHeight, aspectRatio, overflow, alignHorizontal, alignVertical, pinEdges, injectMinZero } }, rowOverflowChecks }` | `deepFreeze(ir)` passes `Object.isFrozen` recursively |

### 1.4 Disjoint File-Ownership Matrix

| Owner Agent | Owned File(s) (Strictly Disjoint) | Forbidden Files |
|---|---|---|
| `Track-A-L0-Validator` | `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` | `l1`–`l5`, `src/index.js`, `src/ir/types.js`, `fixtures/` |
| `Track-B-L1-Positioning` | `compiler/src/layers/l1-positioning.js`, `compiler/tests/unit/l1-positioning.test.js` | `l0`, `l2`–`l5`, `src/index.js`, `src/ir/types.js`, `fixtures/` |
| `Track-C-L2-Components` | `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` | `l0`–`l1`, `l3`–`l5`, `src/index.js`, `src/ir/types.js`, `fixtures/` |
| `Track-D-L3-PositionMaker` | `compiler/src/layers/l3-position-maker.js`, `compiler/tests/unit/l3-position-maker.test.js` | `l0`–`l2`, `l4`–`l5`, `src/index.js`, `src/ir/types.js`, `fixtures/` |
| `Track-E-L4-Proportions` | `compiler/src/layers/l4-proportions.js`, `compiler/tests/unit/l4-proportions.test.js` | `l0`–`l3`, `l5`, `src/index.js`, `src/ir/types.js`, `fixtures/` |
| `Track-F-Independent-Tests` | `compiler/tests/unit/ir-contracts-independent.test.js` | ALL `src/layers/*.js` (must NEVER read implementation code) |
| `Track-G-Integration-Review` | `compiler/src/index.js` (`L0`–`L4` pipeline), `compiler/tests/integration/pipeline-l0-l4.test.js` | Individual layer unit tests; never alters `src/ir/types.js` |

---

## 2. Track A — Layer 0 Schema Loader & Semantic Validator (`src/layers/l0-validator.js`)

Export `validateLayer0({ appPath, pagePath, widgetsPath, appData, pageData, widgetsData, strict })` returning `{ ir: ValidatedIR | null, diagnostics }`. Execute checks in strict fail-fast order matching `schema/compiler-rules.md` §2.

1. **[L0-T1: Pre-parse byte limit, JSON parsing, and version gating]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: raw file paths or buffers; Output: parsed `{ app, page, widgets }` or abort diagnostics -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T1"`
   - Check file byte size via `fs.statSync(pagePath).size` (and pre-parse peek for `"maxFileBytes"` / explicit CLI cap) BEFORE `JSON.parse` on `page.<id>.json`; if exceeded emit `E_LIMIT_FILE_BYTES`.
   - Enforce `app.schemaVersion === "1.0"`, `page.schemaVersion === "1.0"`, and `widgets.registryVersion === "2.0.0"`; reject unsupported major versions with `E_SCHEMA_VERSION_UNSUPPORTED`.

2. **[L0-T2: Ajv Draft 2020-12 (`strict: true`) structural validation]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `{ app, page, widgets }`; Output: schema-validated objects -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T2"`
   - Compile `schema/widgets.schema.json`, `schema/app.schema.json`, and `schema/page.schema.json` using `Ajv2020` (`strict: true`, `allErrors: true`) + `ajv-formats` (`date-time`).
   - Reject unknown keys everywhere outside `extensions`, `attributes`, and `payload` with `E_SCHEMA_AJV_VALIDATION` (mapping Ajv `instancePath` into diagnostic `path`).

3. **[L0-T3: Limits enforcement (`limits.*`)]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `page.limits` + tree traversal; Output: limit diagnostics -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T3"`
   - Enforce optional `limits.maxNodes` (`E_LIMIT_NODES`), `limits.maxDepth` (`E_LIMIT_DEPTH`), `limits.maxDynamicDepth` (`E_LIMIT_DYNAMIC_DEPTH`), `limits.maxSignalChainDepth` (`E_LIMIT_SIGNAL_CHAIN`), and `limits.maxTransitionDepth` (`E_LIMIT_TRANSITION_DEPTH`).
   - Assert NO default `maxItems` or nesting cap is imposed on `repeat` nodes.

4. **[L0-T4: Global ID uniqueness, `_`-prefix reservation, and widget/variant/children rules]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `page.root` + `dynamic.views` + `componentReference.slots` + `responsiveLayouts` + `widgets.json`; Output: `idIndex` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T4"`
   - Check every node `id` across `root`, nested `children`, every `dynamic.views[v]` branch, and `componentReference.slots[s]` for global uniqueness (`E_ID_DUPLICATE`).
   - Reject any `_`-prefixed node `id` in input trees (`E_ID_RESERVED_PREFIX`), allowing `_bp_*` (`^_bp_[a-zA-Z0-9_-]+$`) ONLY inside `page.responsiveLayouts`.
   - Verify `node.widget` exists in `widgets.builtins` or `widgets.widgets` (`E_WIDGET_UNKNOWN`). When `node.variant` is non-empty, verify against `widgetDef.variants` or `widgets.shapes` (if `widgetDef.hasShapeSupport === true`) else `E_WIDGET_VARIANT_INVALID`.
   - Allow `children` ONLY when `widgetDef.isContainer === true` or `builtinDef.children === true`, and forbid `children` on `Dynamic` or `componentReference` (`E_WIDGET_CHILDREN_FORBIDDEN`).

5. **[L0-T5: `attributes` allowlist, `forbiddenAttributeKeys`, raw JS / unsafe URL blocking]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `node.attributes`, `setAttributes.attributes`, `navigation.url`, `app.assets`; Output: sanitized attribute checks -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T5"`
   - Verify every key in `node.attributes` (and `setAttributes.attributes`) exists in `widgets.widgets[w].attributes` (`E_ATTR_UNKNOWN_KEY`), does NOT appear in `forbiddenAttributeKeys` (`reference`, `events`, `actions`, `dimensions`, `element`, `target`, `id`, `htmlAttributes`, `attrs`, `typography`, `fill`, `stroke`, `shadow`, `css`, `style`, plus `function`-typed widget keys such as `onClose`, `onViewChange`, `onSubmit`, `onReset`, `onChange`, `onInput`, `onInvalid` -> `E_ATTR_FORBIDDEN_KEY`), and matches allowed value types or `{ "$bind" | "$template" | "$computed" | "$token" }` (`E_ATTR_TYPE_MISMATCH`).
   - Block raw JS payloads (`/^on[a-z]+/i` keys like `onclick`/`onerror`, `typeof val === 'function'`, `javascript:` / `vbscript:` / `data:text/html` in `attributes.href`/`src`/`link`, or `<script` / `eval(` / `new Function(` strings -> `E_ATTR_RAW_JS_FORBIDDEN`).
   - Validate `navigation.url` and `app.assets[*].src` against the `safeUrl` allowlist (`https:`, `http:`, `mailto:`, `tel:`, `/`, `./`, `../`, `#` -> `E_NAV_URL_UNSAFE`), and verify `navigation.routeId` exists in `app.routes` (`E_NAV_ROUTE_UNKNOWN`).

6. **[L0-T6: `$token`, breakpoints, `componentReference` cycle check, and scope boundaries]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `app.json` + `page.json`; Output: `tokenIndex`, `scopeIndex` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T6"`
   - Resolve every `{ "$token": "<path>" }` (including `typography.preset` and theme overrides) via `src/utils/tokens.js` (`E_TOKEN_MISSING`, `E_TOKEN_TYPE_MISMATCH`).
   - Verify `app.defaultBreakpoint` exists in `app.breakpoints` (`E_BP_DEFAULT_MISSING`), every `responsive.<bp>` and `responsiveLayouts.<bp>` key exists in `app.breakpoints` (`E_BP_UNKNOWN`), and breakpoint `minWidth`/`maxWidth` ranges do not overlap or invert (`E_BP_RANGE_CONFLICT`). Also verify `responsiveLayouts.<bp>` does not reference duplicate or unknown widget IDs (`E_BP_REF_DUPLICATE`, `E_BP_REF_UNKNOWN`).
   - Verify `componentReference.name` exists in `app.components` (`E_COMP_UNKNOWN`), `componentReference.slots` keys exist in `app.components[name].slots` (`E_COMP_SLOT_UNKNOWN`), and run DFS over component manifests via `src/utils/ast-cycles.js` (`E_COMP_CYCLE`).
   - Build `scopeIndex` partitioning scopes by root page, each `componentReference`, and each `repeat` template; verify `form.errorNodeId`, `form.helperNodeId`, `form.errorSummaryId`, `a11y.labelFor`, `a11y.describedBy`, `repeat.emptyStateNodeId`, and action `target` resolve within the SAME scope (`E_SCOPE_TARGET_NOT_FOUND` or `E_SCOPE_CROSS_BOUNDARY`).

7. **[L0-T7: Bindings, templates, form regex/state, `Dynamic` enum parity, and `Table` / `hug` checks]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `dataModel`, `states`, `form`, `dynamic`, `Table`, `sizing`; Output: semantic diagnostics -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T7"`
   - Validate `$bind` roots (`data.*`, `state.*`, `item.*`/`<itemAlias>.*`, `index`/`<indexAlias>`, `event.*` -> `E_BIND_ROOT_INVALID`) and `$template` `{dotted.path}` syntax (`E_TEMPLATE_SYNTAX_INVALID`) via `src/utils/path.js`.
   - Validate `form.invalidState` points to a `boolean` entry in `states` (`E_FORM_INVALID_STATE_TYPE`) and `form.rules.pattern` compiles via `new RegExp()` (`E_FORM_REGEX_INVALID`).
   - Validate `Dynamic.state` points to an `enum` entry in `states` (`E_DYN_STATE_NOT_ENUM`) whose `values` match `Object.keys(dynamic.views)` 1:1 (`E_DYN_VIEWS_MISMATCH`), standalone `Dynamic.defaultView` exists in `dynamic.views` (`E_DYN_DEFAULT_VIEW_MISSING`), and `switchView.view` exists on target `Dynamic` (`E_DYN_VIEW_UNKNOWN`).
   - Validate `Table` bound to an object array in `dataModel` declares `dataColumns` (`E_TABLE_DATACOLUMNS_REQUIRED`).
   - Validate `hug` against `widgetDef.supportsHugWidth` / `widgetDef.supportsHugHeight` (`E_HUG_UNSUPPORTED` only when `false` in `widgets.json`; note `Banner` has `supportsHugHeight: true` in `widgets.json` and maps to `size: "auto"`).

8. **[L0-T8: Visibility conflicts, static DFS cycle detection, and a11y/signal warnings]** -> `Track-A-L0-Validator` -> `compiler/src/layers/l0-validator.js`, `compiler/tests/unit/l0-validator.test.js` -> Input: `states`, `stateBindings`, `stateWatchers`, `signals`, `reactions`, `events`, `lifecycle`, `a11y`; Output: `ValidatedIR` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l0-validator.test.js -t "L0-T8"`
   - Validate `stateBindings.*`, `stateWatchers[].state`, state-mutation actions, and `if.when` against declared `states` keys and compatible value types (`E_STATE_UNKNOWN`, `E_STATE_TYPE_MISMATCH`).
   - Reject `show`/`hide`/`toggle` targeting any node with `stateBindings.visible` (`E_STATE_VISIBILITY_CONFLICT`).
   - Run static DFS via `src/utils/ast-cycles.js` over directed dependency graphs:
     - `emitSignal -> reactions -> emitSignal` -> `E_CYCLE_SIGNAL`
     - `stateWatchers -> setState/toggleState/incrementState/decrementState/resetState -> stateWatchers` -> `E_CYCLE_STATE_WATCHER`
     - Combined signal <-> state watcher feedback loops -> `E_CYCLE_SIGNAL_WATCHER_COMBINED`
   - Emit non-blocking warnings: `W_A11Y_MISSING_LABEL` (`Input`/icon-only `Button` missing label), `W_A11Y_MISSING_ALT` (non-decorative `Image` missing `alt`), `W_A11Y_HEADING_SKIPPED`, `W_A11Y_ORDER_DIVERGENCE`, `W_SIGNAL_UNUSED`, `W_SIGNAL_NO_REACTIONS`, `W_SIGNAL_NO_EMITTER` (ignoring `emittedFromLogic: true`). Freeze `ValidatedIR` with `deepFreeze`.

---

## 3. Track B — Layer 1 Positioning Mapper (`src/layers/l1-positioning.js`)

Export `runPositioning(validatedIr, options)` returning `{ ir: PositionedIR, diagnostics }`.

1. **[L1-T1: Derive `relativeBounds`, parent `contentBox`, and `Dynamic` view mapping]** -> `Track-B-L1-Positioning` -> `compiler/src/layers/l1-positioning.js`, `compiler/tests/unit/l1-positioning.test.js` -> Input: `ValidatedIR`; Output: cloned tree with `node._l1.relativeBounds` and `node._l1.contentBox` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l1-positioning.test.js -t "L1-T1"`
   - Root node: compute relative to `page.canvas`: `x = bounds.x / canvas.width`, `y = bounds.y / canvas.height`, `width = bounds.width / canvas.width`, `height = bounds.height / canvas.height` (`relativeTo: 'canvas'`).
   - Child node (and each `Dynamic` view root using the `Dynamic` node as parent): compute `contentBox` from `parent.bounds` minus merged `layout.padding` (`pcx = parent.bounds.x + pad.left`, `pcy = parent.bounds.y + pad.top`, `pcw = parent.bounds.width - pad.left - pad.right`, `pch = parent.bounds.height - pad.top - pad.bottom`) and store `relativeBounds` in `node._l1` (`relativeTo: parent.id`). Never mutate `page.root` raw fields or persist `relativeBounds` into JSON.

2. **[L1-T2: Per-breakpoint `responsiveBoxes` derivation]** -> `Track-B-L1-Positioning` -> `compiler/src/layers/l1-positioning.js`, `compiler/tests/unit/l1-positioning.test.js` -> Input: `node.responsive.<bp>` + `app.breakpoints[bp].canvas`; Output: `node._l1.responsiveBoxes[bp]` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l1-positioning.test.js -t "L1-T2"`
   - For each breakpoint `bp` in `app.breakpoints` where `node.responsive?.[bp]?.bounds` (or parent `responsive?.[bp]?.bounds` / `layout.padding`) is declared, shallow-merge `responsive.<bp>.bounds` and `responsive.<bp>.layout.padding` over base node values and recompute `relativeBounds` and `contentBox` against `app.breakpoints[bp].canvas` (root) or parent breakpoint `contentBox` (children). Nodes omitting `responsive.<bp>.bounds` do not synthesize stale desktop pixel boxes against mobile canvas widths.

3. **[L1-T3: Containment & non-`Stack` sibling overlap checks]** -> `Track-B-L1-Positioning` -> `compiler/src/layers/l1-positioning.js`, `compiler/tests/unit/l1-positioning.test.js` -> Input: `PositionedIR` boxes + `verification.tolerancePx` (default `1`) / `allowOverflow`; Output: containment & overlap diagnostics -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l1-positioning.test.js -t "L1-T3"`
   - Check child bounds stay within parent `contentBox` (or `canvas` for root, or `Dynamic` box for view roots) within `tolerancePx` (`1px` default; skipped if `verification.allowOverflow === true`), emitting `W_CONTAINMENT_CANVAS_OVERFLOW`, `W_CONTAINMENT_PARENT_OVERFLOW`, or `W_CONTAINMENT_DYNAMIC_OVERFLOW`. Per-breakpoint containment and sibling overlap checks run ONLY when `responsive.<bp>.bounds` is declared on the node/parent context (matching `schema/compiler-rules.md` §3 and preventing false `W_CONTAINMENT_*` warnings on `page.login.json` / `page.users.json` mobile breakpoints where children omit `responsive.mobile.bounds`).
   - For non-`Stack` containers, check sibling pairs for AABB intersection when siblings lack distinct `zIndex` values -> emit `W_SIBLING_OVERLAP`.

4. **[L1-T4: Declared `layout` vs child `bounds` cross-check & `hug` bounds check]** -> `Track-B-L1-Positioning` -> `compiler/src/layers/l1-positioning.js`, `compiler/tests/unit/l1-positioning.test.js` -> Input: parent `layout` + child `bounds` + `sizing`; Output: frozen `PositionedIR` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l1-positioning.test.js -t "L1-T4"`
   - Cross-check declared `layout.direction`, `gap`, `alignItems`, and `justifyContent` against child `bounds` within `2px` default tolerance (`W_LAYOUT_MISMATCH`); for `space-between` / `space-around` / `space-evenly`, verify `actualGap >= effectiveGap`.
   - When `sizing.width === "hug"` or `sizing.height === "hug"` and declared `bounds` differs from computed content size by `> tolerancePx`, emit `W_HUG_BOUNDS_MISMATCH` (promoted to error in `--strict`). Freeze `PositionedIR`.

---

## 4. Track C — Layer 2 Component Understander (`src/layers/l2-components.js`)

Export `resolveComponents(positionedIr, options)` returning `{ ir: ResolvedIR, diagnostics }`.

1. **[L2-T1: Resolve widgets, builtins, `componentReference`, `Button` variant, and `defaultReturnReference`]** -> `Track-C-L2-Components` -> `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` -> Input: `PositionedIR` + `widgets.json` + `app.components`; Output: `node._l2` identity & Framework call metadata -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js -t "L2-T1"`
   - Classify each node `kind`: `'builtin'` (`Group`), `'componentRef'` (when `node.componentReference` is set — attach `app.components[name]` metadata, `props`, and `slots` without flattening), or `'widget'` (all 32 `widgets.json` entries including `Row`, `Column`, `Grid`, `Stack`, `Dynamic`, `Loader`).
   - Resolve `variant`: if `node.variant` is empty/omitted, use `widgetDef.defaultVariant || widgetDef.safePadding?.defaultShape || 'rectangle'` (explicitly fixing `Button`'s empty `defaultVariant: ""` -> `'rectangle'`).
   - Record `createMethod`, `isContainer`, `containerMethod` (`'append'` for 10 containers, `'content'` for `Card`/`Dialog`), `defaultReturnReference` (9 widgets in `widgets.json`), `hasShapeSupport`, and `safePaddingEntry`.

2. **[L2-T2: `eventsVsActions` routing & delegated `Input` check]** -> `Track-C-L2-Components` -> `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` -> Input: `node.events` + `widgetDef.eventsVsActions`; Output: `node._l2.eventsVsActions` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js -t "L2-T2"`
   - Map each declared `node.events` key through `widgetDef.eventsVsActions` (`Input`/`Textarea` `input -> actions.input`, `keydown -> actions.keyDown`, etc.; `Form` `mixed` 5 keys `submit`/`reset`/`change`/`input`/`invalid`; default `events.<name>`).
   - Detect `Input` with delegated `attributes.type` in `['textarea', 'select', 'checkbox', 'radio']` so `resolvedAttributes` tracks the delegated widget metadata.

3. **[L2-T3: `supportedInteractionStates` vs CSS/ARIA fallback split]** -> `Track-C-L2-Components` -> `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` -> Input: `node.interactionStates` + `widgetDef.supportedInteractionStates`; Output: `node._l2.interactionStateSplit` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js -t "L2-T3"`
   - Partition keys of `node.interactionStates` into `frameworkStates` (present in `widgetDef.supportedInteractionStates`, i.e. all 6 `hover`, `active`, `focus`, `disabled`, `invalid`, `selected` on the 23 shaped widgets) and `cssFallbackStates` (non-shaped widgets such as `Text`, `Banner`, `Loader`, `Form`, `Row`, `Column`, `Grid`, `Stack`, `Dynamic`).
   - Never drop any state; emit `W_STATE_UNSUPPORTED` only if a declared state override cannot be represented by either Framework `states` or CSS/ARIA.

4. **[L2-T4: Typography support split (3 widget classes + inner form selectors)]** -> `Track-C-L2-Components` -> `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` -> Input: `node.typography` + resolved `$token` presets; Output: `node._l2.typographySplit` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js -t "L2-T4"`
   - Expand `{ "$token": "typography.<path>" }` and `{ preset, ...overrides }` into concrete resolved typography fields.
   - Partition into `{ processMethodProps, cssFallbackProps, innerSelectors }`:
     - `Text`: route 8 props (`fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign`, `textTransform`, `fontStyle`) to `processMethodProps`; route `color` to `resolvedAttributes.fill` (never `Text.processTypography`).
     - The exact 10 non-`Text` widgets that declare `typography` in `widgets.json` AND implement `processTypography()` (`Button`, `Card`, `Table`, `Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, `Link`, `List`): route `fontSize`, `fontWeight`, `fontFamily`, `color`, `letterSpacing` to `processMethodProps`, and `lineHeight`, `textAlign`, `textTransform`, `fontStyle` to `cssFallbackProps`. For `Input`/`Textarea`/`Select`/`Checkbox`/`Radio`, attach verified `innerSelectors` (`.fw-input__field`, `.fw-input__label`, `.fw-textarea__field`, `.fw-textarea .fw-input__field`, `.fw-textarea .fw-input__label`, `.fw-select__field`, `.fw-select__label`, `.fw-checkbox__text`, `.fw-checkbox__group-label`, `.fw-radio__text`, `.fw-radio__group-label`).
     - 7 schema-`typography` widgets lacking `processTypography()` (`Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, `Footer`): route ALL typography properties to `cssFallbackProps` with verified content selectors (`.fw-dialog__content`, `.fw-accordion__summary`/`.fw-accordion__body`, `.fw-nav__content`, `.fw-header__content`, `.fw-main__content`, `.fw-section__content`, `.fw-footer__content`).
     - Non-`typography`-attribute widgets (`Image`, `Banner`, `Loader`, `Progress`, `Meter`, `Video`, `Audio`, `Canvas`, `Row`, `Column`, `Grid`, `Stack`, `Dynamic`, `Form`): route ALL typography properties to `cssFallbackProps` on the widget host (never pass `attributes.typography` to `UI.create*`, which fails `ErrorHandler.validateAttributes`).

5. **[L2-T5: Default fills warning, `TEXT_HREF_NON_ANCHOR`, and `Table` row length check]** -> `Track-C-L2-Components` -> `compiler/src/layers/l2-components.js`, `compiler/tests/unit/l2-components.test.js` -> Input: `node.style`, `node.attributes`, `widgetDef`; Output: frozen `ResolvedIR` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l2-components.test.js -t "L2-T5"`
   - If `widgetDef.hasShapeSupport === true`, `node.style?.fill` is omitted, and `widgetDef.defaultFill` is non-neutral (string `#2563eb` on the 15 primary-fill widgets rather than neutral `{ light, dark }`), emit warning `DEFAULT_FILL_APPLIED` (never silently patch `style.fill`).
   - If `node.widget === "Text"` and `node.attributes?.href` is present, emit warning `TEXT_HREF_NON_ANCHOR`.
   - If `node.widget === "Table"` and `Array.isArray(node.attributes?.data)` with `Array.isArray(node.attributes?.headers)`, warn `W_TABLE_ROW_LENGTH` if any static row length !== `headers.length`. Freeze `ResolvedIR`.

---

## 5. Track D — Layer 3 Position Maker (`src/layers/l3-position-maker.js`)

Export `makePositions(resolvedIr, options)` returning `{ ir: LayoutIR, diagnostics }`.

1. **[L3-T1: `Group` lowering to inferred `Row`/`Column`/`Grid`/`Stack` wrapper]** -> `Track-D-L3-PositionMaker` -> `compiler/src/layers/l3-position-maker.js`, `compiler/tests/unit/l3-position-maker.test.js` -> Input: `ResolvedIR`; Output: `Group` nodes replaced by inferred wrapper nodes -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l3-position-maker.test.js -t "L3-T1"`
   - When `node.widget === "Group"`, inspect child `bounds`: overlapping children -> `'Stack'`; aligned 2D rows+columns (>= 2x2) -> `'Grid'`; monotonic horizontal flow -> `'Row'`; monotonic vertical flow -> `'Column'` (emit `W_GROUP_INFER_FALLBACK` if ambiguous and default to `'Column'`).
   - Replace `Group` with `{ id: node.id, wrapperId: "_<kind>_<n>", originalGroupId: node.id, isCompilerWrapper: true, widget: inferredKind, layout: effectiveLayout, bounds: node.bounds, children }` so Layer 5 stamps `data-compiler-wrapper="<wrapperId>"` while preserving `originalGroupId` on `data-antidom-id`.

2. **[L3-T2: Inferred `gap`/`padding` & shaped container `safePadding` subtraction]** -> `Track-D-L3-PositionMaker` -> `compiler/src/layers/l3-position-maker.js`, `compiler/tests/unit/l3-position-maker.test.js` -> Input: container nodes + `widgets.shapeSafePadding`; Output: `node._l3.effectiveLayout`, `innerFlowPadding`, `safePaddingSubtracted` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l3-position-maker.test.js -t "L3-T2"`
   - On `Group` and containers missing `layout.gap` or `layout.padding`, infer `gap` from adjacent child deltas and `padding` from child bounding box vs container `bounds`.
   - For shaped containers (`widgetDef.hasShapeSupport && widgetDef.isContainer`) with explicit `layout.padding`, resolve `safePad` from `widgets.shapeSafePadding[shape]` (`fixed` values like `rectangle: { top: 10, right: 20, bottom: 10, left: 20 }`, or `formula` scaled from node `bounds`), compute `innerFlowPadding[edge] = Math.max(0, specPad[edge] - safePad[edge])`, and emit `W_SAFE_PADDING_CLIP` if any `specPad[edge] < safePad[edge]`. Record `safePaddingSubtracted` so Emitter neutralizes `ShapedCard.render()`'s `resolveEffectiveSafePadding` overwrite.

3. **[L3-T3: `Stack` child layer metadata & `responsiveLayouts` skeleton lowering]** -> `Track-D-L3-PositionMaker` -> `compiler/src/layers/l3-position-maker.js`, `compiler/tests/unit/l3-position-maker.test.js` -> Input: `Stack` children + `page.responsiveLayouts`; Output: frozen `LayoutIR` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l3-position-maker.test.js -t "L3-T3"`
   - For `Stack` nodes, attach `node._l3.stackLayers` mapping each child `id` to `{ zIndex, alignHorizontal, alignVertical, pinEdges }` metadata.
   - Normalize `page.responsiveLayouts.<bp>` placement trees into `node._l3.responsiveLayoutSkeletons`, validating that every `{ ref }` targets an existing non-`Group` or preserved-`Group` ID at most once per breakpoint and every layout wrapper carries a `^_bp_` ID with `widget` in `['Row', 'Column', 'Grid', 'Stack']`. Freeze `LayoutIR`.

---

## 6. Track E — Layer 4 Proportions Engine (`src/layers/l4-proportions.js`)

Export `computeProportions(layoutIr, options)` returning `{ ir: SizedIR, diagnostics }`.

1. **[L4-T1: Category sizing defaults & per-breakpoint shallow merge]** -> `Track-E-L4-Proportions` -> `compiler/src/layers/l4-proportions.js`, `compiler/tests/unit/l4-proportions.test.js` -> Input: `LayoutIR`; Output: `node._l4.sizingByBp` base modes -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l4-proportions.test.js -t "L4-T1"`
   - Apply category defaults when `sizing.width` / `sizing.height` are omitted:
     - Root node: `width: 'fill'`, `height: 'hug'`, `minHeight: '100vh'` (on `app.defaultBreakpoint`), `flexShrink: 0`.
     - Containers (`Row`, `Column`, `Grid`, `Stack`, `Card`, `Dialog`, `Form`, `Nav`, `Header`, `Main`, `Section`, `Footer`): `width: 'fill'`, `height: 'hug'`.
     - Non-replaced leaves (`Text`, `Link`): `width: 'hug'`, `height: 'hug'`, `flexShrink: 0`.
     - Fixed/replaced/data widgets (`Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, `Button`, `Table`, `Progress`, `Meter`, `Banner`, `Loader`, `Image`, `Video`, `Audio`, `Canvas`, `Accordion`, `List`): `width: 'fixed'`, `height: 'fixed'`, `flexShrink: 0`.
   - Shallow-merge `node.responsive.<bp>.sizing` over base `sizing` for every breakpoint in `app.breakpoints`; treat explicit `null` on `minWidth`, `maxWidth`, `minHeight`, `maxHeight`, or `aspectRatio` as clearing the inherited constraint.

2. **[L4-T2: `percent` conversion, `flexShrink`, `injectMinZero`, `pinEdges`, and `min/max` check]** -> `Track-E-L4-Proportions` -> `compiler/src/layers/l4-proportions.js`, `compiler/tests/unit/l4-proportions.test.js` -> Input: `sizingByBp` + `node._l1.contentBox`; Output: CSS-ready sizing values + `pinEdges` objects -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l4-proportions.test.js -t "L4-T2"`
   - Compute `percent` against parent `contentBox` (`bounds - mergedPadding`) for each breakpoint (`widthCss`, `heightCss`).
   - Compute `flexShrink`: default `0` for `fixed`/`hug`, `1` for `fill`/`flex`, honoring explicit `0 | 1` overrides.
   - Set `injectMinZero: { minWidthZero: true, minHeightZero: true }` whenever a child has `sizing.flex >= 1` (`flex` / `fill`) or `overflow` includes `'auto'` or `'scroll'`.
   - Convert `sizing.pinEdges` (`string[]` like `["top", "right"]`) into plain object `{ top: true, right: true }` matching `Stack.js` `_applyChildLayerOpts`.
   - Check `minWidth > maxWidth` or `minHeight > maxHeight` -> emit `W_MIN_MAX_CONFLICT`.

3. **[L4-T3: Non-wrapping `Row` overflow check across all breakpoints]** -> `Track-E-L4-Proportions` -> `compiler/src/layers/l4-proportions.js`, `compiler/tests/unit/l4-proportions.test.js` -> Input: `Row` nodes across every `bp`; Output: frozen `SizedIR` + `rowOverflowChecks` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/l4-proportions.test.js -t "L4-T3"`
   - For every `Row` (and `Column` switched to `direction: "row"` in `responsive.<bp>`) where `wrap !== true`, sum child `fixed`/`hug` (`flexShrink === 0`) widths + `(childCount - 1) * effectiveGap` and compare against parent `contentBox.width` for that breakpoint.
   - If sum exceeds parent content width, record in `node._l4.rowOverflowChecks` and emit `W_ROW_OVERFLOW` (promoted to error in `--strict` mode). Freeze `SizedIR`.

---

## 7. Track F (Independent Black-Box Tests), Track G (Integration & Review), Subagent Briefs & Exit Gate

### 7.1 Track F — Independent Black-Box Contract Tests

`Track-F-Independent-Tests` MUST NOT read `src/layers/l0-validator.js` through `l4-proportions.js`. Author assertions strictly from `schema/compiler-rules.md`, `00-MASTER-PLAN.md` (§4.1–§4.2), `src/ir/types.js`, `src/diagnostics.js`, and `tests/fixtures/`.

1. **[F-T1: Frozen IR contract & immutability suite]** -> `Track-F-Independent-Tests` -> `compiler/tests/unit/ir-contracts-independent.test.js` -> Input: `tests/fixtures/valid/*.json`, `tests/fixtures/invalid/*.json`, exported layer functions; Output: black-box Vitest contract suite -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit/ir-contracts-independent.test.js`
   - Assert recursive `Object.isFrozen()` on every node and `_l1`/`_l2`/`_l3`/`_l4` metadata object returned by L0–L4.
   - Assert deep equality of input `{ app, page, widgets }` before and after L0–L4 execution (`relativeBounds` NEVER added to input JSON).
   - Assert exact diagnostic codes across all negative fixtures (`E_LIMIT_FILE_BYTES`, `E_SCHEMA_AJV_VALIDATION`, `E_ID_RESERVED_PREFIX`, `E_ATTR_FORBIDDEN_KEY`, `E_ATTR_RAW_JS_FORBIDDEN`, `E_STATE_VISIBILITY_CONFLICT`, `E_CYCLE_SIGNAL`, `E_CYCLE_STATE_WATCHER`, `E_CYCLE_SIGNAL_WATCHER_COMBINED`, `E_TABLE_DATACOLUMNS_REQUIRED`, `DEFAULT_FILL_APPLIED`, `TEXT_HREF_NON_ANCHOR`, `W_SAFE_PADDING_CLIP`, `W_ROW_OVERFLOW`).
   - Assert `Group` replacement preserves `originalGroupId` while assigning `_<kind>_<n>` `wrapperId`, `Button` empty variant resolves to `'rectangle'`, `Stack` `pinEdges` converts array -> plain object, and `--strict` promotes strict-eligible `W_*` codes to failure.

### 7.2 Track G — Integration & Code Review

1. **[G-T1: Wire `L0`–`L4` pipeline in `src/index.js`]** -> `Track-G-Integration-Review` -> `compiler/src/index.js`, `compiler/tests/integration/pipeline-l0-l4.test.js` -> Input: merged `l0`–`l4` modules; Output: `runCoreLayers(opts)` & `validateProject(opts)` returning `{ ir: SizedIR | null, diagnostics, passed }` -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/integration/pipeline-l0-l4.test.js`
   - Execute `L0 -> L1 -> L2 -> L3 -> L4`; abort immediately if `L0` produces any `severity === 'error'` diagnostic; accumulate diagnostics across `L1`–`L4`; promote strict warnings (`W_HUG_BOUNDS_MISMATCH`, `W_ROW_OVERFLOW`, `W_CONTAINMENT_PARENT_OVERFLOW`, `W_CONTAINMENT_CANVAS_OVERFLOW`, `W_CONTAINMENT_DYNAMIC_OVERFLOW`, `W_LAYOUT_MISMATCH`, `W_SIBLING_OVERLAP`) when `strict: true`.
   - Verify `schema/examples/app.json` + `page.login.json` and `page.users.json` produce frozen `SizedIR` with `0` `E_*` errors (`grp_9b5e2c` in `page.login.json` lowered to `Column` wrapper preserving `originalGroupId: "grp_9b5e2c"`; `users_panel` `Dynamic` views `idle`/`loading`/`error` positioned inside `users_panel` `contentBox`).

2. **[G-T2: Cross-layer code review & lint verification]** -> `Track-G-Integration-Review` -> `compiler/src/index.js`, `compiler/tests/integration/pipeline-l0-l4.test.js` -> Input: merged Phase 2 codebase; Output: Biome clean + full L0–L4 + Track F green pass -> Verify: `Set-Location D:\CODE\Html\Editor\compiler; npm run lint; npm run format:check; npx vitest run tests/unit tests/integration/pipeline-l0-l4.test.js`
   - Verify zero dead exports, zero circular imports between layers, zero `eval` / `innerHTML` / CV, and 100% alignment with `00-MASTER-PLAN.md` §4.1–§4.2.

### 7.3 Subagent Brief Templates (Tracks A–G)

Use this template when dispatching each Phase 2 subagent:

```text
Role: <Agent Name from §1.4>
Branch/Worktree: <Branch from §1.2>
Owned Files (edit ONLY these): <Owned File(s) from §1.4>
Forbidden Files: <Forbidden Files from §1.4>
Required Reading:
  1. D:\CODE\Html\Editor\schema\compiler-rules.md
  2. D:\CODE\Html\Editor\compiler\src\ir\types.js
  3. D:\CODE\Html\Editor\compiler\src\diagnostics.js
  4. D:\CODE\Html\Editor\compiler-plan\02-PHASE-CORE-LAYERS.md (Section <N>)
  [Tracks A–E only: D:\CODE\Html\Editor\widgets.json, schema\page.schema.json, schema\app.schema.json]
  [Track F ONLY: NEVER open or read src/layers/l0*.js through src/layers/l4*.js]
Tasks: <Exact Task IDs from §2–§7>
Verification (PowerShell 5.1):
  Set-Location D:\CODE\Html\Editor\compiler; npx vitest run <owned test file>; npm run lint
Report Back: Changed file paths, test pass count, and any cross-layer contract discrepancies.
```

### 7.4 Phase 2 Exit Gate

| Gate Check | Exact Command (Windows PowerShell 5.1) | Blocking Assertion |
|---|---|---|
| Unit & Independent Contract Tests | `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/unit` | Exit `0`; all L0–L4 unit tests + `ir-contracts-independent.test.js` pass (`Object.isFrozen` true) |
| L0–L4 Integration Pipeline | `Set-Location D:\CODE\Html\Editor\compiler; npx vitest run tests/integration/pipeline-l0-l4.test.js` | Exit `0`; `page.login.json` & `page.users.json` produce frozen `SizedIR` with `0` `E_*` errors |
| Lint & Formatting | `Set-Location D:\CODE\Html\Editor\compiler; npm run lint; npm run format:check` | Exit `0`; zero Biome lint or format errors across `src/` and `tests/` |
