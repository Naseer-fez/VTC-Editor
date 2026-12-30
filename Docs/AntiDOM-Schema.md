# Anti-DOM Schema (v0.1)

The single JSON contract passed from **Canvas Tracker** to **Engine 2** (see [PRD.md](./PRD.md) and [Engine2.md](./Engine2.md)). It combines the tree, positional data, component attributes, optional layout/sizing rules, and optional dynamic behavior in one language-agnostic file.

- **Goal:** 100% deterministic compilation (no computer vision, no runtime AI).
- **Output split:** Engine 2 regenerates `Page.ui.js`; the developer owns `Page.logic.js`.
- **Shared registry:** `widgets.json` lists widgets from `../Framework/`; layout primitives are built into Engine 2.
___
# Why It Is Designed This Way

- **`bounds` + `relativeBounds` + `sizing`:** Fixed `px` breaks on smaller screens; pure `%` shrinks/bloats heights like `44px` inputs. Storing `bounds` (exact input math, **never emitted as `x, y` in `Page.ui.js`**), `relativeBounds` (normalized `0.0–1.0` ratios for verification and proportions), and `sizing` (responsive behavior) handles every screen size:

| Strategy (400px card, 336×44px input on `1280×720`) | `1920×1080` | `390×844` |
|---|---|---|
| Pure fixed `px` | Stuck left (`440px` vs `1080px` right) | Off-screen (`440..840 > 390`) |
| Pure canvas `%` | Bloated `504×66px` input | Unusable `102×52px` input |
| **`bounds` + `relativeBounds` + `sizing`** (`maxWidth: 440`, `minWidth: 320`, input `fill`/`fixed`) | Centered `440px` card, `376×44px` input | Centered `320px` card, `256×44px` input |

- **Full field names:** `width`, `height`, `minWidth`, `relativeBounds`, `attributes`, and `padding: { top, right, bottom, left }` keep the JSON readable without guessing abbreviations.
- **One inline `attributes` object:** Matches `../Framework/` (`Gateway.create(registry, variant, attributes)`). Allowed keys live in `widgets.json`; actual values live inline on each node so nothing drifts out of sync.
- **`id`, `idSource`, and `name`:** `id` is the stable handle for `ui.get(id)`. `idSource` tracks whether it was generated or user-set. `name` is just a label the user can rename anytime without breaking code.
- **`Group` pushes bulk edits in Engine 1:** Changing an attribute on a `Group` updates its children directly in the editor, so every node in JSON stays self-contained with no inheritance rules in Engine 2.
- **Dynamic behavior in 3 separate parts (no raw JS in JSON):** Local styling (`interactionStates`), optional pub/sub triggers (`signals` + `events` + `reactions`), and multi-view slots (`Dynamic` with `views`). Custom JS stays in `Page.logic.js`.
- **No-CV browser check:** Comparing `element.getBoundingClientRect()` on a blank HTML page sized to `canvas` against `bounds` and `relativeBounds` gives exact math verification.
___
# Blueprint

Optional fields are omitted when unused.

```json
{
  "schemaVersion": "0.1",
  "page": { "id": "login", "title": "Login" },
  "viewport": { "width": 1280, "height": 720, "unit": "px" },
  "canvas": { "width": 1280, "height": 720, "unit": "px" },
  "signals": { "signalName": { "description": "optional", "emittedFromLogic": false } },
  "root": {
    "id": "unique_id",
    "idSource": "generated",
    "name": "Human Label",
    "widget": "Column",
    "variant": "default",
    "bounds": { "x": 0, "y": 0, "width": 1280, "height": 720 },
    "relativeBounds": { "relativeTo": "canvas", "x": 0, "y": 0, "width": 1, "height": 1 },
    "zIndex": 0,
    "visible": true,
    "layout": { "gap": 16, "padding": { "top": 0, "right": 0, "bottom": 0, "left": 0 }, "alignItems": "stretch", "justifyContent": "start" },
    "sizing": { "width": "fill", "height": "hug", "minWidth": 0, "maxWidth": 1200 },
    "attributes": {},
    "interactionStates": { "hover": { "attributes": {} } },
    "events": { "click": [{ "action": "emitSignal", "signal": "signalName" }] },
    "reactions": { "signalName": [{ "action": "show" }] },
    "children": [],
    "componentReference": { "name": "CustomCard", "version": "1", "overrides": {} },
    "dynamic": { "defaultView": "idle", "views": { "idle": "<Node>" } },
    "verification": { "tolerancePx": 2, "relativeTolerance": 0.002, "ignorePosition": false, "ignoreSize": false, "allowOverflow": false },
    "metadata": { "label": "optional", "locked": false, "origin": "explicit" },
    "extensions": {}
  },
  "extensions": {}
}
```
___
# Top-Level Fields

| Field | Required | Type & Rules | Role |
|---|---|---|---|
| `schemaVersion` | Yes | string (`"0.1"`) | Unsupported versions are rejected. |
| `page` | Yes | `{ id, title }` | `id` matches `^[a-z][a-zA-Z0-9_-]*$`; `title` non-empty. Used for output naming and title. |
| `viewport` | Yes | `{ width, height, unit: "px" }` | Initial visible screen area (`width, height` finite, `> 0`). |
| `canvas` | Yes | `{ width, height, unit: "px" }` | Full design artboard (may be taller than `viewport` on scrolling pages; `width, height` finite, `> 0`). |
| `signals` | No | `{ [name]: { description?, emittedFromLogic? } }` | Declares named signals referenced by `events` / `reactions`. Key matches `^[a-z][a-zA-Z0-9_-]*$`. |
| `root` | Yes | Node | Single root node of the page. |
| `extensions` | No | object | Feature-keyed bag (e.g. `"editor"`, `"motion"`). Unknown keys inside are preserved and ignored. |
___
# Node Fields

| Field | Required | Type / Default | Role |
|---|---|---|---|
| `id` | Yes | string | Globally unique handle for `ui.get(id)` (see ID Rules). |
| `idSource` | Yes | `"generated" \| "custom"` | Marks whether Engine 1 generated a hash or the user chose the ID. |
| `name` | Yes | non-empty string | Renameable human label used in layers and messages. |
| `widget` | Yes | string | Built-in (`Row`, `Column`, `Grid`, `Stack`, `Group`, `Dynamic`) or listed in `widgets.json`. |
| `variant` | No | string (widget default) | First argument to `Gateway.create(registry, variant, attributes)`. |
| `bounds` | Yes | `{ x, y, width, height }` | Canvas-absolute pixels (finite; `width, height > 0`). Compiler input only. |
| `relativeBounds` | Yes | `{ relativeTo, x, y, width, height }` | Ratios (`width, height > 0`). `relativeTo` is `"canvas"` on `root`, `"parent"` everywhere else (for a `Dynamic` view root, `parent` is the `Dynamic` node). |
| `zIndex` | No | integer (`0`) | Stacking order when siblings overlap. |
| `visible` | No | boolean (`true`) | Initial visibility (e.g., `false` for a hidden `Loader` or modal). |
| `layout` | No | object (inferred if omitted) | Declared container rules, cross-checked against child `bounds`. |
| `sizing` | No | object (inferred if omitted) | Explicit Layer 4 responsive overrides. |
| `attributes` | No | object (`{}`) | Inline widget attributes checked against `widgets.json`. |
| `interactionStates` | No | object | Keys: `hover`, `active`, `focus`, `disabled`. Each holds `{ attributes }`. |
| `events` | No | `{ [eventName]: Action[] }` | Event handlers (e.g. `click`, `input`, `change`, `submit`, `focus`, `blur`, `close`). |
| `reactions` | No | `{ [signalName]: Action[] }` | Listeners for declared top-level `signals`; run in document tree order. |
| `children` | No | `Node[]` | Only on container primitives (except `Dynamic`) and widgets with `"isContainer": true`. |
| `componentReference` | No | `{ name, version?, overrides? }` | Keeps a reusable custom component intact in Layer 2 (no raw `children`). |
| `dynamic` | `Dynamic` only | `{ defaultView, views: { [k]: Node } }` | Required when `widget === "Dynamic"`, forbidden otherwise. |
| `verification` | No | object (defaults below) | Per-node tolerances/flags for validation and real browser comparison. |
| `metadata` | No | `{ label?, locked?, origin? }` | `origin`: `"explicit" \| "grouped" \| "imported"`. Ignored when emitting JS. |
| `extensions` | No | object | Feature-keyed bag preserved and ignored by validation. |

### Exact `relativeBounds` Formulas (4 decimal places recommended)
- `"canvas"`: `x = bounds.x / canvas.width`, `y = bounds.y / canvas.height`, `width = bounds.width / canvas.width`, `height = bounds.height / canvas.height`
- `"parent"`: `x = (bounds.x - parent.bounds.x) / parent.bounds.width`, `y = (bounds.y - parent.bounds.y) / parent.bounds.height`, `width = bounds.width / parent.bounds.width`, `height = bounds.height / parent.bounds.height`

### `layout`, `sizing`, and `verification` Sub-Fields
- **`layout`** (containers only): `gap`, `rowGap`, `columnGap` (all `>= 0`; axis gaps override `gap`), `padding: { top, right, bottom, left }` (all 4 required, `>= 0`), `alignItems` (`start | center | end | stretch`), `justifyContent` (`start | center | end | space-between | space-around | space-evenly`), `wrap` (boolean), `reverse` (boolean), `columns` (integer `>= 1`, for `Grid`).
- **`sizing`**: `width` / `height` (`fill | hug | fixed | flex | percent | aspectRatio`), `flex` (`>= 0`), `minWidth`, `maxWidth`, `minHeight`, `maxHeight` (`>= 0`, `min <= max`), `aspectRatio` (`> 0`, width ÷ height), `alignHorizontal` (`left | center | right | stretch`), `alignVertical` (`top | center | bottom | stretch`), `pinEdges` (unique subset of `top | right | bottom | left`, for `Stack`/overlays).
- **`verification`**: `tolerancePx` (`>= 0`, default `1` for containment and `2` for layout/browser checks), `relativeTolerance` (`>= 0`, default `0.002`), `ignorePosition` (`false`), `ignoreSize` (`false`), `allowOverflow` (`false`).

### `attributes` Rules (Matching `../Framework/`)
- Never put `reference` inside `attributes` (Layer 5 normalizes `Gateway.js`'s return-type difference between DOM elements and `ComponentReference`).
- Never put JS functions (for example `Banner`'s `onClose` maps to `events.close`).

### Actions (Used in Both `events` and `reactions`)
Always arrays. **No `target` field in v0.1** — actions affect the owning node, emit a signal, or call a handler in `Page.logic.js`.

| `action` | Extra Field | Allowed On | Effect |
|---|---|---|---|
| `"show"` / `"hide"` / `"toggle"` | — | any node | Changes owning node visibility. |
| `"switchView"` | `view` (string) | `Dynamic` only | Switches to a key inside `dynamic.views`. |
| `"setAttributes"` | `attributes` (object) | any node | Updates owning node attributes (checked against `widgets.json`). |
| `"emitSignal"` | `signal` (string) | any node | Fires a declared signal (cycle-checked). |
| `"callHandler"` | `handler` (string) | any node | Calls a JS function in `Page.logic.js` (`^[a-zA-Z_$][a-zA-Z0-9_$]*$`). |

### `dynamic` Nesting
`views` must have `>= 1` key, and `defaultView` must exist in `views`. Max depth is **`2`** (a top-level `Dynamic` is depth `1`; one inside its view is depth `2`; deeper is invalid). Siblings in different views never trigger overlap warnings against each other.
___
# Built-In Primitives, `widgets.json`, and Authoring

| Primitive | `children` | `layout` | `../Framework/` | Engine 2 Behavior |
|---|---|---|---|---|
| `Row` / `Column` | Yes | Yes | Exists | Horizontal / vertical flow container. |
| `Grid` / `Stack` | Yes | Yes | Planned | 2D grid (`columns`, gaps) / layered container (`zIndex`, `pinEdges`). |
| `Group` | Yes | No | IR only | Keeps items together; Layer 3 replaces with inferred `Row`/`Column`/`Grid`/`Stack`. |
| `Dynamic` | No | No | Planned | Swaps named views inside one slot (`dynamic.views`). |

- **Three workflows, one node shape:** Explicit container (`Row`/`Column`/`Grid`/`Stack` with optional `layout` cross-checked against `bounds`), freeform (no wrapper; Layer 3 infers with `_`-prefixed IDs like `_row_1`), or group at the end (`widget: "Group"` kept intact).
- **`widgets.json`** carries its own `registryVersion` and defines each Framework widget's `isContainer` (`true` for `Card`, `Header`, `Main`, `Section`, `Footer`, `Nav`, `Form`, `Dialog`; `false` for `Button`, `Input`, `Text`, `Table`, `List`, `Progress`, `Banner`, and planned `Loader`), allowed `variants`, and `attributes` types (synced from `*_ATTRIBUTE_SCHEMA`).
___
# IDs, Data Rules, and Runtime API

- **ID rules:** Matches `^[a-z][a-zA-Z0-9_-]*$`. Prefix `_` is reserved for compiler wrappers. Globally unique across the entire file (including all `dynamic.views`). Generated hashes are seeded once at creation (never from `bounds`, `name`, or index). Duplicating always mints a new generated ID; deleting never reuses an ID in the same session; renaming `name` never alters `id`.
- **`Table` and `List`:** No `{{...}}` bindings in v0.1 (`repeat` templates reserved for later). Static preview data lives in `attributes.headers` + `attributes.data` (`Table`) or `attributes.items` (`List`), plus `attributes.emptyText`. Runtime updates happen in `Page.logic.js` via `ui.get(id).setData(rows)` / `setItems(items)`.
- **Emitted API (`Page.ui.js` ↔ `Page.logic.js`):** Always exposes `ui.get(id)`, `ui.emit(signalName, payload)`, and `ui.on(signalName, callback)`, and stamps `data-antidom-id="<id>"` on every rendered root element. When a user wants custom JS for a widget (like when a `Loader` appears), Engine 1 links a `callHandler` function directly in `Page.logic.js`.
___
# Validation Rules

**Errors (invalid file — stop compilation):**
- **E1:** Missing/unsupported `schemaVersion`, invalid `page`, invalid `viewport`/`canvas` (`<= 0`, non-finite, or `unit !== "px"`), or missing `root`.
- **E2:** Unknown key anywhere outside `extensions` (catches typos immediately).
- **E3:** Missing/invalid/duplicate `id` (including across `dynamic.views`), invalid `idSource`, or missing/empty `name`.
- **E4:** Unknown `widget` (not built-in and not in `widgets.json`).
- **E5:** Invalid `bounds` (non-finite numbers, or `width <= 0` / `height <= 0`).
- **E6:** Invalid `relativeBounds` (non-finite, `width <= 0` / `height <= 0`, or wrong `relativeTo`).
- **E7:** Invalid `attributes`, `interactionStates`, or `setAttributes` against `widgets.json`; `reference` in `attributes`; or JS functions/code strings in `attributes`/`events`/`reactions`.
- **E8:** `children` not an array, on a non-container widget, or on a `Dynamic` node.
- **E9:** `componentReference` missing `name`, unknown component, or carrying raw `children`.
- **E10:** `dynamic` missing on `Dynamic` or present on non-`Dynamic`, empty `views`, `defaultView` not in `views`, or nesting depth `> 2`.
- **E11:** Invalid `events`/`reactions` (not an action array, unknown `action`, missing required field, undeclared `signal`, bad `signal`/`handler` name, `switchView` on non-`Dynamic` or unknown `view`, or `target` field present).
- **E12:** Cycle in `emitSignal` → `reactions` (direct or multi-node loop).
- **E13:** Invalid `layout`, `sizing`, or `verification` values (bad enum, negative spacing/`flex`/tolerance, `aspectRatio <= 0`, `min > max`, `Grid` `columns < 1` or non-integer, bad/duplicate `pinEdges`).
- **E14:** Non-integer `zIndex` or non-boolean `visible`.

**Warnings (keep compiling, report node `name`, `id`, and delta):**
- **W1:** `relativeBounds` differs from `bounds` formula (default `0.002`, or `verification.relativeTolerance`).
- **W2:** Child `bounds` overflows parent `bounds` (default `1px`, or `verification.tolerancePx`; skipped if `allowOverflow: true`).
- **W3:** Siblings in a non-`Stack` container overlap without distinct `zIndex` (`0px`).
- **W4:** Declared `layout` disagrees with child `bounds` (default `2px`; for `space-between` / `space-around` / `space-evenly`, check `actualGap >= effectiveGap`).
- **W5:** `Dynamic` view root overflows parent `Dynamic` node (`1px`).
- **W6:** `Table` row length differs from `attributes.headers.length`.
- **W7:** Node `bounds` extends outside `canvas` (`0px`).
- **W8:** Signal declared but unused; emitted with zero reactions; or reacted to with zero `emitSignal` actions when `emittedFromLogic` is not `true`.
- **W9:** Deprecated field used.
___
# Real Browser Check & Future Growth

**Blank HTML canvas check (no CV):** Open `Page.ui.js` in a blank HTML page sized to `canvas.width × canvas.height`, query `[data-antidom-id="<id>"]`, and read `getBoundingClientRect()`. Verify presence (no missing/duplicate IDs), position delta (unless `ignorePosition`), size delta (unless `ignoreSize`), containment, and non-`Stack` overlap (default `2px` or `verification.tolerancePx`). Then resize to other screens (e.g., `1920×1080`, `390×844`) to check zero overflow/clipping/overlap. Write results to a separate `verification-report.json`:

```json
{ "schemaVersion": "0.1", "pageId": "login", "passed": true, "canvasSize": { "width": 1280, "height": 720 }, "errors": [], "warnings": [], "nodeDeltas": [{ "id": "submit_button", "deltaX": 0, "deltaY": 0, "deltaWidth": 0, "deltaHeight": 0, "passed": true }] }
```

**Growing without breaking old files:** Minor versions (`0.1` → `0.2`) only add optional fields; breaking changes bump the major version with a migration step. `widgets.json` versions separately (`registryVersion`). Deprecated fields warn via **W9** for at least one minor version. Reserved (not in v0.1): top-level `breakpoints`, `tokens`, `theme`, `dataBindings`; node-level `responsive`, `slots`, `motion`, `repeat`.
___
# Short Examples

Full standalone files sit right next to this doc: [sample-login.json](./sample-login.json) and [sample-users.json](./sample-users.json).

### Login Card (custom ID, `Group`, `sizing`, `interactionStates`, `events`)
```json
{
  "id": "login_card",
  "idSource": "custom",
  "name": "Login Card",
  "widget": "Card",
  "variant": "rectangle",
  "bounds": { "x": 440, "y": 248, "width": 400, "height": 224 },
  "relativeBounds": { "relativeTo": "parent", "x": 0.3438, "y": 0.3444, "width": 0.3125, "height": 0.3111 },
  "layout": { "gap": 16, "padding": { "top": 32, "right": 32, "bottom": 32, "left": 32 }, "alignItems": "stretch" },
  "sizing": { "width": "percent", "height": "hug", "minWidth": 320, "maxWidth": 440, "alignHorizontal": "center" },
  "metadata": { "origin": "explicit" },
  "children": [
    {
      "id": "grp_9b5e2c",
      "idSource": "generated",
      "name": "Credentials Group",
      "widget": "Group",
      "bounds": { "x": 472, "y": 280, "width": 336, "height": 100 },
      "relativeBounds": { "relativeTo": "parent", "x": 0.08, "y": 0.1429, "width": 0.84, "height": 0.4464 },
      "metadata": { "origin": "grouped" },
      "children": [
        { "id": "email_input", "idSource": "custom", "name": "Email", "widget": "Input", "bounds": { "x": 472, "y": 280, "width": 336, "height": 44 }, "relativeBounds": { "relativeTo": "parent", "x": 0, "y": 0, "width": 1, "height": 0.44 }, "sizing": { "width": "fill", "height": "fixed" }, "attributes": { "type": "email", "placeholder": "Email" } },
        { "id": "password_input", "idSource": "custom", "name": "Password", "widget": "Input", "bounds": { "x": 472, "y": 336, "width": 336, "height": 44 }, "relativeBounds": { "relativeTo": "parent", "x": 0, "y": 0.56, "width": 1, "height": 0.44 }, "sizing": { "width": "fill", "height": "fixed" }, "attributes": { "type": "password", "placeholder": "Password" } }
      ]
    },
    {
      "id": "submit_button",
      "idSource": "custom",
      "name": "Submit Button",
      "widget": "Button",
      "bounds": { "x": 472, "y": 396, "width": 336, "height": 44 },
      "relativeBounds": { "relativeTo": "parent", "x": 0.08, "y": 0.6607, "width": 0.84, "height": 0.1964 },
      "sizing": { "width": "fill", "height": "fixed" },
      "attributes": { "text": "Sign in", "fill": "#2563EB" },
      "interactionStates": { "hover": { "attributes": { "fill": "#1D4ED8" } } },
      "events": { "click": [{ "action": "callHandler", "handler": "handleLogin" }] }
    }
  ]
}
```

### Dynamic Panel + Signals (`Table`, `Progress`, `Banner`)
Declared at top level: `"signals": { "usersLoading": {}, "usersLoaded": { "emittedFromLogic": true }, "usersFailed": { "emittedFromLogic": true } }`.
```json
{
  "id": "users_panel",
  "idSource": "custom",
  "name": "Users Panel",
  "widget": "Dynamic",
  "bounds": { "x": 48, "y": 104, "width": 1184, "height": 748 },
  "relativeBounds": { "relativeTo": "parent", "x": 0.0375, "y": 0.1156, "width": 0.925, "height": 0.8311 },
  "reactions": {
    "usersLoading": [{ "action": "switchView", "view": "loading" }],
    "usersLoaded": [{ "action": "switchView", "view": "idle" }],
    "usersFailed": [{ "action": "switchView", "view": "error" }]
  },
  "dynamic": {
    "defaultView": "idle",
    "views": {
      "idle": { "id": "users_table", "idSource": "custom", "name": "Users Table", "widget": "Table", "bounds": { "x": 48, "y": 104, "width": 1184, "height": 748 }, "relativeBounds": { "relativeTo": "parent", "x": 0, "y": 0, "width": 1, "height": 1 }, "attributes": { "headers": ["Name", "Email"], "data": [["Asha Rao", "asha@example.com"]], "emptyText": "No users found" } },
      "loading": { "id": "prg_2f9d4b", "idSource": "generated", "name": "Users Progress", "widget": "Progress", "bounds": { "x": 48, "y": 104, "width": 1184, "height": 748 }, "relativeBounds": { "relativeTo": "parent", "x": 0, "y": 0, "width": 1, "height": 1 }, "attributes": { "value": null, "max": 100 } },
      "error": { "id": "bnr_3c9e7f", "idSource": "generated", "name": "Error Banner", "widget": "Banner", "variant": "failure", "bounds": { "x": 48, "y": 104, "width": 1184, "height": 748 }, "relativeBounds": { "relativeTo": "parent", "x": 0, "y": 0, "width": 1, "height": 1 }, "attributes": { "text": "Failed to load users.", "closable": false } }
    }
  }
}
```
___
- **Related Docs:** [PRD.md](./PRD.md), [Engine2.md](./Engine2.md), and `../Framework/Docs`.
