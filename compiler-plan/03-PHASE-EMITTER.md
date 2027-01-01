# Phase 3 — Layer 5 Emitter, Runtime & CLI (`03-PHASE-EMITTER.md`)

**Milestone:** Transform frozen `SizedIR` (output of Layer 4) into readable, deterministic ES module code (`Page.ui.js`), non-overwriting developer stubs (`Page.logic.js`), verification harness (`harness.html`), and CLI (`antidom`).
**Prerequisite:** Phase 2 Exit Gate passed (`l0-validator.js` through `l4-proportions.js` green; `SizedIR` frozen contract locked in `src/ir/types.js`).
**Hard Invariants:** Zero `astring`/Babel AST generators (use structured JS/CSS template builders in `src/utils/codegen-helpers.js` + optional `biome format --write`), zero `eval`/`new Function`, zero `innerHTML`/`outerHTML`/`document.write` (strictly `textContent`), LF (`\n`) line endings, and zero Framework mutations.

---

## 1. Multi-Agent Split & Disjoint File Ownership

Phase 3 runs 4 implementation agents in parallel against the frozen `SizedIR` and L5 internal module contracts, followed by fan-in to `Emitter-Test-Review-Agent`.

```mermaid
flowchart TD
  P2["Phase 2 Exit Gate<br/>(Frozen SizedIR + L0-L4)"] --> C["L5 Contract Lock<br/>(EmitResult + manifest + module signatures)"]
  C --> A1["Emitter-Core-Agent<br/>l5-emitter/index.js<br/>widget-emitter.js"]
  C --> A2["Emitter-Styles-Agent<br/>css-emitter.js<br/>responsive-runtime.js"]
  C --> A3["Emitter-Reactivity-Agent<br/>reactivity-runtime.js<br/>ui-runtime-template.js"]
  C --> A4["Emitter-CLI-Stub-Agent<br/>logic-stub-generator.js<br/>bin/antidom.js, src/index.js<br/>src/verify/harness.html"]
  A1 --> TR["Emitter-Test-Review-Agent<br/>tests/unit/l5-*.test.js<br/>tests/integration/compile-e2e.test.js<br/>tests/golden/*.snap.js"]
  A2 --> TR
  A3 --> TR
  A4 --> TR
  TR --> G3["Phase 3 Exit Gate<br/>(Determinism, Syntax, Non-Overwrite, XSS, CLI)"]
```

| Agent Name | Owned File(s) (Strictly Disjoint) | Primary Responsibility |
|---|---|---|
| `Emitter-Core-Agent` | `compiler/src/layers/l5-emitter/index.js`, `compiler/src/layers/l5-emitter/widget-emitter.js` | L5 orchestrator, deterministic ES module emission, real `UI.create*` calls, `Group` wrapper attributes, `componentReference` static imports & slot mounting |
| `Emitter-Styles-Agent` | `compiler/src/layers/l5-emitter/css-emitter.js`, `compiler/src/layers/l5-emitter/responsive-runtime.js` | `--tok-*` tokens & `[data-theme]` CSS, typography split + CSS fallbacks, 6 interaction states, Tier 1 `@media`, Tier 2 `window.matchMedia` DOM reparenting |
| `Emitter-Reactivity-Agent` | `compiler/src/layers/l5-emitter/reactivity-runtime.js`, `compiler/src/layers/l5-emitter/ui-runtime-template.js` | `eventsVsActions` uniform Option A wrapper, Tier 1–3 actions, `states`/`stateBindings`/`stateWatchers`/`signals`/`reactions`/`lifecycle`, `$bind`/`$template`/`$computed`/`repeat`/`Table` projection, `ui.*` API & `--verify-hooks` |
| `Emitter-CLI-Stub-Agent` | `compiler/src/layers/l5-emitter/logic-stub-generator.js`, `compiler/bin/antidom.js`, `compiler/src/index.js`, `compiler/src/verify/harness.html` | Non-overwriting `Page.logic.js` generator, `validate`/`compile`/`verify` CLI & exit codes, programmatic API wiring, Playwright blank HTML harness |
| `Emitter-Test-Review-Agent` | `compiler/tests/unit/l5-*.test.js`, `compiler/tests/integration/compile-e2e.test.js`, `compiler/tests/golden/*.snap.js` | Unit/integration/golden tests, determinism, `node --check`, non-overwrite, XSS, and Phase 3 exit gate audit |

### Cross-Module L5 Handoff Signatures (Frozen Before Parallel Fan-Out)

- `widget-emitter.js` exports `emitWidgetTree(sizedIr, ctx)` -> `{ declarationsCode, mountTreeCode, componentImports, manifestPartial }`
- `css-emitter.js` exports `emitPageStyles(sizedIr, ctx)` -> `{ cssText, themeNames }`
- `responsive-runtime.js` exports `emitResponsiveController(sizedIr, ctx)` -> `{ responsiveCode, hasTier2 }`
- `reactivity-runtime.js` exports `emitReactivityRuntime(sizedIr, ctx)` -> `{ reactivityCode, manifestPartial }`
- `ui-runtime-template.js` exports `assemblePageUiModule(parts, options)` -> `string` (complete `Page.ui.js` source with `\n` LF)
- `logic-stub-generator.js` exports `generateLogicStub(manifest, options)` -> `{ stubCode }`
- `l5-emitter/index.js` exports `emitLayer5(sizedIr, options)` -> `{ ir: EmitResult, diagnostics }` (never throws on normal emit; checks generated JS syntax via `new vm.SourceTextModule` or `node --check` helper if enabled, emitting `E_EMIT_SYNTAX_CHECK` on failure).

---

## 2. Codegen Core (`l5-emitter/index.js`, `widget-emitter.js`)

### 2.1 Deterministic ES Module Emission & Formatting

- [Task 3.1.1: Implement `l5-emitter/index.js` Orchestrator & Deterministic Ordering] -> Owner Agent: `Emitter-Core-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\index.js` -> Input/Output: Exports single-line `export const DEFAULT_FRAMEWORK_IMPORT = '../../Framework/UI.js';` (default relative specifier when running from `D:\CODE\Html\Editor\`; changeable in one line) and accepts frozen `SizedIR` + `{ frameworkImport = DEFAULT_FRAMEWORK_IMPORT, mode, verifyHooks, format }`, returning `{ ir: { uiCode, cssBlock, logicStubCode, logicCreated: false, manifest }, diagnostics }` -> Verify: `node --input-type=module -e "import { emitLayer5, DEFAULT_FRAMEWORK_IMPORT } from './src/layers/l5-emitter/index.js'; console.log(typeof emitLayer5 === 'function', DEFAULT_FRAMEWORK_IMPORT);" ; if ($LASTEXITCODE -ne 0) { exit 1 }`
  - **Determinism rules**:
    - Normalize all line endings to LF (`\n`); reject CRLF drift.
    - Traverse node trees in deterministic pre-order (`root` -> `children` array order -> `dynamic.views` sorted keys -> `componentReference.slots` sorted slot names -> `responsiveLayouts` sorted breakpoint keys).
    - Sort all order-agnostic object maps (`tokens`, `themes`, `states`, `dataModel`, `signals`, `reactions`, `handlers`, `computed`, CSS rule selectors, attribute keys) lexicographically before emission.
    - Use structured JS/CSS template builders from `src/utils/codegen-helpers.js` (zero `astring`, zero Babel, zero timestamp headers inside `Page.ui.js`).
    - When `options.format === true`, run `biome format --write <outFile>` only as a post-write pass in `compilePage` (`src/index.js`) if Biome is available, keeping unformatted template output already clean and readable.
    - Validate generated `uiCode` syntax before returning; on syntax error, attach diagnostic `E_EMIT_SYNTAX_CHECK`.

### 2.2 Real Framework API Emission (`widget-emitter.js`)

Every emitted widget instantiation MUST call the real Framework `UI.create<Widget>(variant, attributes, options)` exported by `D:\CODE\Html\Framework\UI.js` (never polyfills, never raw DOM substitutes for Framework widgets).

- [Task 3.2.1: Implement Real Framework `UI.create*` Emission & Normalization] -> Owner Agent: `Emitter-Core-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\widget-emitter.js` -> Input/Output: Emits JS creation statements for all 32 widgets + `Group` lowered wrappers + `componentReference` imports from `SizedIR` nodes -> Verify: `npx vitest run tests/unit/l5-widget-emitter.test.js`

Mandatory Framework emission rules verified against `Framework/` and `widgets.json`:

1. **`reference: false` & `autoAppend: false` Normalization**:
   - Pass `{ reference: false, autoAppend: false }` in the `options` (3rd) argument of EVERY `UI.create*(variant, attrs, options)` call (and never omit `reference: false`, normalizing all 9 widgets where `defaultReturnReference: true`: `Table`, `Row`, `Column`, `Grid`, `Stack`, `Dynamic`, `Link`, `Image`, `List`).
   - Do NOT pass `mountTarget` on individual child creations; instead, at the end of `mountPage(mountTarget, options)`, explicitly mount the root element (`const targetEl = resolveMountTarget(mountTarget); targetEl.appendChild(rootEl);`) so `Gateway._mountElement`'s `document.body` default never leaks orphan nodes during construction.
2. **Native Layout & Status Primitives (Zero Polyfills)**:
   - Emit native `UI.createRow`, `UI.createColumn`, `UI.createGrid`, `UI.createStack`, `UI.createDynamic`, and `UI.createLoader` calls using their verified Gateway schemas (`D:\CODE\Html\Framework\Components\Layout\*` and `Components\Status\LoaderGateway.js`).
   - For `Dynamic`: pass `{ defaultView: activeInitialView, views: { [viewName]: viewChildRef }, transition: node.transition }` (initializing `defaultView` from `states[node.dynamic.state].initial` when state-bound, or `node.dynamic.defaultView` when standalone).
3. **`Button` Explicit Variant Default**:
   - `ButtonGateway.js` sets `defaultVariant: ""`, causing `Gateway.create` to fail with `"variantType must be a non-empty string"` when omitted.
   - Always pass an explicit non-empty variant string as 1st argument: `node.variant || widgetDef.defaultVariant || widgetDef.safePadding?.defaultShape || 'rectangle'`.
4. **`Banner` `hug` Height & Fixed Size Mapping**:
   - `banner.css` defaults `--fw-banner-height: 175px` (`size: 'fixed'`).
   - When `node._l4.sizingByBp[defaultBp].heightMode === 'hug'` (i.e. `sizing.height === 'hug'`), emit `size: 'auto'` in `UI.createBanner` attributes (unless `attributes.size` is already `'auto'`).
   - When `bounds.height === 112` and `size` is unset, emit `size: 'compact'`; otherwise emit `dimensions` from `L4` when fixed.
5. **`Text` `typography.color` -> `attributes.fill` Split**:
   - `Text.processTypography()` handles 8 properties (`fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign`, `textTransform`, `fontStyle`) and ignores `color`; `Text.processFill()` sets `element.style.color`.
   - When `node.typography?.color` is present on `Text`, omit `color` from `attributes.typography` and emit `attributes.fill = resolvedColor` (preserving explicit `style.fill` gradient/color if already set).
   - When `node.a11y?.headingLevel` is present on `Text` without `attributes.tag`, emit `tag: "h" + headingLevel`.
6. **Container Mounting via `containerMethod` (`append` vs `content`)**:
   - Read `widgetDef.containerMethod` from `widgets.json`:
     - `containerMethod === 'append'` (`Row`, `Column`, `Grid`, `Stack`, `Form`, `Nav`, `Header`, `Main`, `Section`, `Footer`): pass `children: [...]` or call `parentRef.append(childRef)` in child order.
     - `containerMethod === 'content'` (`Card`, `Dialog`): pass `children: [childRef, ...]` in creation attributes OR call `parentRef.append(childRef)`. **NEVER** use `.setContent(...)` to mount child nodes because `Card.setContent()` / `Dialog.setContent()` replaces `.fw-card__body` / `.fw-dialog__content` instead of appending!
     - On `Card`: when `node.layout` has `alignItems`/`justifyContent`/`wrap` beyond Card's `{ direction, gap }`, or when `L3` computed `innerFlowPadding`, emit `useSafePadding: false` (or explicit `padding`) on `Card` as resolved by L3 so `ShapedCard.render()` does not clobber explicit padding, and mount an inner flow wrapper if needed.
7. **`Stack` `pinEdges` `string[]` -> Plain Object Translation**:
   - `page.schema.json` declares `sizing.pinEdges` as `string[]` (e.g. `["top", "right"]`), whereas `Stack.js` `_applyChildLayerOpts()` rejects arrays and requires `{ top: true, right: true }`.
   - Convert `sizing.pinEdges` array into `{ [edge]: true }` and mount into `Stack` via `stackRef.append(childRef, { pinEdges: pinObj, zIndex, alignHorizontal, alignVertical })`.
8. **`Group` Lowered Wrapper & Identity Stamps**:
   - For every node (including lowered `Group` wrappers where `node.isCompilerWrapper === true`), stamp `data-antidom-id` with `node.id` (which L3 preserved as `originalGroupId` for lowered `Group`s) via `identifiers` or `el.setAttribute('data-antidom-id', ...)`.
   - If `node.isCompilerWrapper === true`, also stamp `data-compiler-wrapper="<wrapperId>"` (e.g. `_row_1`, `_col_1`, `_grid_1`, `_stack_1`).
   - Emit `a11y` attributes (`ariaLabel`, `aria-labelledby`, `aria-describedby`, `aria-live`, `aria-hidden`, `role`, `tabIndex`) and `navigation` link attributes (`href`, `target`, `rel`) safely (validated against `safeUrl` in L0).
9. **`componentReference` Static Import, Props, Slots & Controller Wiring**:
   - Look up `app.components[node.componentReference.name]` (e.g. `{ file, props, slots }`).
   - Emit a static deterministic ESM import at the top of `Page.ui.js`: `import * as Comp_<SafeName> from '<resolvedFileSpecifier>';` (supporting `mount` / `create` / default export component factory).
   - Resolve `componentReference.props` values (`$token` -> `--tok-*`/resolved value, `$bind`/`$template`/`$computed` -> initial value + reactive updater subscription).
   - Compile each entry in `componentReference.slots[slotName]` using the standard widget emitter with `autoAppend: false`, passing `slots: { [slotName]: [slotRef.getElement(), ...] }` to the component factory.
   - Stamp `data-antidom-id="<node.id>"` on the mounted component root element, register its controller in `ui._nodes.set(node.id, compController)` for `ui.get(id)`, and register its `.destroy()` cleanup inside `ui.destroy()`.

---

## 3. Styles, Tokens & Two-Tier Responsive (`css-emitter.js`, `responsive-runtime.js`)

### 3.1 `--tok-*` Tokens, Themes, Typography Split & 6 Interaction States (`css-emitter.js`)

- [Task 3.3.1: Implement `css-emitter.js` Token, Theme, Typography & State CSS Builder] -> Owner Agent: `Emitter-Styles-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\css-emitter.js` -> Input/Output: Produces deterministic CSS string embedded into `<style data-antidom-page="<pageId>">` on mount and removed on `ui.destroy()` -> Verify: `npx vitest run tests/unit/l5-css-emitter.test.js`

Mandatory CSS emission rules:

1. **Design Tokens (`--tok-*`) & Themes**:
   - Flatten `app.json.tokens` (excluding `typography` composite presets, resolving nested `$token` references) into CSS custom properties on `:root` (`--tok-color-primary`, `--tok-spacing-md`, `--tok-radius-sm`, `--tok-fontSize-h1`, `--tok-shadow-card`, etc., normalizing numbers in length categories `spacing`/`radius`/`fontSize`/`letterSpacing` to `px`).
   - For each theme key `<t>` in `app.json.themes`, emit `[data-theme="<t>"] { --tok-...: ...; }` overrides.
   - Emit `app.json.tokens.typography.<path>` resolved values for `$token` typography presets and `{ preset, ...overrides }`.
   - Apply page/node `style` properties (`background`, `color`, `borderRadius`, `opacity`) referencing `var(--tok-...)` when token-backed so runtime `ui.setTheme(themeName)` updates colors automatically without re-instantiating widgets.
2. **Typography Split + Non-Implementing Widget & Inner Form Fallbacks**:
   - **On `Text`**: emit all 8 `processTypography` properties (`fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing`, `textAlign`, `textTransform`, `fontStyle`) to `attributes.typography` and `color` to `attributes.fill`. Emit CSS rules for `truncate: true` (`overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`) and `lineClamp` (`display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: <n>; overflow: hidden;`).
   - **On `InteractiveBehaviour`-enabled widgets** (`Button`, `Card`, `Table`, `Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, etc.): pass `fontSize`, `fontWeight`, `fontFamily`, `color`, `letterSpacing` via `attributes.typography`, AND emit CSS rules on `[data-antidom-id="<id>"]` for `lineHeight`, `textAlign`, `textTransform`, `fontStyle` (per `compiler-rules.md` §6).
   - **On the 7 schema-`typography` widgets lacking `processTypography()`** (`Dialog`, `Accordion`, `Nav`, `Header`, `Main`, `Section`, `Footer`): emit full CSS typography fallback rules targeting both the host `[data-antidom-id="<id>"]` and verified Framework content selectors:
     - `Dialog`: `[data-antidom-id="<id>"].fw-dialog`, `[data-antidom-id="<id>"] .fw-dialog__content`
     - `Accordion`: `[data-antidom-id="<id>"].fw-accordion`, `[data-antidom-id="<id>"] .fw-accordion`, `[data-antidom-id="<id>"] .fw-accordion__summary`, `[data-antidom-id="<id>"] .fw-accordion__body`
     - `Nav`: `[data-antidom-id="<id>"].fw-nav`, `[data-antidom-id="<id>"] .fw-nav__content`
     - `Header`: `[data-antidom-id="<id>"].fw-header`, `[data-antidom-id="<id>"] .fw-header__content`
     - `Main`: `[data-antidom-id="<id>"].fw-main`, `[data-antidom-id="<id>"] .fw-main__content`
     - `Section`: `[data-antidom-id="<id>"].fw-section`, `[data-antidom-id="<id>"] .fw-section__content`
     - `Footer`: `[data-antidom-id="<id>"].fw-footer`, `[data-antidom-id="<id>"] .fw-footer__content`
   - **Verified Inner Form Selectors** (because `Input`/`Textarea`/`Select`/`Checkbox`/`Radio` only call `applyTypographyStyles` on `_contentWrap`, and `Textarea.js` inherits `Input.js`'s `.fw-input__field`/`.fw-input__label` inside `.fw-textarea`): emit scoped CSS typography fallback rules targeting `.fw-input__field`, `.fw-input__label`, `.fw-textarea .fw-input__field`, `.fw-textarea .fw-input__label`, `.fw-textarea__field`, `.fw-textarea__label`, `.fw-select__field`, `.fw-select__label`, `.fw-checkbox__text`, `.fw-checkbox__group-label`, `.fw-radio__text`, `.fw-radio__group-label`.
3. **All 6 Interaction States (`selected`, `focus`, `hover`, `active`, `invalid`, `disabled`)**:
   - **Shaped widgets** (`hasShapeSupport: true`): emit native `states` object (`{ hover, active, focus, disabled, invalid, selected }`) in `UI.create*` attributes mapping `interactionStates.<state>.style.{fill, stroke, shadow}` to Framework's `Shape.getEffectiveVisuals` keys (`fill`, `stroke: { colors, widths, glow }`, `shadow`).
   - **Non-shaped widgets & host listener gaps**: emit CSS fallback rules for all 6 states (`:hover`, `:active`, `:focus-visible` / `:focus-within`, `[aria-invalid="true"], .fw-invalid`, `[disabled], [aria-disabled="true"]`, `[aria-selected="true"], [aria-pressed="true"], .fw-selected`) covering `style`, `typography`, and `attributes` overrides; additionally emit CSS fallbacks for `focus`/`invalid` typography/attributes on shaped widgets where `Shape` only styles fill/stroke/shadow. Never silently drop any declared state.

### 3.2 Tier 1 `@media` & Tier 2 `window.matchMedia` DOM Reparenting (`css-emitter.js`, `responsive-runtime.js`)

- [Task 3.3.2: Emit Tier 1 Breakpoint `@media` CSS Rules] -> Owner Agent: `Emitter-Styles-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\css-emitter.js` -> Input/Output: Emits `@media (...)` blocks ordered by `app.breakpoints[bp].order` for every `node.responsive[bp]` shallow-merged override -> Verify: `npx vitest run tests/unit/l5-css-emitter.test.js -t "Tier 1"`
  - Construct media conditions directly from `app.breakpoints[bp].minWidth` / `maxWidth` (`(min-width: Xpx) and (max-width: Ypx)`), skipping `defaultBreakpoint` base rules when already emitted at root scope, or scoping overrides cleanly in ascending `order`.
  - Handle `null` constraint clearing per `compiler-rules.md` §4 & `page.schema.json`:
    - `minWidth: null` -> `min-width: 0;`
    - `maxWidth: null` -> `max-width: none;`
    - `minHeight: null` -> `min-height: 0;`
    - `maxHeight: null` -> `max-height: none;`
    - `aspectRatio: null` -> `aspect-ratio: auto;`
  - Emit `flex-direction` for `layout.direction` (`row`/`column` + `reverse`), `gap`/`row-gap`/`column-gap`/`padding`/`align-items`/`justify-content`, `order`, sizing (`width`, `height`, `flex`, `flex-shrink`, `overflow`), `visible: false -> display: none`, `typography`, and `style` overrides inside `@media`.

- [Task 3.3.3: Implement `responsive-runtime.js` Tier 2 `window.matchMedia` DOM Reparenting Controller] -> Owner Agent: `Emitter-Styles-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\responsive-runtime.js` -> Input/Output: Generates JS controller code for `page.responsiveLayouts.<bp>` (`{ "ref": "<id>" }` + `_bp_*` layout wrappers) -> Verify: `npx vitest run tests/unit/l5-responsive-runtime.test.js`
  - Create `_bp_*` layout wrapper containers once (each with `data-antidom-id="<_bp_id>"` and `data-compiler-wrapper="<_bp_id>"`).
  - Register `window.matchMedia(query)` listeners (`addEventListener('change', ...)` with `addListener` fallback) for every breakpoint defined in `app.breakpoints`, evaluating active breakpoint on initial mount and on viewport transitions.
  - **Reparenting invariant**: move the **existing** live DOM element (`ref.getElement()`) via `targetContainer.appendChild(existingEl)` in skeleton child order without destroying or recreating widget instances — preserving DOM focus, `<input>`/`<textarea>`/`<select>` values, and bound event listeners with zero duplicate nodes.
  - Apply placement-node `order`, `visible`, `layout`, `sizing`, `typography`, `style` overrides onto the reparented node for the active breakpoint, restoring base styles when switching back to `defaultBreakpoint`.
  - Push every listener cleanup callback into `cleanups` so `ui.destroy()` removes all `matchMedia` listeners cleanly.

---

## 4. Runtime, Reactivity & Data Bindings (`reactivity-runtime.js`, `ui-runtime-template.js`)

### 4.1 Events, `eventsVsActions`, Uniform Option A Wrapper & Tier 1–3 Actions

- [Task 3.4.1: Implement `eventsVsActions` Option A Wrapper & All 22 Action Executors] -> Owner Agent: `Emitter-Reactivity-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\reactivity-runtime.js` -> Input/Output: Emits deterministic event wiring and action dispatcher supporting all 13 `$defs/action` branches (22 action strings) -> Verify: `npx vitest run tests/unit/l5-reactivity-runtime.test.js`

Mandatory rules:
1. **`eventsVsActions` Routing + Option A Wrapper**:
   - Route each declared `node.events[evName]` through `widgets.json.widgets[w].eventsVsActions`:
     - When `mode === 'mixed'` and `evName` is in `eventMap` (e.g. `Input`/`Textarea` `input` -> `actions.input`, `keydown` -> `actions.keyDown`, `enter` -> `actions.enter`, `mouseenter` -> `actions.hover`; `Form` `submit` -> `actions.submit`, `reset` -> `actions.reset`, `change` -> `actions.change`, `input` -> `actions.input`, `invalid` -> `actions.invalid`), emit the listener under the mapped `actions.<targetKey>` property.
     - Otherwise emit under `events.<evName>`.
   - Wrap every emitted listener in the **uniform Option A wrapper**: `(event, ...fwArgs) => dispatchEventHandler(nodeId, evName, event, fwArgs, ctx)` so `Form`'s `(event, values, ref)` and `Input`'s `(event, ref)` and standard DOM `(event)` normalize into one context `{ event, value, values, ref, ui, state, data, item, index }`.
   - Honor `eventHandler` modifiers: `preventDefault`, `stopPropagation`, `debounceMs`, `throttleMs`, `once`, and `keyFilter` (checking `event.key` against `keyFilter` array before firing actions).
2. **All 22 Action Strings (13 `$defs/action` Branches)**:
   - `callHandler`: invokes `handlers[action.handler](ctx)` with resolved `action.payload` (`$bind`, `$template`, `$computed`, `$token`).
   - `navigate`: resolves `route` (`app.routes[routeId]` + `params` substitution) or `external`/`hash`/`mailto`/`tel` URL (already `safeUrl`-validated in L0) and navigates via `window.location` / `history.replaceState` / `window.open(..., '_blank', 'noopener,noreferrer')`.
   - `show` / `hide` / `toggle`: calls `ui.get(targetId).show()` / `.hide()` / `.toggle()` (note: on `Dialog`, visibility `show`/`hide` is distinct from `openDialog`/`closeDialog`).
   - `setAttributes`: resolves dynamic values and calls `ref.setAttributes(resolvedAttrs)` (plus `setText`/`setValue`/`setDisabled` where appropriate).
   - `setFocus` / `blur`: calls `ref.focus?.()` or `ref.getInputElement?.()?.focus?.()` / `.blur?.()` or `ref.getElement()?.focus?.()` / `.blur?.()`.
   - `resetForm` / `submitForm`: calls `ui.get(targetId).reset()` / `.requestSubmit()` (or `.submit()`).
   - `openDialog` / `closeDialog`: calls `ui.get(targetId).open()` / `.close()`.
   - `scrollTo`: calls `ui.get(targetId).getElement()?.scrollIntoView({ behavior, block })`.
   - `copyToClipboard`: resolves `action.value` and calls `navigator.clipboard?.writeText(String(val))`.
   - `switchView`: calls `ui.get(targetId).switchView(action.view)`.
   - `setState` / `toggleState` / `resetState` / `incrementState` / `decrementState`: mutates runtime state via `ui.setState` / `ui.resetState` (with `by ?? 1` for increment/decrement).
   - `emitSignal`: resolves `action.payload` and calls `ui.emit(action.signal, resolvedPayload)`.
   - `if`: evaluates `stateCondition` (`equals`, `notEquals`, `in`) against live state and executes `then` or `else` action arrays recursively.
   - `delayMs`: wraps action execution in `setTimeout`, tracks timer ID in `activeTimers` `Set`, removes on completion, and clears all pending timers in `ui.destroy()`.

### 4.2 States, `stateBindings`, `stateWatchers`, `signals`/`reactions`, `lifecycle` & `Dynamic` Transitions

- [Task 3.4.2: Implement Tier 2 & Tier 3 Reactivity Graph & Lifecycle Runtime] -> Owner Agent: `Emitter-Reactivity-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\reactivity-runtime.js` -> Input/Output: Emits reactive state store, binding updaters, watcher/signal dispatchers with runtime depth guards, and `onMount`/`onUnmount` execution -> Verify: `npx vitest run tests/unit/l5-reactivity-runtime.test.js -t "Tier 2|Tier 3"`
  - **`states` & `stateBindings`**:
    - Initialize state map from `page.states[k].initial`.
    - On state change, evaluate `stateBindings` (`visible`, `disabled`, `invalid`, `selected`, `readOnly`, `open`) on subscribed nodes (`setVisible`, `setDisabled`, `setInvalid`, `setPressed`/`aria-selected`, `setReadOnly`, `open`/`close`), plus state-bound `Dynamic` (`dynamic.state === stateKey -> dynRef.switchView(String(nextVal))`).
  - **`stateWatchers` & `signals`/`reactions`**:
    - Match `stateWatchers` (`state`, optional `from`, optional `to`, optional `when` condition) on every state transition; enforce `limits.maxTransitionDepth` counter to guard against runtime re-entrancy loops.
    - Subscribe each node's `reactions[signalName]` to `ui.on(signalName, ...)` and enforce `limits.maxSignalChainDepth` counter across nested `emitSignal` dispatches.
  - **`lifecycle` & `Dynamic` `transition`**:
    - Execute `page.lifecycle.onMount` and node-level `lifecycle.onMount` actions after mount & initial bindings; execute `onUnmount` actions during `ui.destroy()`.
    - Pass `transition` presets (`none`, `fade`, `slide-up`, `slide-down`, `slide-left`, `slide-right`, `scale`, `{ preset, durationMs, easing }`) directly to `UI.createDynamic`; `Dynamic.js` + `dynamic.css` honor `@media (prefers-reduced-motion: reduce)` natively.

### 4.3 `dataModel`, XSS-Safe Bindings, `$computed`, `repeat` & `Table` `dataColumns`

- [Task 3.4.3: Implement `dataModel`, `$bind`/`$template`/`$computed`, `repeat`, and `Table` Projection] -> Owner Agent: `Emitter-Reactivity-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\reactivity-runtime.js` -> Input/Output: Emits XSS-safe text/attribute binding evaluator, `repeat` renderer, and `Table` 2D-array projection -> Verify: `npx vitest run tests/unit/l5-reactivity-runtime.test.js -t "XSS|repeat|Table|computed"`
  - **`{ "$bind" }`**: reads dotted path (`data.*`, `state.*`, `item.*`, `index`, `event.*`) via safe `Object.prototype.hasOwnProperty` traversal (never `eval`, never prototype chain lookup like `__proto__`/`constructor`), falling back to `fallback` when `undefined`/`null`.
  - **`{ "$template" }`**: parses `{dotted.path}` placeholders with regex and concatenates plain strings, assigning strictly to `textContent` / `ref.setText()` / `ref.setContent()` (NEVER `innerHTML`, NEVER HTML entity decoding/re-injection).
  - **`{ "$computed" }`**: resolves `args` recursively (`scalar | $bind | $template`) and calls `computed[fnName]?.(...resolvedArgs, ctx)`, returning `fallback` if missing or undefined (implicit `Page.logic.js` bridge).
  - **`repeat`**:
    - Resolves `repeat.source` (`$bind` or `$computed`) to an array; supports arbitrary item counts and arbitrary nested `repeat` scopes (no hardcoded `maxItems` or nesting cap).
    - Clones/creates one widget subtree per item with `data-antidom-id="<templateId>"` and `data-repeat-key="<resolvedKey>"`, scoping `itemAlias` (default `item`) and `indexAlias` (default `index`).
    - When array is empty (`items.length === 0`) and `emptyStateNodeId` is set, shows the empty-state node and hides repeated instances; otherwise hides empty-state node.
    - Exposes `{ getInstances(), getEmptyState(), setItems(items) }` on `ui.get(templateId)` and destroys all cloned refs cleanly on re-render or `ui.destroy()`.
  - **`Table` `dataColumns` Projection**:
    - When `Table` has `dataColumns` and `attributes.data` binds an object array (or static object array), emit `rows.map((row) => dataColumns.map((col) => resolvePath(row, col.key) ?? col.fallback ?? ''))` and feed the 2D array to `UI.createTable` and reactive `tableRef.setData(projectedRows)`.

### 4.4 Complete `ui.*` Runtime API & `--verify-hooks` (`ui-runtime-template.js`)

- [Task 3.4.4: Implement `ui-runtime-template.js` (`mountPage` + `ui.*` API + `--verify-hooks`)] -> Owner Agent: `Emitter-Reactivity-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\ui-runtime-template.js` -> Input/Output: Emits `export function mountPage(mountTarget, options = {})` and `export default mountPage` returning the complete `ui` controller -> Verify: `npx vitest run tests/unit/l5-ui-runtime.test.js`
  - **Required `ui` methods** (all 12):
    - `ui.get(id)`
    - `ui.getState(name)` / `ui.setState(name, value)` / `ui.resetState(name)`
    - `ui.getData(key)` / `ui.setData(key, value)`
    - `ui.on(signalName, cb)` (returns unsubscribe function) / `ui.emit(signalName, payload)`
    - `ui.setHandlers(handlers)` / `ui.setComputed(computed)`
    - `ui.setTheme(themeName)` (validates against declared `app.themes` keys / `app.defaultTheme`, sets `document.documentElement.dataset.theme` / root `data-theme`)
    - `ui.destroy()` (runs `lifecycle.onUnmount`, clears `activeTimers`, removes `matchMedia` listeners, removes injected `<style data-antidom-page>`, destroys all component & `componentReference` instances, detaches mounted DOM, clears `window.__ANTIDOM_UI__` if owned).
  - **`--verify-hooks` Gating**:
    - Only emit the verification hook block when compiled with `--verify-hooks` (or `--mode dev` with `verifyHooks: true`).
    - In `--mode production` (when `--verify-hooks` is not explicitly enabled — or forbidden in production builds), **completely strip** `window.__ANTIDOM_UI__` and query-parameter parsing from the emitted `Page.ui.js` output.
    - When active, assigns `window.__ANTIDOM_UI__ = ui` and reads URL search params on mount:
      - `?__antidom_state=<name>:<value>` (coercing `'true'`/`'false'`/numeric/string, multiple params supported via `URLSearchParams.getAll`)
      - `?__antidom_view=<dynamicId>:<viewName>` (calls `ui.get(dynamicId)?.switchView(viewName)`)
      - `?__antidom_theme=<themeName>` (calls `ui.setTheme(themeName)`)

---

## 5. CLI, Stub Generator & Verification Harness (`logic-stub-generator.js`, `bin/antidom.js`, `src/index.js`, `src/verify/harness.html`)

### 5.1 Non-Overwriting `Page.logic.js` Stub Generator

- [Task 3.5.1: Implement `logic-stub-generator.js` (`handlers` + `computed` Exports, Non-Overwrite)] -> Owner Agent: `Emitter-CLI-Stub-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\layers\l5-emitter\logic-stub-generator.js` -> Input/Output: Generates clean ESM stub `{ handlers, computed }` from `manifest.handlers` + `manifest.computed` + `form.rules.customValidator` -> Verify: `npx vitest run tests/unit/l5-logic-stub.test.js`
  - Extract every referenced `handler` (`callHandler`), `fnName` (`$computed`), and `customValidator` (`form.rules.customValidator`) sorted deterministically.
  - Emit valid ESM exporting `export const handlers = { ... };`, `export const computed = { ... };`, and `export default { handlers, computed };`, with JSDoc parameter hints (`ctx` for handlers, `(...args)` for computed).
  - **Non-overwrite contract**: `compilePage` checks `fs.existsSync(logicOutPath)`. If it already exists, **DO NOT write or modify `Page.logic.js`**, set `logicCreated: false`, and emit warning `W_LOGIC_STUB_SKIPPED`.

### 5.2 Blank Verification Harness (`harness.html`), Programmatic API (`src/index.js`) & CLI (`bin/antidom.js`)

- [Task 3.5.2: Create `src/verify/harness.html` Blank Mount Harness] -> Owner Agent: `Emitter-CLI-Stub-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\verify\harness.html` -> Input/Output: Minimal HTML5 document with `<div id="app"></div>` and module script hook for mounting `Page.ui.js` + `Page.logic.js` in Playwright -> Verify: `Test-Path 'D:\CODE\Html\Editor\compiler\src\verify\harness.html'`
  - Zero hardcoded styles beyond `html, body { margin: 0; padding: 0; }` (`box-sizing: border-box` optional), allowing `UI.js`'s `loadStylesheets()` and `Page.ui.js`'s `<style data-antidom-page>` to own all styling cleanly.

- [Task 3.5.3: Wire `src/index.js` Programmatic Pipeline (`validateProject`, `compilePage`, `verifyPage`)] -> Owner Agent: `Emitter-CLI-Stub-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\src\index.js` -> Input/Output: Connects `L0 -> L1 -> L2 -> L3 -> L4 -> L5` (and Phase 4 `verify/index.js` hook), writes `Page.ui.js` + conditional `Page.logic.js`, runs optional `biome format --write` when `--format` is set -> Verify: `node --input-type=module -e "import { validateProject, compilePage, verifyPage } from './src/index.js'; console.log(typeof validateProject, typeof compilePage, typeof verifyPage);" ; if ($LASTEXITCODE -ne 0) { exit 1 }`

- [Task 3.5.4: Implement `bin/antidom.js` CLI (`validate`, `compile`, `verify`)] -> Owner Agent: `Emitter-CLI-Stub-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\bin\antidom.js` -> Input/Output: CLI parsing commands and flags, formatting human or `--json` diagnostics, returning exit codes `0 | 1 | 2` -> Verify: `node .\bin\antidom.js validate ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json ; if ($LASTEXITCODE -ne 0) { exit 1 }`

Exact CLI contract (`node bin/antidom.js <command>` using `node:util` `parseArgs`):
- **Commands & Flags**:
  - `validate <page.json> --app <app.json> [--widgets <widgets.json>] [--strict] [--json]`
  - `compile <page.json> --app <app.json> [--widgets <widgets.json>] --out <dir> [--strict] [--mode dev|production] [--verify-hooks] [--framework-import <specifier>] [--format]`
  - `verify <page.json> --app <app.json> [--widgets <widgets.json>] [--out <dir>] [--mode structural|visual|both] [--strict] [--contrast] [--report <path>]`
- **Default `--widgets`**: resolves `D:\CODE\Html\Editor\widgets.json` relative to `compiler/` (`../widgets.json`) when omitted.
- **Default `--framework-import`**: reads single-line `DEFAULT_FRAMEWORK_IMPORT` (`'../../Framework/UI.js'`, relative to outputs under `D:\CODE\Html\Editor\`) from `src/layers/l5-emitter/index.js`; overridable per run via `--framework-import <specifier>` or changed globally in that one line.
- **Exit Codes**:
  - `0`: command succeeded (0 errors; and in `--strict`, 0 strict-promoted warnings).
  - `1`: validation, compilation, or verification failure (any `E_*` / `V_*` error, or strict-promoted warnings `W_HUG_BOUNDS_MISMATCH`, `W_ROW_OVERFLOW`, `W_CONTAINMENT_PARENT_OVERFLOW`, `W_CONTAINMENT_CANVAS_OVERFLOW`, `W_CONTAINMENT_DYNAMIC_OVERFLOW`, `W_LAYOUT_MISMATCH`, `W_SIBLING_OVERLAP` when `--strict` is active).
  - `2`: CLI usage error (unknown subcommand, missing `<page.json>` / `--app` / `--out`, invalid `--mode`, missing input file, or I/O error).

---

## 6. Determinism, Syntax, Non-Overwrite & XSS Verification + Exit Gate

### 6.1 Concrete Verification Tasks (`Emitter-Test-Review-Agent`)

- [Task 3.6.1: Unit Tests for Widget Emission, CSS/Responsive & Reactivity Modules] -> Owner Agent: `Emitter-Test-Review-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\tests\unit\l5-widget-emitter.test.js`, `l5-css-emitter.test.js`, `l5-responsive-runtime.test.js`, `l5-reactivity-runtime.test.js`, `l5-ui-runtime.test.js`, `l5-logic-stub.test.js` -> Input/Output: Unit assertions covering every Framework rule (`Button` default `'rectangle'`, `Banner` `size: 'auto'` on `hug`, `Stack` `pinEdges` array->object, `Text` `typography.color` -> `fill`, `Card`/`Dialog` `children`/`append`, 9 `defaultReturnReference` `reference: false`, `autoAppend: false`, 7 non-`processTypography` widgets + inner form selectors, 6 states, Tier 1 `@media` `null` clearing, Tier 2 reparenting, all 22 action strings, `$computed`, `repeat`, `Table` `dataColumns`, `componentReference`, `ui.*`, `--verify-hooks` stripping in `production`) -> Verify: `npx vitest run tests/unit/l5-*.test.js`

- [Task 3.6.2: End-to-End Determinism, Syntax, Non-Overwrite & XSS Integration Tests] -> Owner Agent: `Emitter-Test-Review-Agent` -> Owned File(s): `D:\CODE\Html\Editor\compiler\tests\integration\compile-e2e.test.js`, `compiler\tests\golden\login.ui.snap.js`, `compiler\tests\golden\users.ui.snap.js` -> Input/Output: Compiles `schema/examples/page.login.json` and `page.users.json` + adversarial XSS/component/responsive fixtures to temp dirs and asserts all 4 release invariants + CLI exit codes `0`/`1`/`2` -> Verify: `npx vitest run tests/integration/compile-e2e.test.js`

Exact assertions required in `compile-e2e.test.js`:
1. **Determinism**: Compile `page.login.json` and `page.users.json` twice into separate temp directories (`outA`, `outB`); assert `Buffer.compare(fs.readFileSync(uiA), fs.readFileSync(uiB)) === 0`, LF-only (`!/\r\n/.test(uiCode)`), and match golden snapshots.
2. **Syntax Validity**: Run `node --check` on emitted `out/login/Page.ui.js`, `out/login/Page.logic.js`, `out/users/Page.ui.js`, and `out/users/Page.logic.js`; assert exit code `0`.
3. **Non-Overwrite (`Page.logic.js`)**: Write custom sentinel `// USER_SENTINEL_DO_NOT_OVERWRITE` into `out/login/Page.logic.js`; recompile `page.login.json` to `out/login`; assert `out/login/Page.logic.js` contents still equal sentinel verbatim AND diagnostics contain `W_LOGIC_STUB_SKIPPED` while `out/login/Page.ui.js` was regenerated.
4. **XSS Safety**:
   - Compile a fixture containing `"<script>window.__xss=1</script><img src=x onerror=alert(1)>"` in `dataModel` bound via `{ "$bind" }` and `{ "$template" }`; assert emitted `Page.ui.js` contains zero `innerHTML`/`outerHTML`/`eval`/`new Function` calls, and mounting in DOM renders literal text via `textContent` with `document.querySelectorAll('script, img').length === 0`.
   - Assert `"javascript:alert(1)"` in `navigation.url` or `attributes.href` fails L0 (`E_NAV_URL_UNSAFE` / `E_ATTR_RAW_JS_FORBIDDEN`) with exit code `1`.
5. **`--verify-hooks` Stripping**: Compile with `--mode production`; assert `!/__ANTIDOM_UI__|__antidom_state|__antidom_view|__antidom_theme/.test(uiCode)`. Compile with `--verify-hooks`; assert hook block is present.
6. **CLI Exit Codes**: Assert `validate` & `compile` exit `0` on valid `page.login.json`, exit `1` on invalid fixture or `--strict` warning fixture, and exit `2` on missing `--app` or nonexistent file.

### 6.2 Phase 3 Verification Commands (Windows PowerShell 5.1)

```powershell
Set-Location D:\CODE\Html\Editor\compiler
npx vitest run tests/unit/l5-*.test.js
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
npx vitest run tests/integration/compile-e2e.test.js
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
node .\bin\antidom.js compile ..\schema\examples\page.login.json --app ..\schema\examples\app.json --widgets ..\widgets.json --out .\tests\.tmp-out\login --verify-hooks
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
node --check .\tests\.tmp-out\login\Page.ui.js
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
node --check .\tests\.tmp-out\login\Page.logic.js
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
node .\bin\antidom.js compile ..\schema\examples\page.users.json --app ..\schema\examples\app.json --widgets ..\widgets.json --out .\tests\.tmp-out\users --mode production
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
node --check .\tests\.tmp-out\users\Page.ui.js
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
Remove-Item -Recurse -Force .\tests\.tmp-out
npm run lint
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

### 6.3 Phase 3 Exit Gate (Blocking Before Phase 4)

- [ ] All L5 unit tests (`tests/unit/l5-*.test.js`) and integration tests (`tests/integration/compile-e2e.test.js`) pass (`0` failures).
- [ ] `out/login/Page.ui.js` and `out/users/Page.ui.js` pass `node --check`, match golden snapshots, and are byte-identical across repeated compiles (LF `\n` only).
- [ ] Recompiling with an existing `Page.logic.js` leaves it byte-for-byte untouched and emits `W_LOGIC_STUB_SKIPPED`.
- [ ] Static scan confirms zero `eval`, zero `new Function`, zero `innerHTML`, and `--mode production` emits zero `__ANTIDOM_UI__` hooks.
- [ ] CLI `validate` and `compile` exit codes (`0`, `1`, `2`) verified across valid, invalid, `--strict`, and malformed CLI invocations.
- [ ] `npm run lint` (`biome check src tests bin`) exits `0`.
