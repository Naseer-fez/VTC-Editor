# Engine 1 Specification (Visual Canvas & Prototype Shell — Anti-DOM v1.0)

Authoritative specification for **Engine 1**, the visual editor shell built on top of the **real, UI-agnostic Canvas Tracker** defined in [CanvasTracker.md](./CanvasTracker.md).

**Strategy (Locked):** Build the **real, production-grade `Editor/tracker/`** now, and pair it with a **minimal, close-to-working Vanilla prototype shell (`Editor/engine1/`)** to test and inspect the entire pipeline end-to-end (`Canvas → Tracker → Anti-DOM v1.0 JSON → L0/L1 → Page.ui.js → Verify`). Because the shell is strictly a thin subscriber over `tracker.dispatch()` / `tracker.subscribe()`, it can later be replaced by a full editor framework (e.g., React/Preact/Solid + Tauri v2) without rewriting the Tracker or Engine 2.

**Source-of-truth contracts:** [CanvasTracker.md](./CanvasTracker.md), [compiler-rules.md](../schema/compiler-rules.md), [page.schema.json](../schema/page.schema.json), [app.schema.json](../schema/app.schema.json), and [widgets.json](../widgets.json) (`registryVersion: "2.0.0"`).

---

## 1. Architecture & Strict Boundary

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Engine 1 Shell (Vanilla HTML / CSS / ES Modules + Vite — Swappable)    │
│  ┌─────────────┐  ┌──────────────────────────────┐  ┌────────────────┐  │
│  │ Left Pane   │  │ Center Stage Viewport        │  │ Right Pane     │  │
│  │ • Widgets   │  │  ┌────────────────────────┐  │  │ • Inspector    │  │
│  │ • Layers    │  │  │ Parent SVG/HTML Overlay│  │  │ • Diagnostics  │  │
│  │             │  │  ├────────────────────────┤  │  │                │  │
│  │             │  │  │ Same-Origin <iframe>   │  │  │                │  │
│  │             │  │  │ (real Framework/UI.js) │  │  │                │  │
│  │             │  │  └────────────────────────┘  │  │                │  │
│  └─────────────┘  └──────────────────────────────┘  └────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Pipeline X-Ray Drawer (JSON | L0/L1 | Emitted JS | Verify Report) │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└───────────────┬─────────────────────────────────────────▲───────────────┘
                │ tracker.dispatch(cmd)                   │ tracker.subscribe(...)
                ▼                                         │
┌─────────────────────────────────────────────────────────────────────────┐
│ Canvas Tracker (`Editor/tracker/` — REAL, Production-Grade, UI-Agnostic)│
│  SceneDocument · Commands · Invariants · ID Manager · Snapping · Stage  │
└───────────────┬─────────────────────────────────────────▲───────────────┘
                │ app.json + page.<id>.json               │ diagnostics / report
                ▼                                         │
┌─────────────────────────────────────────────────────────────────────────┐
│ Local Vite / Node Dev Bridge  ──►  Engine 2 (`Editor/compiler/`)        │
│  • Read/Write project JSON & .editor.json                               │
│  • Compile `Page.ui.js` (never touches `Page.logic.js`)                 │
│  • Run Tier 2/3 Verification (`verify/index.js` + Playwright + Yoga)    │
└─────────────────────────────────────────────────────────────────────────┘
```

### Key Boundary Rules
1. **Zero editor state in Framework CSS:** Shell styles are isolated plain CSS. `Framework/UI.js` runs **only** inside the stage `<iframe>`.
2. **Zero business logic in DOM handlers:** Every UI event (drag end, resize end, inspector blur, delete key, layer reorder) translates strictly to `tracker.dispatch(command)`.
3. **Zero premature optimization:** Prioritize correctness, clarity, and observability over micro-optimizations (no virtualized trees, no R-tree until >500 nodes, no custom canvas rendering engine).
4. **Future swap guarantee:** No `document.*` calls from Engine 1 panels leak into `Editor/tracker/src/model`, `commands`, `invariants`, `layout`, or `io`.

---

## 2. Shell Stack & Local Dev Bridge

| Layer | Technology | Why |
|---|---|---|
| **Prototype Shell UI** | Vanilla ES Modules + plain HTML/CSS + Vite | Matches `Framework/` and `compiler/`; isolates pipeline bugs from UI framework bugs; zero throwaway abstraction. |
| **Stage Renderer** | Same-origin `<iframe>` loading real `Framework/UI.js` | Exact visual fidelity (0 drift), real `html[data-theme]`, real `loadStylesheets()`, real `@media` breakpoints, native `ResizeObserver` for `hug`. |
| **Local Dev Bridge** | Small Vite dev-server plugin (Node ESM) | Reads/writes real `app.json`, `page.<id>.json`, `<pageId>.editor.json`, triggers Engine 2 compile (`Page.ui.js`), and invokes `compiler/src/verify/index.js` for Tier 2/3 verification. |

### Dev Bridge Endpoints (Localhost Only)
| Endpoint | Purpose |
|---|---|
| `GET /api/project` | Loads `app.json`, `page.<id>.json`, optional `<pageId>.editor.json`, `widgets.json`, and v1.0 schemas. |
| `POST /api/project/save` | Writes deterministic `app.json` + `page.<id>.json` (no `relativeBounds`) + `<pageId>.editor.json`. |
| `POST /api/compile` | Runs Engine 2 (`L0`–`L5`), returns `{ code, diagnostics }` and optionally writes `Page.ui.js` (never `Page.logic.js`). |
| `POST /api/verify` | Runs `compiler/src/verify/index.js` (`mode: 'structural' | 'visual' | 'both'`), returns `verification-report.json` v1.0. |

*(Tier 1 live validation runs **directly in the browser** via `l0-validator-core.js` + `l1-positioning.js`, with zero round-trip latency.)*

---

## 3. Workspace Layout (3-Pane + Pipeline X-Ray Drawer)

### Top Bar (Minimal)
- Project / page name + dirty indicator (`*`).
- **Breakpoint switcher** (generated dynamically from `app.json.breakpoints`; single active artboard iframe in v1).
- **Theme switcher** (applies `html[data-theme="<name>"]` inside the stage iframe).
- **Floating Mode Pill:** `Edit` | `Preview` | `Verify`.
- **Undo / Redo**, **Save**, **Compile**, **Verify**, and **X-Ray Drawer** toggle.

### Left Pane (Tabs: `Widgets` | `Layers`)
- **Widgets Palette:** Auto-populated from `widgets.json` (never hardcoded lists). Grouped cleanly into:
  - *Layout Builtins:* `Row`, `Column`, `Grid`, `Stack`, `Group`, `Dynamic` *(v2 UI for state tabs)*
  - *Containers:* `Card`, `Form`, `Dialog`, `Nav`, `Header`, `Main`, `Section`, `Footer`
  - *Inputs & Controls:* `Button`, `Input`, `Textarea`, `Select`, `Checkbox`, `Radio`, etc.
  - *Content & Media:* `Text`, `Link`, `Image`, `Video`, `Audio`, `Canvas`, `Table`, `List`, `Banner`, `Loader`, `Progress`, etc.
  - Supports **click-to-insert** (into focused/root container) and **drag-from-palette → drop onto stage**.
- **Layers Tree:** Reflects `SceneDocument.childrenOf` hierarchy, with drag-reorder / reparent, visibility toggle, lock toggle, rename (`name` vs `id`), `Group` expand/collapse, and selection highlight synced with the stage overlay.

### Center Stage Viewport
- **Single Active Artboard** sized to `app.breakpoints[activeBreakpoint].canvas` (default breakpoint uses `page.canvas`), centered in a pan/zoom viewport (`Space + drag` pan, `Ctrl/Cmd + wheel` zoom, `Fit` shortcut).
- **Iframe Layer:** Real `Framework/UI.js` DOM + compiled `--tok-*` CSS custom properties.
- **Parent SVG/HTML Overlay Layer:**
  - *Edit mode (`pointer-events: auto`):* Hover outline, selection box, 8-point resize handles (disabled/dimmed on `hug` or `fill` axes with tooltip explaining why), `Group` isolation breadcrumb bar, drag insertion bar (flow containers), snap guide lines + gap badges, marquee box select, Tier 1 diagnostic badges.
  - *Preview mode (`pointer-events: none`):* Direct interaction with real Framework widgets inside the iframe (focus, typing, hover/active states, scrolling).
  - *Verify mode:* Keeps overlay visible showing **Tier 2 Ghost Delta Overlays** — solid box = canvas `bounds`, dashed box = actual compiled `Page.ui.js` rendered rect from `nodeDeltas`, color-coded green (`≤ tolerancePx`), amber, or red with `Δx / Δy / Δw / Δh` callouts.

### Right Pane (Tabs: `Inspector` | `Diagnostics`)
- **Inspector (Context-Sensitive, Auto-Driven by `widgets.json`):**
  - *Identity:* `id` (renaming flips `idSource: "custom"`), `name`, `widget`, `variant` (validated against `variants`/`shapes`), `visible`, `zIndex`, `order`.
  - *Geometry & Sizing:* `bounds` (`x`, `y`, `width`, `height` in canvas `px`), `sizing` (`width`/`height` mode picker blocking unsupported `"hug"` axes per `widgets.json`), `flex`, `flexShrink`, `min/max`, `aspectRatio`, `overflow`, `pinEdges` (for `Stack` children).
  - *Layout (containers only; hidden on `Group`):* `direction`, `gap`/`rowGap`/`columnGap`, `padding` (`top`/`right`/`bottom`/`left`), `alignItems`, `justifyContent`, `wrap`, `reverse`, `columns`.
  - *Style & Typography:* `fill`, `stroke`, `shadow`, `background`, `color`, `borderRadius`, `opacity` + typography preset/fields (`$token` picker reading `app.json.tokens`).
  - *Attributes:* Generated dynamically from `widgets.json.widgets[w].attributes` (excluding `forbiddenAttributeKeys`).
  - *A11y (v1 basics):* `label`, `headingLevel`, `decorative`, `role`.
  - *Page / App Settings (when nothing selected):* `canvas`/`viewport` size, `app.json.tokens`, `app.json.breakpoints`.
- **Diagnostics Tab:** Lists all Tier 1 (`L0`, `L1`, Tracker invariants) and Tier 2/3 (`VERIFY`) items using the unified Engine 2 `Diagnostic` shape. Clicking any row selects the node, expands parent layers, and pans/zooms it into view.

### Pipeline X-Ray Drawer (Collapsible Bottom Panel — Essential for Prototype)
Read-only live view showing the exact pipeline transformation step-by-step:
1. **JSON Tab:** Live serialized `page.<id>.json` and `app.json` (verifies clean v1.0 output, zero `relativeBounds`, zero editor state).
2. **L0 / L1 Tab:** Live schema validation status + computed `node._l1` (`relativeBounds`, `contentBox`, containment, overlap, layout cross-check).
3. **Emitted JS Tab:** Live/on-demand compiled `Page.ui.js` preview from `/api/compile`.
4. **Verify Tab:** Summary of `verification-report.json` (`passed`, `errors`, `warnings`, `unexecutedChecks`, sortable `nodeDeltas` table).

---

## 4. Core Interactions & Shortcuts (v1)

| Action | Interaction / Shortcut |
|---|---|
| Select / Multi-select | Click / `Shift + Click` / Marquee drag on empty canvas |
| Enter / isolate `Group` or Container | Double-click container (breadcrumb bar exits) |
| Inline text edit (`Text`, `Button`, `Link`) | Double-click leaf node → positioned overlay input matching computed font/metrics → `Enter` commits `setAttributes`, `Esc` cancels |
| Move / Nudge | Drag on stage / Arrow keys (`1px`), `Shift + Arrow` (`10px`) |
| Flow reorder vs. Freeform move | Follows [CanvasTracker.md](./CanvasTracker.md) §7 (`Alt` overrides reparent/detach) |
| Bypass snapping | Hold `Ctrl` (Windows) / `Cmd` (macOS) while dragging |
| Axis lock | Hold `Shift` while dragging or resizing |
| Group / Ungroup | `Ctrl/Cmd + G` / `Ctrl/Cmd + Shift + G` |
| Duplicate / Delete | `Ctrl/Cmd + D` / `Delete` or `Backspace` |
| Undo / Redo | `Ctrl/Cmd + Z` / `Ctrl/Cmd + Shift + Z` (or `Ctrl + Y`) |
| Pan / Zoom | `Space + drag` / `Ctrl/Cmd + Wheel` / `Ctrl/Cmd + 0` (reset 100%) / `Ctrl/Cmd + 1` (fit) |
| Save / Compile / Verify | `Ctrl/Cmd + S` / `Ctrl/Cmd + Shift + B` / `Ctrl/Cmd + Shift + V` |

---

## 5. Phased Scope (`v1` Prototype → `v2` Full Editor → `v3` Advanced)

| Phase | Included Scope |
|---|---|
| **v1 (Current Prototype Goal)** | • Full real `Editor/tracker/` with all 5 reliability guarantees & round-trip tests<br>• Vanilla shell: 3-pane layout, single active artboard iframe, overlay, marquee, drag/drop (flow + `Stack`), resize, snapping/guides, inline text edit<br>• `Widgets` palette (all 32 widgets + builtins from `widgets.json`) + `Layers` tree<br>• Core Inspector (`id`/identity, `bounds`, `sizing`, `layout`, `style`, `typography`, `$token` picker, `attributes`, basic `a11y`) + `app.json` tokens & breakpoints<br>• Tier 1 live validation (`l0-validator-core.js` + `l1-positioning.js`) + Diagnostics tab<br>• Local Vite dev bridge (`/api/project`, `/api/compile`, `/api/verify`) + **Pipeline X-Ray Drawer** |
| **v2 (Post-Prototype Framework Upgrade)** | • Evaluate & optionally swap shell to React/Preact/Solid + Tauri v2 (reusing `Editor/tracker/` unchanged)<br>• Visual **`Dynamic` state tab recorder** (`idle` / `loading` / `error` tabs switching live on stage)<br>• **`responsive` override indicators** & `responsiveLayouts` visual editing + optional multi-artboard side-by-side<br>• Visual **`events` / `actions` builder**, `stateBindings`, `form` validation rules, `dataModel` & `repeat` bindings<br>• Full interactive **Tier 2 Ghost Delta Overlay** in Verify mode |
| **v3 (Scale & Extensibility)** | • Reusable custom `components` manifest, props & slot authoring<br>• In-editor `$computed` helper editing synced safely to `Page.logic.js`<br>• Full theme editor (`app.json.themes`) + visual regression snapshot history + `--strict` Export Gate UI |

---

## 6. Folder Structure (Prototype)

```text
d:\CODE\Html\Editor\
├── tracker/             # REAL production Canvas Tracker (see CanvasTracker.md §11)
└── engine1/             # Minimal Vanilla prototype shell (swappable later)
    ├── index.html
    ├── vite.config.js   # Includes local Node dev bridge plugin (/api/project, /api/compile, /api/verify)
    ├── package.json
    ├── stage.html       # Minimal same-origin iframe entry loading ../Framework/UI.js
    └── src/
        ├── main.js      # Bootstraps Tracker + mounts shell panels
        ├── styles.css   # Minimal isolated editor chrome CSS
        ├── api/         # Fetch client for local dev bridge
        ├── overlay/     # SVG/HTML selection, resize handles, guides, inline text editor, ghost deltas
        ├── panels/      # widgets.js, layers.js, inspector.js, diagnostics.js, topbar.js
        └── xray/        # Pipeline X-Ray drawer (JSON, L0/L1, Emitted JS, Verify Report)
```

---

## 7. Recommended Build Order (Prototype Milestone)

1. **Refactor `l0-validator-core.js`:** Split browser-safe validation core out of [l0-validator.js](../compiler/src/layers/l0-validator.js); verify existing Engine 2 unit/integration tests still pass (`npm run test:unit`).
2. **Build real `Editor/tracker/`:** Model, ID manager, invariants, commands + undo/redo, hybrid `hug` sync, snapping, stage adapter, serialization. Pass Tracker unit/negative/anti-loop tests and **Engine 2 round-trip test**.
3. **Build minimal `Editor/engine1/` shell:** Vite + local dev bridge, `stage.html`, overlay, Widgets/Layers/Inspector/Diagnostics panels, and Pipeline X-Ray Drawer.
4. **Live smoke test:** Load [page.login.json](../schema/examples/page.login.json) (+ `app.json`), drag/edit/group/undo live, inspect JSON → L0/L1 → `Page.ui.js` → Verify report in the X-Ray Drawer, then decide on the final UI framework/desktop shell for Engine 1 v2.
