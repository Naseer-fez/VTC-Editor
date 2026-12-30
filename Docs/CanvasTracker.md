# Canvas Tracker Specification (Middle Layer — Anti-DOM v1.0)

Authoritative specification for the **Canvas Tracker**, the deterministic middle layer between **Engine 1 (Visual Canvas)** and **Engine 2 (5-Layer Compiler)**.

**Source-of-truth contracts:** [app.schema.json](../schema/app.schema.json), [page.schema.json](../schema/page.schema.json), [compiler-rules.md](../schema/compiler-rules.md), and [widgets.json](../widgets.json) (`registryVersion: "2.0.0"`).
*(Note: [AntiDOM-Schema.md](./AntiDOM-Schema.md) is stale v0.1 and must not be used. `Framework/Docs/Components/Canvas.md` describes the HTML `<canvas>` widget, not the editor canvas.)*

---

## 1. Purpose, Non-Goals & Output Contract

The Canvas Tracker owns the **canonical scene graph**, enforces all **Anti-DOM v1.0 structural invariants**, translates user interactions into **transactional commands**, projects state onto the live `Framework/UI.js` stage, and serializes strict **v1.0 JSON** for Engine 2.

- **Non-goals:** Zero computer vision, zero pixel scanning, zero runtime AI, zero `eval` / raw JS injection.
- **Target output contract:** Strict Anti-DOM **v1.0** (`schemaVersion: "1.0"`), split into:
  - `app.json` — required keys: `schemaVersion`, `app`, `defaultBreakpoint`, `breakpoints`, `tokens`, `routes`.
  - `page.<id>.json` — required keys: `schemaVersion`, `page` (`id`, `title`), `viewport`, `canvas`, `root`.
  - Every node requires: `id`, `idSource` (`"generated" | "custom"`), `name`, `widget`, `bounds` (`{ x, y, width, height }` in canvas-absolute `px`).
- **Derived fields forbidden in JSON:** `relativeBounds` is **never** written to `page.<id>.json`. Engine 2 Layer 1 (`l1-positioning.js`) computes it from `bounds` and `layout.padding`.
- **Strict keys:** `page.schema.json` enforces `additionalProperties: false` everywhere outside `extensions`, `attributes`, and `payload`.
- **Code ownership contract:** `Page.ui.js` is compiler-owned (safe to overwrite). `Page.logic.js` is developer-owned (never overwritten by the Tracker or compiler).

### Verified Registry Facts (`widgets.json` v2.0.0)
- **6 builtins:** `Row`, `Column`, `Grid`, `Stack`, `Group` (IR-only), `Dynamic`.
- **32 widgets total; 12 with `isContainer: true`:** `Card`, `Row`, `Column`, `Grid`, `Stack`, `Form`, `Dialog`, `Nav`, `Header`, `Main`, `Section`, `Footer`.
- **9 with `defaultReturnReference: true`:** `Table`, `Row`, `Column`, `Grid`, `Stack`, `Dynamic`, `Link`, `Image`, `List`.
- **23 shaped widgets** (`hasShapeSupport: true`), all 23 supporting the 6 native interaction states (`hover`, `active`, `focus`, `disabled`, `invalid`, `selected`).

---

## 2. Canonical Data Model & State Separation

The Tracker strictly separates **document state** (compiled by Engine 2) from **ephemeral editor state** (never compiled).

### 2.1 `SceneDocument` (Serialized to `app.json` + `page.<id>.json`)
Stored in memory as a normalized, indexed structure for O(1) lookup and safe tree mutations:

```ts
interface SceneDocument {
  app: AppManifest;                       // Strict app.schema.json v1.0
  pageMeta: Omit<PageJson, 'root'>;       // page, viewport, canvas, dataModel, states, stateWatchers, signals, lifecycle, responsiveLayouts, limits, provenance, extensions
  rootId: string;                         // ID of page root node
  nodes: Map<string, SceneNode>;          // Flat map of every node across root, dynamic.views, and componentReference.slots
  parentOf: Map<string, string | null>;   // Reverse parent index (kept in lockstep with child order)
  childrenOf: Map<string, string[]>;      // Ordered child IDs for container/Group nodes
  scopeOf: Map<string, ScopeDescriptor>;  // Scope key for same-scope reference checks (page | dynamicView | slot | repeat)
  activeBreakpoint: string;               // Mirrors app.defaultBreakpoint during base edits
}
```

- **Why flat `Map<id, SceneNode>` + index maps?** Prevents accidental duplicate references, makes cycle/orphan checks O(depth), enables O(1) hit-target lookups from `data-antidom-id`, and keeps undo/redo patches minimal.
- **No DOM references inside `SceneNode`.** DOM handles live solely in the Stage Adapter (`Map<id, HTMLElement>`).

### 2.2 `EditorState` (Ephemeral — Never Written to `page.<id>.json`)
```ts
interface EditorState {
  selectedIds: string[];
  hoveredId: string | null;
  focusedContainerId: string | null;      // Active isolation/enter-group target
  activeBreakpoint: string;               // Currently viewed breakpoint artboard
  activeTheme: string | null;             // Preview theme (html[data-theme="<name>"])
  activeDynamicViews: Record<string, string>; // Dynamic node ID -> currently previewed view key
  mode: 'edit' | 'preview' | 'verify';
  camera: { panX: number; panY: number; zoom: number };
  snapConfig: { enabled: boolean; gridSize: number; showGrid: boolean; showGuides: boolean; toleranceScreenPx: number };
  collapsedLayerIds: string[];
  tombstonedIds: Set<string>;             // Deleted IDs blocked from accidental reuse in session
  undoStack: CommandRecord[];
  redoStack: CommandRecord[];
  diagnostics: Diagnostic[];              // Unified Engine 2 Diagnostic shape
  verifyReport: VerificationReport | null;
}
```

### 2.3 Sidecar Persistence (`.editor.json`)
- Ephemeral UI state (camera pan/zoom, grid settings, collapsed layers, active breakpoint/theme, tombstoned IDs, saved guide lines) persists in a **separate sidecar file** (e.g., `<pageId>.editor.json`) — **never** polluting `page.<id>.json` or `app.json`.
- `extensions.editor` inside `page.<id>.json` is reserved strictly for optional, persistent **node-level hints** that must travel with the page JSON itself (e.g., locked aspect guidance or author notes) and never holds selection, zoom, or runtime UI state.

---

## 3. Stage Projection Contract (Option A — Isolated `<iframe>`)

The Tracker treats the stage DOM as a **dumb projection** of `SceneDocument`. If the stage iframe reloads or crashes, the Tracker state is unaffected and remounts identically.

### 3.1 Why an Isolated Same-Origin `<iframe>`
Verified against `Framework/`:
- `Framework/UI.js` executes `loadStylesheets()` at import time, injecting 20+ `<link>` tags into `document.head`.
- `Gateway._mountElement(element, target)` defaults to `document.body` (`autoAppend: true`) when `target` is omitted.
- Framework CSS (`media.css`, `overlay.css`, `input.css`, `form-controls.css`) targets `html[data-theme="dark"]` and `html:not([data-theme="light"])`.

Therefore:
- **Stage `<iframe>`** hosts real `Framework/UI.js`, real `--tok-*` CSS custom properties on `:root` / `[data-theme]`, and real `@media` breakpoints matching the active artboard width.
- **Same-origin direct DOM access** avoids `postMessage` serialization overhead per drag frame.
- **Parent-document SVG/HTML overlay** sits above the iframe (`pointer-events: auto` in Edit/Verify modes, `pointer-events: none` in Preview mode).

### 3.2 Normalization Parity with Engine 2 (L2 / L3)
To guarantee **zero visual drift** between the canvas stage and compiled `Page.ui.js`, the Stage Adapter applies the exact same mounting rules as [compiler-rules.md](../schema/compiler-rules.md) §4:
- Always pass `reference: false` (normalizes all 9 `defaultReturnReference: true` widgets read dynamically from `widgets.json`).
- Always pass `target: null` during widget creation and mount explicitly into the parent container (counters `autoAppend: true`).
- Dispatch container child insertion via `widgets.json.widgets[w].containerMethod` (`append` vs `content`).
- Stamp every rendered node root with `data-antidom-id="<id>"`.
- Pass explicit `variant: 'rectangle'` when a `Button` omits `node.variant`.
- Convert `Stack` `sizing.pinEdges` from `string[]` (`["top", "right"]`) to `{ [edge]: true }` (`{ top: true, right: true }`).
- For `Group` (IR-only), render an internal wrapper carrying `data-compiler-wrapper="_group_<n>"` while preserving `data-antidom-id="<group.id>"`.
- For shaped containers with explicit `layout.padding`, subtract `widgets.shapeSafePadding[shape]` when rendering inner flow spacing (mirroring Layer 3).

---

## 4. Hybrid `bounds` & `hug` Synchronization

The Tracker uses a **hybrid ownership model** with strict single-writer axis rules to eliminate feedback loops and jitter.

| Axis sizing mode | Authoritative writer of `bounds.{width|height}` | Behavior |
|---|---|---|
| `fixed`, `fill`, `flex`, `percent`, `aspectRatio` | **Tracker (user / layout)** | One-way Tracker → DOM. `ResizeObserver` **must never** overwrite this axis. |
| `hug` (e.g., `Text`, auto-height `Card`, `Link`, `Banner`) | **Stage DOM (`ResizeObserver` / `getBoundingClientRect()`)** | Measured size feeds back into Tracker `bounds` (unzoomed canvas `px`). |
| Position (`x`, `y`) inside flow container (`Row`/`Column`/`Grid` with `layout`) | **Stage DOM (post-layout read)** | Tracker owns child **order** and container `layout`; measured rects sync canvas-absolute `x, y` for L1 verification and snapping. |
| Position (`x`, `y`) inside `Stack` / freeform root | **Tracker (user drag)** | One-way Tracker → DOM. |

### Anti-Loop Guardrails (Mandatory)
1. **Axis filter:** `ResizeObserver` callbacks ignore any axis whose resolved `sizing` mode is not `"hug"` (and reject writes if `widgets.json` marks `supportsHugWidth: false` or `supportsHugHeight: false`).
2. **Gesture suppression:** Measured feedback is paused during active pointer drag/resize gestures and flushed once on `pointerup` / layout settle (`requestAnimationFrame`).
3. **Epsilon & rounding:** Measured canvas-space coordinates are converted from screen/iframe coordinates, rounded consistently (to `0.5px` or `1px` integer grid — default `1px`, matching `tolerancePx`), and dropped if `Math.abs(next - prev) < 0.5`.
4. **Undo isolation:** Derived DOM measurements update `bounds` silently as `origin: 'measure'` and **never push onto the undo stack** (only user commands create undo entries).

### Coordinate System & Camera Math
All `node.bounds` values are **canvas-absolute `px`** relative to the active artboard origin `(0, 0)`, independent of zoom, pan, or viewport scroll:

```text
screenToCanvas(sx, sy) = {
  x: (sx - stageRect.left - camera.panX) / camera.zoom,
  y: (sy - stageRect.top  - camera.panY) / camera.zoom
}

canvasToScreen(cx, cy) = {
  x: stageRect.left + camera.panX + cx * camera.zoom,
  y: stageRect.top  + camera.panY + cy * camera.zoom
}
```

When reading `getBoundingClientRect()` from inside the scaled iframe, divide relative offsets by the active artboard scale factor (or read `offsetLeft`/`offsetTop` / pre-transform rect) so zoom never contaminates `bounds`.

---

## 5. ID Hygiene, Scoping & Structural Invariants

### 5.1 ID Manager Rules
- **Pattern:** Must satisfy `^[a-z][a-zA-Z0-9_-]*$` (matches `page.schema.json` `#/$defs/identifier`).
- **Reserved prefix:** IDs starting with `_` (e.g., `_col_1`, `_bp_*`) are **rejected** for user/generated nodes; they belong exclusively to Engine 2 compiler wrappers.
- **Uniqueness:** Globally unique across the entire page tree, including every `dynamic.views` branch and every `componentReference.slots` branch.
- **Generation:** Format `<prefix>_<shortHex6>` (e.g., `txt_7c2e9b`, `grp_9b5e2c`, matching [page.login.json](../schema/examples/page.login.json)) with `idSource: "generated"`. Renaming an ID in the inspector sets `idSource: "custom"`.
- **Session tombstoning:** Deleted IDs are recorded in `EditorState.tombstonedIds` so newly generated IDs never silently collide with a recently deleted ID in the same session (preventing stale `Page.logic.js` `ui.get(id)` confusion).
- **Duplicate / paste:** Atomically mint fresh IDs for every node in the duplicated subtree and **remap internal cross-references** (`form.errorNodeId`, `form.helperNodeId`, `form.errorSummaryId`, `a11y.labelFor`, `a11y.describedBy`, `repeat.emptyStateNodeId`, `events.*.actions[].target`) that point inside the copied subtree.

### 5.2 Hard Structural Invariants (Asserted After Every Command)
1. Single parent per node; `parentOf` and `childrenOf` are exact inverses; zero cycles.
2. Root node exists and has `parentOf.get(rootId) === null`.
3. `children` allowed **only** when `widgets.json.widgets[w].isContainer === true` or built-in has `children: true` (`Row`, `Column`, `Grid`, `Stack`, `Group`). Forbidden on `Dynamic` and nodes with `componentReference`.
4. Every `widget` exists in `widgets.builtins` or `widgets.widgets`; `variant` matches `variants` or `shapes` (when `hasShapeSupport: true`).
5. Every `attributes` key exists in `widgets.json.widgets[w].attributes` and is absent from `forbiddenAttributeKeys`.
6. **No `hug` contradiction on unsupported axes:** Setting `sizing.width/height = "hug"` on a widget where `supportsHugWidth/Height === false` is rejected before commit (prevents `E_HUG_UNSUPPORTED`).
7. **`Dynamic` view scoping:**
   - Every `Dynamic` node has a `dynamic` block and zero `children`.
   - When `dynamic.state` is set, it references an `enum` entry in `pageMeta.states` whose `values` match `Object.keys(dynamic.views)` **1:1**.
   - Standalone `dynamic.defaultView` exists in `dynamic.views`.
   - Adding/removing/renaming a view tab updates the linked `enum` state atomically (and cleans/warns on `switchView` references).
8. **`Group` semantics (IR-only):**
   - `Group` carries no `layout` field (`widgets.builtins.Group.layout === false`).
   - Bulk-editing shared properties (`style`, `typography`, `visible`, `stateBindings`, etc.) on a `Group` **pushes down** changes to eligible child nodes via a single compound command so undo reverts cleanly as one step.
   - Moving a `Group` translates the `Group` and all descendant `bounds` by `(dx, dy)` atomically.
9. **Visibility conflict check:** Setting `visible` on a node that defines `stateBindings.visible` is forbidden (and vice versa), matching `page.schema.json` `allOf` rules.
10. **Responsive tracking:**
    - Base node properties always represent `app.defaultBreakpoint`.
    - Editing a non-default breakpoint writes **only the delta** into `node.responsive[bp]` (shallow-merged sub-objects: `bounds`, `visible`, `order`, `layout`, `sizing`, `typography`, `style`; explicit `null` clears inherited `minWidth`/`maxWidth`/`minHeight`/`maxHeight`/`aspectRatio`).
    - In `responsiveLayouts[bp]`, every existing node ID may appear **at most once** as `{ "ref": "<id>" }`; layout-only structural wrappers use `_bp_*` IDs (the sole exception where the Tracker itself creates `_bp_*` IDs).

---

## 6. Transactional Command API & Undo/Redo

All mutations to `SceneDocument` **must** pass through `tracker.dispatch(command)`. Direct mutation of `SceneNode` objects outside commands is forbidden.

### 6.1 Execution Pipeline
```text
dispatch(cmd)
  1. Snapshot touched nodes / index entries (copy-on-write)
  2. cmd.execute(draft)
  3. Assert Hard Structural Invariants (§5.2)
     ├─ FAIL → Restore snapshot immediately, return { ok: false, errors } (zero partial state)
     └─ PASS → Commit document, push inverse to undoStack, clear redoStack
  4. Post-commit subscribers (non-transactional):
     a. Stage Adapter incremental DOM sync
     b. Live Diagnostics (debounced browser-safe L0 + L1)
     c. UI listener notifications (inspector, layers panel, overlay)
```

- **Continuous gestures (drag/resize):** Stream preview updates through `beginTransaction(label)` → `updateTransaction(...)` → `commitTransaction()` / `cancelTransaction()`, collapsing the whole drag into **one** undo step.
- **No-op suppression:** Commands producing zero diff are dropped without pushing history.

### 6.2 Core Command Catalog
| Category | Commands |
|---|---|
| **Nodes** | `insertNode`, `deleteNode` *(atomically cleans/reports dangling refs & tombstones ID)*, `duplicateNode` *(remints IDs & remaps internal refs)*, `renameNodeId` *(updates all in-scope refs & `idSource: "custom"`)* |
| **Tree & Grouping** | `reparentNode`, `reorderChild`, `wrapInContainer` *(e.g. `Row`/`Column`/`Grid`/`Stack`/`Group`)*, `unwrapContainer`, `bulkEditGroup` *(pushdown)* |
| **Geometry & Style** | `setBounds`, `translateSubtree`, `setLayout`, `setSizing`, `setStyle`, `setTypography`, `setAttributes`, `setInteractionState`, `setA11y`, `setForm`, `setNavigation` |
| **Dynamic & Data** | `convertToDynamic`, `addDynamicView`, `renameDynamicView`, `removeDynamicView`, `setStateDef`, `setStateBinding`, `setEventHandler`, `setDataModel`, `setRepeat`, `setDataColumns` |
| **Responsive & App** | `setResponsiveOverride`, `clearResponsiveOverride`, `setResponsiveLayout`, `setBreakpoint`, `setToken`, `setThemeOverride`, `setRoute` |
| **History** | `undo`, `redo`, `batch` *(composite command)* |

---

## 7. Drag/Drop & Reparenting Matrix

Behavior is determined by the **target container type** under the pointer (`contentBox` hit-test in canvas coordinates, deepest eligible container first):

| Target container | Drop behavior | Modifier override |
|---|---|---|
| **Flow container** (`Row`, `Column`, `Grid` with explicit `layout`) | **Flow reorder**: computes insertion index along main axis (`row` = X, `column` = Y, `grid` = row-major cell), draws insertion indicator bar on overlay, updates `childrenOf` order. Does **not** write freeform overlap offsets. | `Alt` (Windows) / `Option` (macOS) detaches from parent flow during drag or forces reparent out to nearest ancestor container. |
| **`Stack` or freeform root** (no `layout` / overlapping allowed) | **Freeform move**: writes snapped canvas-absolute `bounds.{x, y}` directly; preserves `zIndex` order. | `Shift` locks movement to horizontal or vertical axis. |
| **`Group`** | Moves the entire `Group` subtree by `(dx, dy)` when not isolated; dropping *inside* an isolated `Group` appends child and expands `Group.bounds` union. | Double-click enters/isolates the `Group` (`focusedContainerId`). |
| **`Dynamic` node** | Reparenting drops into the **currently active view root** (`dynamic.views[activeView]`), never directly into `Dynamic.children`. | Blocked if the target view has no container root or if the node is non-container leaf. |
| **Non-container leaf** (`Button`, `Text`, `Input`, etc.) | **Rejected as drop target** (never nests children). Falls back to nearest valid container ancestor. | — |

### Reparenting Rules on Cross-Container Drop
1. Compute the drop target's **content box** (`bounds` minus resolved `layout.padding` and `shapeSafePadding` if shaped).
2. Reject drops that would create a **cycle** (dropping an ancestor into its own descendant) or exceed optional `limits.maxDepth`.
3. Reject drops targeting a node outside the current **`componentReference` / `repeat` scope** if dangling in-scope refs would result (unless user confirms detaching those refs).
4. Recompute `bounds.{x, y}` keeping visual canvas-absolute position unchanged when moving into `Stack`/freeform, or reflow via Stage Adapter when moving into a flow container.

---

## 8. Snapping, Guides & Spatial Indexing

- **Spatial index (v1):** Simple **linear scan** over visible sibling and parent candidates in the active artboard/view (`<500` nodes runs in `<0.1ms` per pointer frame).
  - **Upgrade trigger:** Swap behind the `SpatialIndex` interface to an R-tree (e.g., `rbush`) only if profiling shows frame budgets exceeded above ~500 visible nodes.
- **Tolerance:** **6px screen-space**, converted to canvas-space as `snapTolerance = 6 / camera.zoom` so snapping feels identical at 25%, 100%, and 400% zoom.
- **Snap targets (priority order):**
  1. Parent **content box** edges & center (inner bounds after `layout.padding` / `shapeSafePadding`).
  2. Sibling **outer edges** (`left`, `centerX`, `right`, `top`, `centerY`, `bottom`).
  3. **Equal spacing / gaps** between adjacent aligned siblings in the same row/column.
  4. **Canvas grid** (configurable `gridSize`, default `8px`) when no object guide wins.
- **Bypass:** Holding `Ctrl` (Windows) / `Cmd` (macOS) temporarily disables snapping for the active drag.
- **Guides output:** The snapping solver returns `{ snappedBounds, guides: GuideLine[] }` (`edge`, `center`, `gap` segments in canvas coordinates); the parent SVG overlay renders them with crisp pixel-aligned lines and gap badges.

---

## 9. Live Validation Bridge & 3-Tier Verification

The Tracker reuses Engine 2's **exact diagnostic format** (`{ code, severity, layer, nodeId, breakpoint, path, message }` from [diagnostics.js](../compiler/src/diagnostics.js)) and **exact verification report contract** (`verification-report.json` v1.0 validated against [VERIFICATION_REPORT_SCHEMA](../compiler/src/verify/report-schema.js)).

### 9.1 Browser-Safe `l0-validator` Refactor
Currently [l0-validator.js](../compiler/src/layers/l0-validator.js) imports `node:fs`, `node:path`, `node:url` and calls `readFileSync(...)` at module top-level to compile Ajv schemas.

**Required refactor:**
- Extract **`Editor/compiler/src/layers/l0-validator-core.js`**: pure ES module accepting pre-loaded `{ widgetsJson, widgetsSchema, appSchema, pageSchema }` and exposing `createLayer0Validator(schemas)` → `validateLayer0Core(appObj, pageObj, options)`. Zero Node built-ins; runs natively in browser and Node.
- Keep **`Editor/compiler/src/layers/l0-validator.js`**: thin Node wrapper loading JSON files from disk and delegating to `l0-validator-core.js` (100% backwards-compatible CLI/tests).
- Reuse **`Editor/compiler/src/layers/l1-positioning.js`** (`runPositioning`) directly in the browser — it is already pure JS with zero Node imports.

### 9.2 Three-Tier Verification Architecture
| Tier | Trigger | Checks executed | Surface on Canvas |
|---|---|---|---|
| **Tier 1 — Live** | Debounced (~120ms) after every command commit | Hard Tracker invariants (§5.2) + browser-safe `l0-validator-core.js` + pure-JS `l1-positioning.js` (containment, non-`Stack` overlap, `layout` vs `bounds`, `hug` contradiction) | Red/amber outline rings & badges on SVG overlay + Diagnostics panel (click → select & zoom to node) |
| **Tier 2 — Verify Code** | On-demand (**Verify** button / pre-save) | Exports `app.json` + `page.<id>.json`, compiles via Engine 2 (`L0`–`L5`, `verifyHooks: true`), measures rendered `[data-antidom-id]` rects across **every breakpoint, `Dynamic` view, and `repeat` state** via `compiler/src/verify/index.js` (`yoga-verifier`, `playwright-verifier`, `contrast-auditor`) or a hidden verification iframe | **Ghost delta overlay**: solid box = canvas `bounds`, dashed box = compiled `Page.ui.js` rendered rect, color-coded by `tolerancePx` (default `2px`) with `Δx / Δy / Δw / Δh` callouts |
| **Tier 3 — Export Gate** | Production export / CLI `--strict` | Full `verification-report.json` v1.0 validated against `VERIFICATION_REPORT_SCHEMA`, promoting `STRICT_PROMOTED_WARNINGS` to errors | **Hard-blocks export** if `passed === false` (or `errors.length > 0`) |

---

## 10. Reliability Guarantees & Round-Trip Test Gate

Because Engine 2 depends completely on Tracker output, these **5 structural guarantees** are mandatory before calling the Tracker production-ready:

1. **No silent schema drift:** Every mutation goes through typed Commands; `l0-validator-core.js` runs live; Export/Compile hard-blocks on any L0 error.
2. **No `hug` feedback loops or zoom drift:** Strict axis ownership, gesture suppression, `0.5px` epsilon guard, undo isolation, canonical unzoomed canvas `px`.
3. **No broken IDs, refs, or topology:** Centralized ID manager (`_` reserved, tombstones, duplicate remint + ref remap), atomic dangling-ref cleanup, post-command invariant assertions.
4. **No Stage ↔ Compiler divergence:** Stage Adapter mirrors Engine 2 normalization (`reference: false`, `target: null`, `containerMethod`, `Button` `'rectangle'`, `Stack` `pinEdges`, `Group` wrapper ID preservation, `shapeSafePadding`).
5. **No partial/corrupted state:** Copy-on-write transactional commands with automatic rollback on invariant failure.

### Required Verification Suite (CI Gate)
- **Unit & invariant tests:** Every command tested for execute + undo + redo + invariant preservation + negative rejection (cycle reparent, `_`-prefixed ID, non-container child drop, `hug` on unsupported axis, `Dynamic` enum mismatch, visibility conflict).
- **Ref-remapping & deletion tests:** Duplicating a subtree with internal `form.errorNodeId` / `action.target` / `a11y.labelFor` remaps cleanly; deleting a referenced node resolves/cleans atomically; undo restores both node and reference.
- **Anti-loop `hug` test:** Simulated subpixel `ResizeObserver` oscillation (`44.0`, `44.2`, `43.9`) settles immediately with zero extra undo entries and zero drift.
- **End-to-end Tracker → Engine 2 Round-Trip Test:** Scripted Tracker commands build representative screens (login card, mixed flow + `Stack` overlap, `Group` bulk-edit, `Dynamic` multi-view, `responsive` overrides) → export `app.json` + `page.<id>.json` → compile through Engine 2 (`L0`–`L5`) with **0 errors** → pass `playwright-verifier` with all `nodeDeltas` within `tolerancePx`.

---

## 11. Folder Structure & Persistence Workflow

```text
d:\CODE\Html\Editor\
├── compiler/            # Existing Engine 2 (add layers/l0-validator-core.js)
├── schema/              # Existing v1.0 schemas & compiler-rules.md
├── widgets.json         # Existing registry (v2.0.0)
├── tracker/             # NEW — Pure ES module Canvas Tracker (zero UI framework coupling)
│   ├── src/
│   │   ├── model/       # SceneDocument, EditorState, scopes, index helpers
│   │   ├── commands/    # Transactional command classes, undo/redo, batching
│   │   ├── invariants/  # ID Manager, tree/ref/Dynamic/Group assertions
│   │   ├── layout/      # Camera math, snapping solver, SpatialIndex, reparent hit-test
│   │   ├── stage/       # Iframe Stage Adapter, ResizeObserver hug sync, L2/L3 normalizer
│   │   ├── validation/  # Debounced l0-validator-core + l1-positioning + Tier 2/3 bridge
│   │   └── io/          # Serializer/deserializer (app.json, page.<id>.json, .editor.json)
│   └── tests/           # Unit, negative, hug anti-loop, and Engine 2 round-trip tests
└── engine1/             # NEW — Visual Canvas shell, overlay, panels & CLI bridge (see Engine1.md)
```

### Save / Load / Compile / Verify Workflow
1. **Load:** Read `app.json` + `page.<id>.json` + optional `<pageId>.editor.json` → validate via `l0-validator-core.js` → hydrate `SceneDocument` + `EditorState` → mount Stage `<iframe>`.
2. **Edit:** User actions dispatch transactional commands → invariants verified → Stage synced → Tier 1 live diagnostics updated.
3. **Save:** Serialize canonical JSON (deterministic key ordering, **no** `relativeBounds`, **no** ephemeral editor state) to `app.json` + `page.<id>.json`; write UI state to `<pageId>.editor.json`.
4. **Verify / Compile:** Invoke Engine 2 (`antidom` CLI or local dev bridge) to produce `Page.ui.js` (never touching `Page.logic.js`) and `verification-report.json` → render Tier 2 ghost delta overlays on the canvas.
