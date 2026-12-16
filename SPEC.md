# HT-Persist — HTML Viewer Software Specification

> Status: **Draft v0.1**
> This document standardizes the behaviors prototyped in this repository
> (`ht-persist.html`, the example pages, and `show-source.js`) into a formal,
> implementable contract between two parties: a **Viewer** (host software) and
> **Content** (HTML documents shown inside the Viewer).

---

## 1. Introduction

HT-Persist is a technique for **persisting state across page navigations** in a
plain-HTML site, without a backend, without `localStorage`, and without a
JavaScript framework.

The mechanism is simple and is defined here as a protocol:

1. A single **Viewer** document stays loaded for the lifetime of the session.
2. The Viewer hosts a **viewport** (an `<iframe>` by default) in which all
   **Content** documents are displayed.
3. Because the Viewer never unloads, a state store that lives on the Viewer
   survives every Content navigation.
4. Content documents access that state store and the Viewer's services through a
   standardized API, defined in this specification.

This document defines the **standardized features**, the **API surface**, the
**message protocol**, the **security model**, and the **conformance
requirements** for Viewer software and Content documents.

## 2. Terminology

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**,
**SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this
document are to be interpreted as described in
[RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

- **Viewer** — the host software (the persistent shell document) that manages a
  viewport and exposes the services defined in this specification.
- **Viewport** — the browsing context in which Content is rendered. A
  conformant Viewer MUST implement the viewport as an `<iframe>` or an
  equivalent isolated browsing context.
- **Content** — an HTML document (or equivalent resource) loaded into the
  viewport.
- **Host API** — the JavaScript object exposed by the Viewer to Content,
  specified in [Section 5](#5-the-viewer-host-software).
- **State store** — the persistent key/value container owned by the Viewer,
  specified in [Feature F-S1](#f-s1-persistent-state-store).
- **Document path** — the URL path (plus optional search/query string) of the
  current Content document, relative to the Viewer.

## 3. Architecture

```
┌────────────────────────────────────────────────────────┐
│ Viewer (persistent shell)                              │
│                                                        │
│   window.htPersist        ← Host API (state, navigate, │
│   window.persistentData     events, messages)          │
│                                                        │
│   ┌──────────────────────────────────────────────┐    │
│   │ Viewport (iframe)                            │    │
│   │   Content document ── uses Host API ─────────┤    │
│   │   (initial.html, cart.html, counters.html…)  │    │
│   └──────────────────────────────────────────────┘    │
│                                                        │
│   URL hash  #<document-path>   ⇄   iframe src          │
└────────────────────────────────────────────────────────┘
```

## 4. Conformance

A claim of conformance MUST state the **conformance level** it targets and the
**feature set** it implements. Features are defined in
[Section 6](#6-standardized-features) and grouped into levels as follows:

| Level | Required features |
| ----- | ----------------- |
| **Level 0 — Core** | F-R1, F-T1, F-I1 |
| **Level 1 — Persistence** | Level 0 + F-S1 |
| **Level 2 — Full** | Level 1 + F-L1, F-E1 |
| **Level 3 — Introspection** | Level 2 + F-X1 |

A Viewer MAY implement any subset in a lower level before claiming a higher
level. Content MAY require a minimum level via its manifest (see
[F-M1](#f-m1-content-manifest-optional)).

## 5. The Viewer (host software)

A conformant Viewer MUST expose a single host API object on its own `window`:

```js
window.htPersist = {
  version: "1.0",       // Spec version implemented
  state: /* State store */,
  navigate(path),       // (path: string) => void
  on(event, handler),   // (event: string, handler: Function) => void
  off(event, handler),  // (event: string, handler: Function) => void
  post(message)         // (message: object) => void
}
```

The fields and methods are specified in [Section 7](#7-host-api-reference).

For **backward compatibility**, the Viewer MUST also expose the state store as
`window.persistentData`, which MUST reference the same object as
`window.htPersist.state`.

### 5.1 Viewport requirements

- The Viewer MUST create a single viewport that fills the window by default.
- The Viewer MUST set the viewport's initial source to the **initial document**
  ([F-I1](#f-i1-initial-document)).
- The Viewer MUST NOT allow the viewport to navigate the Viewer's own top-level
  document.

### 5.2 URL synchronization

- The Viewer MUST keep the URL hash in sync with the viewport's current
  document path (see [F-R1](#f-r1-hash-routing)).
- The Viewer MUST NOT enter an infinite navigation loop while syncing (compare
  paths before assigning a new source or hash).

## 6. Standardized features

### F-R1 — Hash routing

- The Viewer MUST reflect the current Content document's **document path** in
  the URL hash, in the form `#<document-path>`.
- When the URL hash changes (including via the browser back/forward buttons),
  the Viewer MUST load the document identified by the new hash into the
  viewport.
- The hash MUST preserve the document's search/query string when present
  (e.g. `#cart.html?tab=1`).
- The Viewer MUST NOT reload the viewport when the new hash equals the current
  document path.

### F-I1 — Initial document

- When the Viewer is loaded with no hash (empty or absent), the Viewer MUST:
  1. Load a configured **initial document** into the viewport.
  2. Replace the URL hash with the initial document's path (using
     `history.replaceState` so no extra history entry is created).
- The initial document SHOULD be `initial.html` unless configured otherwise.

### F-T1 — Document title

- The Viewer MUST set the top-level document's `<title>` to the Content
  document's `<title>` whenever the viewport finishes loading a document.
- The Viewer MUST NOT change the title while the viewport is `about:blank`.

### F-S1 — Persistent state store

- The Viewer MUST expose a state store as `htPersist.state`.
- The state store MUST survive all viewport navigations for the lifetime of the
  Viewer.
- The state store MUST support arbitrary JSON-serializable values, including
  arrays and nested objects.
- The state store SHOULD support **namespaced** access to prevent collisions
  between unrelated Content documents. Two forms are defined:

  ```js
  // Direct (Level 1)
  htPersist.state.counter += 1

  // Namespaced (recommended, Level 1+)
  const ns = htPersist.state.ns("my-app")   // auto-creates the namespace
  ns.counter += 1
  ```

- Content MUST NOT store functions, DOM nodes, or non-serializable values in the
  state store.
- The state store is **session-scoped** by default (lost when the Viewer
  reloads). Persisting across reloads is OPTIONAL and outside Level 1.

### F-L1 — External link policy

- When a user activates a link inside the viewport whose origin differs from the
  Viewer's origin, the Viewer MUST open the link in a new top-level browsing
  context (tab) instead of navigating the viewport.
- The Viewer SHOULD detect such links via event delegation rather than modifying
  individual anchors.

### F-E1 — Lifecycle events

The Viewer MUST emit the following events on the host API (`on`/`off`):

| Event | Payload | Meaning |
| ----- | ------- | ------- |
| `viewer:load` | `{ path, title }` | A Content document finished loading in the viewport. |
| `viewer:navigate` | `{ from, to }` | The viewport navigated from one document path to another. |
| `viewer:statechange` | `{ key, value }` | A top-level key in the state store changed. |

- Events MUST be delivered to handlers registered with `htPersist.on`.
- `htPersist.off` MUST remove a previously registered handler.

### F-X1 — Source introspection (Level 3, OPTIONAL)

- Content MAY include a self-contained "show source" widget that fetches and
  displays the source of the current document.
- The reference implementation (`show-source.js`) reads
  `document.currentScript.dataset.href` and renders the fetched text into a
  `contenteditable` `<pre>` block.
- This feature is OPTIONAL for both Viewers and Content.

### F-M1 — Content manifest (OPTIONAL)

Content MAY declare its requirements using a `<meta>` element:

```html
<meta name="ht-persist" content="level=1; features=state">
```

- `level` declares the minimum conformance level the Content requires.
- `features` declares a comma-separated list of feature IDs the Content uses.
- A Viewer that does not meet the declared requirements SHOULD surface a warning.

## 7. Host API reference

### `htPersist.version`

A string identifying the specification version implemented. `"1.0"` refers to
this document.

### `htPersist.state`

The state store (see [F-S1](#f-s1-persistent-state-store)).

### `htPersist.navigate(path)`

Instructs the Viewer to load `path` into the viewport and update the URL hash.

- `path` MUST be a string relative to the Viewer (e.g. `"cart.html"`).
- The Viewer MUST treat `path` the same as a hashchange to that path.

### `htPersist.on(event, handler)` / `htPersist.off(event, handler)`

Register/unregister a lifecycle event handler (see
[F-E1](#f-e1-lifecycle-events)).

### `htPersist.post(message)`

Send a message to the Viewer using the message protocol
([Section 8](#8-message-protocol)). `message` MUST be a plain object.

## 8. Message protocol

For portability and safety (e.g. sandboxed or cross-origin viewports), the
Viewer and Content MAY communicate via `postMessage` using a well-known
envelope:

```js
{ __htPersist: "1.0", type: "<verb>", payload: { ... } }
```

| `type` | Direction | Payload | Effect |
| ------ | --------- | ------- | ------ |
| `viewer:navigate` | Content → Viewer | `{ path }` | Equivalent to `htPersist.navigate(path)`. |
| `viewer:title` | Content → Viewer | `{ title }` | Request the Viewer to set the top-level title. |
| `viewer:state:get` | Content → Viewer | `{ key }` | Request the value of a top-level state key. |
| `viewer:state:set` | Content → Viewer | `{ key, value }` | Set a top-level state key. |
| `viewer:state` | Viewer → Content | `{ key, value }` | Push the current value of a state key. |
| `viewer:event` | Viewer → Content | `{ name, ... }` | A lifecycle event occurred. |

- The Viewer MUST ignore messages not carrying the `__htPersist` envelope.
- Implementations MUST validate the `source`/`origin` of messages and MUST
  ignore messages from unexpected origins (see
  [Section 9](#9-security-considerations)).

## 9. Security considerations

- The state store is shared state. Content SHOULD use namespaced access
  ([F-S1](#f-s1-persistent-state-store)) and MUST NOT store secrets or
  sensitive data in it.
- Viewers SHOULD keep the viewport same-origin with the Viewer. Cross-origin
  content MUST be treated as untrusted and MUST only use the `postMessage`
  protocol; it MUST NOT be granted direct access to the Host API.
- Viewers MUST validate the `origin` of inbound messages and MAY reject unknown
  origins.
- External links MUST escape the viewport (see
  [F-L1](#f-l1-external-link-policy)) to prevent navigation hijacking.
- Viewers SHOULD consider a `sandbox` attribute on the viewport when rendering
  untrusted Content (trade-off: sandboxing may disable same-origin Host API
  access, requiring the `postMessage` protocol).

## 10. Conformance test suite

Conformance SHOULD be demonstrated with the pages in this repository, which
double as executable tests:

| Page | Verifies |
| ---- | -------- |
| `ht-persist.html` | Level 0–2 Viewer behaviors (routing, title, initial doc, external links, state store). |
| `initial.html` | Initial document + navigation entry points. |
| `inner-1.html` ↔ `inner-2.html` | F-S1 shared state across documents (persistent counter). |
| `product-1.html` / `product-2.html` → `cart.html` | F-S1 array/object state (shopping cart). |
| `counters.html` | F-S1 with a toggle between persistent (`htPersist.state`) and non-persistent (`window`) storage. |
| `show-source.js` | F-X1 source introspection. |

A conformant Viewer MUST pass the behaviors exercised by the pages above at its
claimed level.

## 11. Mapping of the current implementation

| Spec item | Current implementation | Status |
| --------- | --------------------- | ------ |
| Host API `htPersist` | `window.persistentData = {}` (no API object yet) | Partially conformant |
| F-R1 Hash routing | `updateParent()` / `updateIframe()` in `ht-persist.html` | Conformant |
| F-I1 Initial document | Loads `initial.html`, `replaceState` to `#initial.html` | Conformant |
| F-T1 Document title | `parent.document.title = iframe...title` | Conformant |
| F-S1 State store | `parent.persistentData` direct access | Partially conformant (no namespacing/events) |
| F-L1 External links | Click delegation comparing `hostname` | Conformant |
| F-E1 Lifecycle events | Not implemented | Missing |
| F-X1 Source introspection | `show-source.js` | Conformant |
| F-M1 Content manifest | Not implemented | Missing |

## 12. Open questions / roadmap

1. **Durable persistence** — optionally serialize the state store to
   `localStorage`/IndexedDB so it survives Viewer reloads (an extension level).
2. **Namespaced state store API** — finalize the `state.ns()` semantics and
   whether namespaces should be enumerable/iterable.
3. **Transport formalization** — decide whether `postMessage` is required for
   Level 2 or merely recommended.
4. **Multi-viewport support** — generalize from one viewport to N viewports
   (tabs/panes) with per-viewport routing.
5. **State diffing / replay** — define an event log for undo/redo across
   navigations.
6. **Conformance harness** — an automated test runner that loads each page and
   asserts feature behavior.
