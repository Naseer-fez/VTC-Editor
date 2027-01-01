# Phase 4: Verification, Regression & Release Gate Plan

Execution-ready Phase 4 implementation plan for Engine 2 (`D:\CODE\Html\Editor\compiler\`), covering pre-browser layout math (`yoga-layout`), real-browser verification (`playwright` without computer vision), WCAG contrast auditing (`contrast-auditor.js`), `verification-report.json` v1.0, golden snapshots, named historic dry-run bug-repro fixtures, Framework drift detection, `npm run check:all`, and the final release gate.

All contracts, file paths, diagnostic codes, and Framework APIs align 100% with `00-MASTER-PLAN.md`, `D:\CODE\Html\Editor\schema\compiler-rules.md`, `D:\CODE\Html\Editor\schema\page.schema.json`, `D:\CODE\Html\Editor\schema\app.schema.json`, `D:\CODE\Html\Editor\schema\widgets.schema.json`, `D:\CODE\Html\Editor\widgets.json`, and live `D:\CODE\Html\Framework\`.

---

## 1. Entry Criteria & Prerequisites

Phase 4 begins only after Phase 3 Exit Gate passes (`validate` and `compile` CLI functional, `Page.ui.js` deterministic and syntax-valid, `Page.logic.js` non-overwriting, `src\verify\harness.html` and `tests\golden\*.snap.js` committed).

- **[T4.0] Verify Phase 4 Dependencies & Chromium Binary (Install Approved)** -> `Verify-Playwright-Agent` -> `compiler/package.json` (read-only check; deps already declared in Phase 1 `package.json`, `npx playwright install chromium` ~150 MB approved for Phase 4 with optional `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` override) -> Input: `D:\CODE\Html\Editor\compiler\package.json` / Output: verified `yoga-layout` + `playwright` imports and Chromium executable availability -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node -e "import('yoga-layout').then(async y => { const Yoga = await y.loadYoga?.() ?? y.default; console.log('yoga-ok', Boolean(Yoga)); })"; npx playwright install chromium; if ($LASTEXITCODE -ne 0) { throw 'Playwright install failed' }`

---

## 2. Multi-Agent Workflow & Disjoint File Ownership

Phase 4 splits work across 5 specialized agents with strict disjoint file ownership. Agents never edit files outside their row; `src\verify\harness.html` (owned by Phase 3 `Emitter-CLI-Stub-Agent`) and `tests\golden\*.snap.js` (owned by Phase 3 `Emitter-Test-Review-Agent`) are consumed read-only.

### 2.1 Disjoint File-Ownership Matrix

| Agent Name | Owned File(s) | Consumed (Read-Only) Inputs |
|---|---|---|
| `Verify-Yoga-Agent` | `compiler/src/verify/yoga-verifier.js`, `compiler/tests/verify/yoga-verifier.test.js` | `src/ir/types.js`, `src/diagnostics.js`, `src/utils/tokens.js`, `SizedIR` |
| `Verify-Playwright-Agent` | `compiler/src/verify/playwright-verifier.js`, `compiler/src/verify/index.js`, `compiler/src/verify/report-schema.js` | `src/verify/harness.html`, `src/verify/yoga-verifier.js`, `src/verify/contrast-auditor.js`, `D:\CODE\Html\Framework\UI.js` |
| `Verify-Contrast-Agent` | `compiler/src/verify/contrast-auditor.js`, `compiler/tests/verify/contrast-auditor.test.js` | `app.json` (`themes`, `defaultTheme`), `src/diagnostics.js` |
| `Verify-Regression-Agent` | `compiler/tests/verify/browser-e2e.test.js`, `compiler/tests/verify/bug-repros.test.js`, `compiler/tests/verify/drift-check.test.js` | `src/index.js`, `src/verify/index.js`, `tests/golden/*.snap.js`, `tests/fixtures/**`, `D:\CODE\Html\Editor\scripts\generate-widgets.mjs`, `D:\CODE\Html\Editor\widgets.json`, `D:\CODE\Html\Editor\schema\widgets.schema.json` |
| `Release-Gate-Agent` | Read-only audit across all deliverables (`compiler/**`, `schema/**`, `D:\CODE\Html\Framework\`, `D:\CODE\Html\Editor\Docs\`) | `npm run check:all`, `verification-report.json` |

### 2.2 Phase 4 Multi-Agent Execution Graph

```mermaid
flowchart LR
    P3([Phase 3 Exit Gate<br/>L5 Emitter, CLI, harness.html, golden snaps]) --> T40[T4.0 Verify yoga-layout & Chromium]
    T40 --> YOGA[Verify-Yoga-Agent<br/>yoga-verifier.js]
    T40 --> CONTRAST[Verify-Contrast-Agent<br/>contrast-auditor.js]
    T40 --> REPORT[Verify-Playwright-Agent<br/>report-schema.js]

    YOGA --> PW[Verify-Playwright-Agent<br/>playwright-verifier.js + verify/index.js]
    CONTRAST --> PW
    REPORT --> PW

    PW --> REG[Verify-Regression-Agent<br/>browser-e2e, bug-repros, drift-check]
    REG --> GATE{Release-Gate-Agent<br/>npm run check:all<br/>unexecutedChecks == []}

    GATE -->|Pass| DONE([Release Approved])
    GATE -->|Fail| FIX[Targeted Layer/Emitter Fix + Named Repro Test]
    FIX --> GATE
```

---

## 3. Pre-Browser Yoga Layout Verifier (`src/verify/yoga-verifier.js`)

Runs deterministically in Node.js (WASM `yoga-layout`) **before** launching Chromium, catching flexbox sizing/overflow defects in milliseconds across every breakpoint in `app.json.breakpoints`.

### 3.1 `SizedIR` -> Yoga Node Mapping Rules

| `SizedIR` Property / Widget | Yoga API Mapping | Notes |
|---|---|---|
| `Column`, `Group`-lowered `_col_*`, page `root` (`Column`) | `YG.FLEX_DIRECTION_COLUMN` (`COLUMN_REVERSE` if `layout.reverse`) | Root initialized with `breakpoints[bp].canvas.width`; height fixed to `canvas.height` unless root `sizing.height === 'hug'` (`setMinHeight(viewport?.height ?? canvas.height)`). |
| `Row`, `Group`-lowered `_row_*` | `YG.FLEX_DIRECTION_ROW` (`ROW_REVERSE` if `layout.reverse`) | Non-wrapping `Row` (`wrap !== true`) runs overflow sum check against parent content width. |
| `Card`, `Form`, `Nav`, `Header`, `Main`, `Section`, `Footer`, `Dialog` | Container Yoga node (`COLUMN` default, `ROW` if `layout.direction === 'row'` / `Card` `left-right`/`right-left`) | `Card` `safePadding` subtracted per `node._l3.innerFlowPadding` and `safePaddingSubtracted`. |
| `Dynamic` | Container Yoga node evaluated separately per view in `Object.keys(node.dynamic.views)` | View root positioned relative to `Dynamic` bounds. |
| `Grid` / `Stack` | Bounding Yoga box (`width`/`height` from `sizingByBp[bp]`); child nodes skipped from 1D flex sum when `Stack` (`position: absolute` / layered) or checked per track when `Grid` | Avoids false-positive flex overflow errors on 2D `Grid` / layered `Stack`. |
| `layout.gap`, `rowGap`, `columnGap` | `setGap(Gutter.Row / Gutter.Column / Gutter.All, px)` | Resolved from `app.json.tokens` via `tokens.js`. |
| `layout.padding` / `_l3.innerFlowPadding` | `setPadding(Edge.Top / Right / Bottom / Left, px)` | Uses merged `responsive[bp].layout.padding ?? node.layout.padding`. |
| `layout.alignItems` | `start -> FLEX_START`, `end -> FLEX_END`, `center -> CENTER`, `stretch -> STRETCH`, `baseline -> BASELINE` | Exact match to Framework `FlexContainer.ALIGN_MAP`. |
| `layout.justifyContent` | `start -> FLEX_START`, `end -> FLEX_END`, `center -> CENTER`, `between`/`space-between -> SPACE_BETWEEN`, `around`/`space-around -> SPACE_AROUND`, `evenly`/`space-evenly -> SPACE_EVENLY` | Mirrors Framework `FlexContainer.JUSTIFY_MAP` (`between`, `around`, `evenly`, with `space-between`/`space-around`/`space-evenly` passing through via `JUSTIFY_MAP[key] \|\| justify.trim()`); `yoga-verifier.js` maps both forms. |
| `layout.wrap` | `true -> WRAP_WRAP`, else `WRAP_NO_WRAP` | Mirrors `layout.css`. |
| `sizingByBp[bp]` (`widthMode`/`heightMode`) | `fixed` -> `setWidth/Height(bounds)`; `hug` -> `setWidthAuto()/setHeightAuto()` (leaf nodes constrain intrinsic `bounds` when no text measurement exists); `fill` -> `setWidthPercent(100)` or `setFlexGrow(1)` on main axis; `flex` -> `setFlexGrow(flex)`; `percent` -> `setWidthPercent/HeightPercent(...)` | Applies `flexShrink` (`0` or `1`), `minWidth`, `maxWidth`, `minHeight`, `maxHeight`, `aspectRatio`, and `injectMinZero` (`min-width: 0` / `min-height: 0`). |

### 3.2 Yoga Verifier Tasks

- **[T4.1] Implement `src/verify/yoga-verifier.js`** -> `Verify-Yoga-Agent` -> `compiler/src/verify/yoga-verifier.js` -> Input: `{ sizedIr, app, options: { breakpoints?, tolerancePx?, relativeTolerance? } }` / Output: `{ passed, diagnostics, yogaDeltas }` (emitting `V_YOGA_DELTA` when computed Yoga rect vs `node.bounds`/`responsive[bp].bounds` exceeds `tolerancePx` (default `2`) and `relativeTolerance` (default `0.002`), honoring `verification.ignorePosition` / `ignoreSize`, and emitting `V_ROW_OVERFLOW` when non-wrapping `Row` children + gaps exceed parent content width; always calls `rootYogaNode.freeRecursive()` in `finally`) -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node -e "import('./src/verify/yoga-verifier.js').then(m => { if (typeof m.verifyYogaLayout !== 'function') throw 'Missing verifyYogaLayout'; })"`
- **[T4.2] Write Yoga Layout Unit & Overflow Tests** -> `Verify-Yoga-Agent` -> `compiler/tests/verify/yoga-verifier.test.js` -> Input: `schema/examples/app.json`, `page.login.json`, `page.users.json`, and synthetic non-wrapping `Row` overflow + `Dynamic` multi-view fixtures / Output: assertions covering all 3 breakpoints (`mobile`, `tablet`, `desktop`), `V_YOGA_DELTA`, `V_ROW_OVERFLOW`, `ignorePosition`/`ignoreSize`, and zero WASM node leaks across 50 repeated runs -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; npx vitest run tests/verify/yoga-verifier.test.js`

---

## 4. Real-Browser Playwright Verifier (`src/verify/playwright-verifier.js`, `src/verify/index.js`)

Per `00-MASTER-PLAN.md` §2.1 and `compiler-rules.md` §7, verification uses **zero computer vision (CV)**. All checks inspect real DOM nodes, CSS `getComputedStyle()`, `getBoundingClientRect()`, scroll dimensions, and runtime console/page errors inside headless Chromium.

### 4.1 Local Static Server & Harness Execution Model

1. Start an ephemeral `node:http` static server bound to `127.0.0.1:0` serving:
   - `/harness.html` (`compiler/src/verify/harness.html`)
   - `/out/<pageId>/Page.ui.js` and `/out/<pageId>/Page.logic.js` (compiled output compiled with `--verify-hooks` for verification)
   - `/Framework/...` mapped directly (read-only) to `D:\CODE\Html\Framework\` so `UI.js` and all 21 stylesheets in `COMPONENT_STYLESHEETS` resolve cleanly with valid MIME types (`application/javascript`, `text/css`, `text/html`).
2. Launch Playwright Chromium once per `verifyPage()` run; attach `page.on('console')` (`type === 'error'`) and `page.on('pageerror')` listeners capturing every runtime error into `V_RUNTIME_ERROR`.

### 4.2 Exhaustive Coverage Matrix (Every Breakpoint × Every `Dynamic` View × Every `repeat` State)

For each `bp` in `Object.keys(app.breakpoints)` (sorted by `breakpoints[bp].order`):
1. Set viewport via `await page.setViewportSize({ width: bpCfg.viewport?.width ?? bpCfg.canvas.width, height: bpCfg.viewport?.height ?? bpCfg.canvas.height })` and wait for `window.matchMedia` listeners + `requestAnimationFrame` settle.
2. **Base / Default State Pass**:
   - Inspect every expected node visible in `(bp, defaultViews, initial dataModel)` via `[data-antidom-id="<id>"]`.
3. **Every `Dynamic` View Pass**:
   - Enumerate all `Dynamic` nodes in `SizedIR` (including nested `Dynamic` branches). For each `(dynamicId, viewName)` in `Object.keys(node.dynamic.views)`:
     - Switch view via `await page.evaluate(({ id, view }) => window.__ANTIDOM_UI__.get(id).switchView(view), ...)` (or via `?__antidom_view=<id>:<view>` / `?__antidom_state=<state>:<value>` navigation fallback when testing query hooks).
     - Assert `document.querySelector('[data-antidom-id="' + dynamicId + '"]').dataset.dynamicView === viewName` and run full structural + visual checks on every node inside that active view branch.
4. **Every `repeat` Populated + Empty State Pass**:
   - Enumerate all `repeat` nodes in `SizedIR`:
     - **Populated state**: with `dataModel.<key>.initial` (non-empty), verify `[data-antidom-id="<templateId>"][data-repeat-key]` element count matches `initial.length`, every `data-repeat-key` is unique, and if `emptyStateNodeId` is set, its element is hidden (`hidden` / `display: none`).
     - **Empty state**: invoke `window.__ANTIDOM_UI__.setData(dataKey, [])`, wait 1 frame, verify `[data-antidom-id="<templateId>"][data-repeat-key]` count === `0`, and if `emptyStateNodeId` is declared, verify `[data-antidom-id="<emptyStateNodeId>"]` is visible in DOM with non-zero bounding box. Restore `initial` data afterward.

### 4.3 Structural & Visual Check Matrix

| Mode | Diagnostic Code | Exact Browser Assertion |
|---|---|---|
| `structural` \| `both` | `V_PRESENCE_MISSING` | Every node expected visible in active `(bp, view, repeatState)` resolves `document.querySelectorAll('[data-antidom-id="' + id + '"]').length >= 1`. |
| `structural` \| `both` | `V_PRESENCE_DUPLICATE` | Non-`repeat` node has `querySelectorAll('[data-antidom-id="' + id + '"]').length === 1` (catches Tier 2 `responsiveLayouts` reparenting leaks). |
| `structural` \| `both` | `V_CONTAINMENT_OVERFLOW` | Visible child `getBoundingClientRect()` stays within parent content box (`parentRect` minus padding) and canvas within `tolerancePx` (skipped if `verification.allowOverflow === true` or `overflow` is `scroll`/`auto`/`hidden`/`clip`). |
| `structural` \| `both` | `V_SIBLING_OVERLAP` | Non-`Stack` visible siblings inside same parent do not intersect by `> tolerancePx` unless they declare distinct `zIndex`. |
| `structural` \| `both` | `V_ROW_OVERFLOW` | Non-wrapping `Row` (`getComputedStyle(el).flexWrap === 'nowrap'`) satisfies `el.scrollWidth <= el.clientWidth + tolerancePx`. |
| `structural` \| `both` | `V_RUNTIME_ERROR` | Zero `console.error`, zero uncaught `pageerror`, zero failed `Framework` stylesheet loads (`status >= 400`). |
| `visual` \| `both` | `V_DELTA_EXCEEDED` | `deltaX`, `deltaY`, `deltaWidth`, `deltaHeight` between `getBoundingClientRect()` and `specBounds` (`responsive[bp].bounds ?? node.bounds`) <= `tolerancePx` (default `2`) AND `relativeDelta` <= `relativeTolerance` (default `0.002`), respecting `ignorePosition` / `ignoreSize`. |
| `visual` \| `both` | Typography check (`V_DELTA_EXCEEDED` / warning) | `getComputedStyle()` on text-bearing widgets (including `Text`, `Button`, `Input` `.fw-input__field`, and the 7 fallback widgets `Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, `Footer`) matches resolved `fontSize`, `fontWeight`, `fontStyle`, `textAlign`, `textTransform`, and `color`. |
| `visual` \| `both` | Screenshot capture | Captures `<outDir>/screenshots/<pageId>.<bp>.<view>.png` (`fullPage: true`) for every `(bp, view)` matrix entry. |

### 4.4 Playwright Verifier & Orchestrator Tasks

- **[T4.3] Implement `src/verify/playwright-verifier.js`** -> `Verify-Playwright-Agent` -> `compiler/src/verify/playwright-verifier.js` -> Input: `{ pagePath, appPath, widgetsPath, compiledDir, sizedIr, app, mode: 'structural' | 'visual' | 'both', options: { checkContrast?, tolerancePx?, relativeTolerance?, screenshotDir? } }` / Output: `{ breakpoints, errors, warnings, unexecutedChecks, nodeDeltas, screenshots }` covering every breakpoint, `Dynamic` view, and `repeat` populated + empty state -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node -e "import('./src/verify/playwright-verifier.js').then(m => { if (typeof m.runPlaywrightVerification !== 'function') throw 'Missing runPlaywrightVerification'; })"`
- **[T4.4] Implement `src/verify/index.js`** -> `Verify-Playwright-Agent` -> `compiler/src/verify/index.js` -> Input: CLI `verify` / programmatic `verifyPage(opts)` call / Output: compiles with `--verify-hooks` (into temp/target outDir), executes `verifyYogaLayout()` (`src/verify/yoga-verifier.js`), `runPlaywrightVerification()`, optional `auditContrast()`, and builds + Ajv-validates `VerificationReport` (`src/verify/report-schema.js`), writing `verification-report.json` when `--report` is provided -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node bin/antidom.js verify ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json --mode both --report .\tmp-login-report.json; if ($LASTEXITCODE -ne 0) { throw 'verify failed' }; Remove-Item .\tmp-login-report.json -ErrorAction SilentlyContinue`

---

## 5. Visual / Contrast Auditor (`src/verify/contrast-auditor.js`)

Active when `--contrast` / `verification.checkContrast === true` (and unit-tested standalone). Never uses CV or screenshot pixel scraping — computes WCAG 2.1 relative luminance directly from browser DOM `getComputedStyle()` values.

1. **Foreground Resolution**: Reads `getComputedStyle(el).color` on visible text-bearing nodes (`Text`, `Button`, `Link`, `Banner`, `Card`, `Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, `Footer`, `Table`, and inner form selectors `.fw-input__field`, `.fw-textarea__field`, `.fw-select__field`, `.fw-checkbox__text`, `.fw-radio__text`).
2. **Effective Background Resolution**:
   - Walks ancestor chain `[el, el.parentElement, ...]` collecting non-transparent `backgroundColor` layers and compositing `rgba(r, g, b, a)` over `#ffffff` (or `#0f172a` if dark root).
   - For `hasShapeSupport: true` hosts (`ShapedButton`, `ShapedCard`, `ShapedInput`, etc.), inspects rendered SVG `<path>`/`<rect>`/`<circle>`/`<polygon>` `fill` attribute / `getComputedStyle(shapeEl).fill` inside `.fw-shape__svg` so shape fills are never misread as `transparent`.
3. **WCAG AA / AAA Ratio Calculation**:
   - Computes relative luminance `L = 0.2126 * Rs + 0.7152 * Gs + 0.0722 * Bs` and `contrast = (Math.max(L1, L2) + 0.05) / (Math.min(L1, L2) + 0.05)`.
   - Default WCAG AA threshold: `>= 4.5` for normal text; `>= 3.0` for large text (`fontSize >= 24` px OR (`fontSize >= 18.67` px AND `fontWeight >= 700`)). Supports optional `level: 'AAA'` (`7.0` / `4.5`).
   - Emits `V_CONTRAST_FAIL` with `{ nodeId, breakpoint, theme, foreground, background, ratio, requiredRatio }`.
4. **Multi-Theme Sweep**:
   - Iterates `defaultTheme` (`app.json.defaultTheme ?? 'light'`) plus every key in `Object.keys(app.themes || {})` (e.g., `dark` in `schema/examples/app.json`), switching via `ui.setTheme(themeName)` (or `?__antidom_theme=<themeName>`) so `[data-theme="<name>"]` CSS variables (`--tok-*`) and Framework dark tokens are both audited.

- **[T4.5] Implement `src/verify/contrast-auditor.js`** -> `Verify-Contrast-Agent` -> `compiler/src/verify/contrast-auditor.js` -> Input: `{ page, app, breakpoint, uiHook }` / Output: `{ errors, warnings, checkedCount }` emitting `V_CONTRAST_FAIL` on failing AA/AAA pairs across all `app.json.themes` -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node -e "import('./src/verify/contrast-auditor.js').then(m => { if (typeof m.computeContrastRatio !== 'function' || typeof m.auditPageContrast !== 'function') throw 'Missing exports'; if (Math.abs(m.computeContrastRatio([0,0,0],[255,255,255]) - 21) > 0.01) throw 'Bad ratio math'; })"`
- **[T4.6] Write Contrast Auditor Unit & Theme Tests** -> `Verify-Contrast-Agent` -> `compiler/tests/verify/contrast-auditor.test.js` -> Input: synthetic RGB/RGBA compositing cases, large-vs-normal text thresholds (`3.0` vs `4.5`), SVG shape fill extraction, and `light` + `dark` theme switching on `app.json` / `page.login.json` / Output: passing Vitest assertions for pass and `V_CONTRAST_FAIL` fail cases -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; npx vitest run tests/verify/contrast-auditor.test.js`

---

## 6. `verification-report.json` v1.0 Schema & Generator (`src/verify/report-schema.js`)

Enforces exact `00-MASTER-PLAN.md` §4.3 and `compiler-rules.md` §7 contract using Ajv Draft 2020-12 (`strict: true`, `additionalProperties: false`).

### 6.1 Canonical Schema Definition

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://antidom.local/schemas/1.0/verification-report.schema.json",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schemaVersion",
    "pageId",
    "mode",
    "passed",
    "breakpoints",
    "errors",
    "warnings",
    "unexecutedChecks",
    "nodeDeltas"
  ],
  "properties": {
    "schemaVersion": { "const": "1.0" },
    "pageId": { "type": "string", "minLength": 1 },
    "mode": { "type": "string", "enum": ["structural", "visual", "both"] },
    "passed": { "type": "boolean" },
    "breakpoints": {
      "type": "array",
      "minItems": 1,
      "uniqueItems": true,
      "items": { "type": "string", "minLength": 1 }
    },
    "errors": { "type": "array", "items": { "$ref": "#/$defs/diagnostic" } },
    "warnings": { "type": "array", "items": { "$ref": "#/$defs/diagnostic" } },
    "unexecutedChecks": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["check", "reason"],
        "properties": {
          "check": { "type": "string", "minLength": 1 },
          "reason": { "type": "string", "minLength": 1 },
          "breakpoint": { "type": ["string", "null"] },
          "view": { "type": ["string", "null"] }
        }
      }
    },
    "nodeDeltas": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "id",
          "breakpoint",
          "view",
          "repeatKey",
          "rect",
          "specBounds",
          "deltaX",
          "deltaY",
          "deltaWidth",
          "deltaHeight",
          "relativeDelta",
          "passed"
        ],
        "properties": {
          "id": { "type": "string", "minLength": 1 },
          "breakpoint": { "type": "string", "minLength": 1 },
          "view": { "type": ["string", "null"] },
          "repeatKey": { "type": ["string", "null"] },
          "rect": { "$ref": "#/$defs/rect" },
          "specBounds": { "$ref": "#/$defs/rect" },
          "deltaX": { "type": "number" },
          "deltaY": { "type": "number" },
          "deltaWidth": { "type": "number" },
          "deltaHeight": { "type": "number" },
          "relativeDelta": { "type": "number", "minimum": 0 },
          "passed": { "type": "boolean" }
        }
      }
    }
  },
  "$defs": {
    "diagnostic": {
      "type": "object",
      "additionalProperties": false,
      "required": ["code", "severity", "layer", "nodeId", "breakpoint", "path", "message"],
      "properties": {
        "code": { "type": "string", "minLength": 1 },
        "severity": { "type": "string", "enum": ["error", "warning"] },
        "layer": { "type": "string", "enum": ["L0", "L1", "L2", "L3", "L4", "L5", "VERIFY"] },
        "nodeId": { "type": ["string", "null"] },
        "breakpoint": { "type": ["string", "null"] },
        "path": { "type": "string" },
        "message": { "type": "string", "minLength": 1 }
      }
    },
    "rect": {
      "type": "object",
      "additionalProperties": false,
      "required": ["x", "y", "width", "height"],
      "properties": {
        "x": { "type": "number" },
        "y": { "type": "number" },
        "width": { "type": "number", "minimum": 0 },
        "height": { "type": "number", "minimum": 0 }
      }
    }
  }
}
```

- **Release Gate Invariant**: `unexecutedChecks` MUST be `[]` (empty array) and `passed` MUST be `true` (`errors.length === 0`) for any release-ready `verification-report.json`. If Playwright, Yoga, a breakpoint, a `Dynamic` view, or a requested `--contrast` pass could not run, it is appended to `unexecutedChecks` and `passed` becomes `false` in release verification.

- **[T4.7] Implement `src/verify/report-schema.js`** -> `Verify-Playwright-Agent` -> `compiler/src/verify/report-schema.js` -> Input: raw verification findings (`pageId`, `mode`, `breakpoints`, `errors`, `warnings`, `unexecutedChecks`, `nodeDeltas`) / Output: `buildVerificationReport(...)` and Ajv `strict: true` `validateVerificationReport(report)` rejecting unknown keys or missing delta fields -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; node -e "import('./src/verify/report-schema.js').then(m => { const r = m.buildVerificationReport({ pageId: 'login', mode: 'structural', breakpoints: ['desktop'], errors: [], warnings: [], unexecutedChecks: [], nodeDeltas: [] }); if (!m.validateVerificationReport(r).valid) throw 'Invalid v1.0 report'; })"`

---

## 7. Regression Suite, Golden Snapshots & Named Bug-Repro Fixtures

### 7.1 Full Browser E2E & Golden Snapshot Verification (`tests/verify/browser-e2e.test.js`)

- **[T4.8] Implement Browser E2E & Golden Parity Suite** -> `Verify-Regression-Agent` -> `compiler/tests/verify/browser-e2e.test.js` -> Input: `schema/examples/app.json`, `page.login.json`, `page.users.json`, `tests/fixtures/valid/*.json`, `tests/fixtures/invalid/*.json`, and `tests/golden/*.snap.js` -> Output:
  1. Verifies `compilePage()` output for `login` and `users` matches `tests/golden/login.ui.snap.js` and `tests/golden/users.ui.snap.js` byte-for-byte.
  2. Executes full `verifyPage({ mode: 'both', checkContrast: true })` against `login` and `users` in real Chromium, asserting `report.schemaVersion === '1.0'`, `report.passed === true`, `report.unexecutedChecks.length === 0`, all 3 breakpoints (`mobile`, `tablet`, `desktop`) in `report.breakpoints`, all 3 `Dynamic` views (`idle`, `loading`, `error`) of `users_panel` exercised, and `nodeDeltas` populated with `passed: true`.
  3. Runs full positive/negative sweep over all `tests/fixtures/valid/*.json` (`0` `E_*` errors) and `tests/fixtures/invalid/*.json` (every canonical `E_*` and `W_*` code asserted).
  4. Exercises runtime `repeat` populated vs empty state (`items: []`), verifying `emptyStateNodeId` toggles visible cleanly and `Table` `dataColumns` projects object rows into 2D arrays.
  -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; npx vitest run tests/verify/browser-e2e.test.js`

### 7.2 Named Historic Dry-Run Bug-Repro Fixtures (`tests/verify/bug-repros.test.js`)

Every known discrepancy and historic dry-run failure class has a dedicated regression fixture and assertion in `compiler/tests/verify/bug-repros.test.js`:

| # | Historic Bug Class | Layer(s) | Exact Fixture & Assertion |
|---|---|---|---|
| 1 | `Group` wrapper losing original `Group.id` on `data-antidom-id` | L3 / L5 | Compile `page.login.json` (`grp_9b5e2c` `Group`); verify emitted DOM has `[data-antidom-id="grp_9b5e2c"]` carrying `data-compiler-wrapper="_col_1"` (never `_col_1` as `data-antidom-id`), and `ui.get('grp_9b5e2c')` returns the wrapper reference. |
| 2 | `Banner` with `sizing.height: "hug"` stuck at `175px` instead of `size: "auto"` | L5 | Compile fixture with `Banner` (`sizing.height: "hug"`); assert emitted `UI.createBanner('success', ...)` includes `size: 'auto'`, and real-browser `getBoundingClientRect().height !== 175` (renders with `.fw-banner--size-auto` `min-height: 64px` hug geometry). |
| 3 | `Button` with omitted `variant` crashing `Gateway.create` due to `defaultVariant: ""` | L2 / L5 | Compile fixture with `Button` omitting `variant`; assert L2 resolves `'rectangle'` (`safePadding.defaultShape`), emitted call is `UI.createButton('rectangle', ...)`, and real Chromium mount produces `0` `V_RUNTIME_ERROR` errors. |
| 4 | `Stack` `pinEdges` `string[]` rejected by `Stack.js` requiring plain object | L5 | Compile `Stack` fixture with child `sizing.pinEdges: ['top', 'right']`; assert emitted mount calls `stackRef.append(child, { pinEdges: { top: true, right: true }, ... })` and Chromium DOM renders `.fw-stack__item--pinned` with `top: 0px` and `right: 0px` without Framework `ErrorHandler` throw. |
| 5 | `Text` `typography.color` silently ignored without routing to `fill` | L5 | Compile `Text` fixture with `typography: { color: '#dc2626', fontSize: 18 }`; assert emitted `UI.createText` routes color to `fill` (not dropped by `Text.processTypography`) and Chromium `getComputedStyle(el).color === 'rgb(220, 38, 38)'`. |
| 6 | `Card` `safePadding` overwriting user padding or `setContent` wiping children | L3 / L5 | Compile `ShapedCard` fixture with explicit `layout.padding: { top: 32, right: 32, bottom: 32, left: 32 }` and 2 children (plus small-padding `specPad < safePad` case); assert `innerFlowPadding = max(0, specPad - safePad)` (`W_SAFE_PADDING_CLIP` on underflow), explicit `padding` / `useSafePadding` passed, and both children exist inside `.fw-card__body` (no `.setContent()` wipe). |
| 7 | `show`/`hide`/`toggle` mutating node bound to `stateBindings.visible` | L0 | Validate negative fixture where button `events.click.actions` targets `banner_1` with `{ action: 'show', target: 'banner_1' }` while `banner_1` defines `stateBindings.visible`; assert L0 rejects with `E_STATE_VISIBILITY_CONFLICT`. |
| 8 | Combined `signal` + `stateWatcher` infinite feedback cycle | L0 | Validate negative fixture where `stateWatchers` on `mode` emits `signalA`, and a node's `reactions.signalA` executes `setState` on `mode`; assert static DFS rejects with `E_CYCLE_SIGNAL_WATCHER_COMBINED`. |
| 9 | `Dialog` / `Nav` `typography` ignored without CSS fallback | L5 | Compile fixture with `Dialog` and `Nav` declaring `typography: { fontFamily: 'Georgia, serif', fontSize: 20, fontWeight: 700, color: '#0f172a' }`; assert `css-emitter.js` emits fallback rules targeting `.fw-dialog__content` / `.fw-nav__content` and real Chromium `getComputedStyle()` reflects `20px` and `700`. |

- **[T4.9] Implement Named Bug-Repro Test Suite** -> `Verify-Regression-Agent` -> `compiler/tests/verify/bug-repros.test.js` -> Input: 9 isolated fixtures covering cases #1–#9 above / Output: Vitest assertions testing L0 rejection (#7, #8) and L2/L3/L5 + real Chromium DOM verification (#1–#6, #9) -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; npx vitest run tests/verify/bug-repros.test.js`

### 7.3 Framework Drift Check (`tests/verify/drift-check.test.js`)

Ensures `D:\CODE\Html\Editor\widgets.json` never silently drifts out of sync with live `D:\CODE\Html\Framework\` exports or `D:\CODE\Html\Editor\schema\widgets.schema.json`.

- **[T4.10] Implement Framework Drift Check Test** -> `Verify-Regression-Agent` -> `compiler/tests/verify/drift-check.test.js` -> Input: `D:\CODE\Html\Editor\widgets.json`, `D:\CODE\Html\Editor\schema\widgets.schema.json`, `D:\CODE\Html\Framework\UI.js`, `ShapeRegistry.js`, `StrokeRegistry.js`, and all 32 `*Gateway.js` files / Output: read-only test that (1) validates `widgets.json` against `widgets.schema.json` with Ajv `strict: true`, (2) checks `registryVersion === '2.0.0'`, (3) verifies `ShapeRegistry.list()` (16 shapes), `StrokeRegistry.list()` (10 strokes), and every `UI.create<Name>` export (32 widgets) match `widgets.json` 1:1 with zero missing or extra widgets/attributes/defaultReturnReference flags, without mutating `widgets.json` or `Framework/` -> Verify: `Set-Location 'D:\CODE\Html\Editor\compiler'; npx vitest run tests/verify/drift-check.test.js`

---

## 8. `npm run check:all` & Final Release Gate Checklist

### 8.1 Canonical `npm run check:all` Pipeline

Defined in `D:\CODE\Html\Editor\compiler\package.json` using Node's `child_process.execSync` (shell-neutral, zero POSIX `&&`):
1. `npm run lint` -> `biome check src tests bin`
2. `npm run format:check` -> `biome format --check src tests bin`
3. `npm run test:unit` -> `vitest run tests/unit`
4. `npm run test:integration` -> `vitest run tests/integration`
5. `npm run test:verify` -> `vitest run tests/verify`

- **[T4.11] Execute Full `check:all` & Release Gate Audit** -> `Release-Gate-Agent` -> Read-only across `D:\CODE\Html\Editor\`, `D:\CODE\Html\Framework\`, and `D:\CODE\Html\Editor\Docs\` -> Input: completed Phase 1–4 deliverables + generated `verification-report.json` for `login` and `users` -> Output: signed release verdict (`PASS` / `FAIL`) -> Verify:
  ```powershell
  Set-Location 'D:\CODE\Html\Editor\compiler'
  npm run check:all
  if ($LASTEXITCODE -ne 0) { throw 'check:all failed' }
  node bin/antidom.js verify ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json --mode both --contrast --strict --report .\login-report.json
  if ($LASTEXITCODE -ne 0) { throw 'login release verify failed' }
  node bin/antidom.js verify ..\schema\examples\page.users.json --app ..\schema\examples\app.json --widgets ..\widgets.json --mode both --contrast --strict --report .\users-report.json
  if ($LASTEXITCODE -ne 0) { throw 'users release verify failed' }
  node -e "import('node:fs').then(fs => { for (const f of ['./login-report.json', './users-report.json']) { const r = JSON.parse(fs.readFileSync(f, 'utf8')); if (r.schemaVersion !== '1.0' || !r.passed || r.errors.length !== 0 || r.unexecutedChecks.length !== 0) throw 'Gate failed: ' + f; } console.log('RELEASE_GATE_PASSED'); })"
  ```

### 8.2 Final Release Gate Checklist (`Release-Gate-Agent`)

- [ ] `npm run check:all` exits `0` (`lint`, `format:check`, `test:unit`, `test:integration`, `test:verify`).
- [ ] `login-report.json` and `users-report.json` both validate against `verification-report.json` v1.0 schema with `passed: true`, `errors: []`, and `unexecutedChecks: []`.
- [ ] Every breakpoint (`mobile`, `tablet`, `desktop`), every `Dynamic` view (`idle`, `loading`, `error`), and `repeat` populated + empty states verified with `0` `V_PRESENCE_*` or `V_DELTA_EXCEEDED` errors.
- [ ] All 9 named historic dry-run bug-repro fixtures in `tests/verify/bug-repros.test.js` pass.
- [ ] `tests/verify/drift-check.test.js` passes with `0` Framework/registry drift against `D:\CODE\Html\Framework\`.
- [ ] Zero computer vision (CV), zero `eval`, zero `innerHTML`, and zero edits to `D:\CODE\Html\Framework\` or `D:\CODE\Html\Editor\Docs\` (verified via `git status` if tracked, or clean file audit).
- [ ] Temporary verification reports (`./login-report.json`, `./users-report.json`) cleaned up after gate verification.
