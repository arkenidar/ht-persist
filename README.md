# ht-persist

A minimal, dependency-free technique for **persisting state across page
navigations** in a plain-HTML site, without a backend, without `localStorage`,
and without a JavaScript framework.

The idea: keep one *shell* page alive and load every other page inside an
`<iframe>`. Because the shell (the parent window) never unloads, a plain
JavaScript object that lives on the parent window survives every navigation
inside the iframe. Pages read and write that shared object, so data "persists"
as you move between them.

The name is a shorthand for **"HTML persist"**: persistence of data between
HTML pages.

A formal, versioned specification of this technique — with standardized
features, conformance levels, a host API, and a message protocol — is drafted in
[`SPEC.md`](SPEC.md).

## How it works

1. **`ht-persist.html`** is the shell (the "app"). It holds:
   - A full-window `<iframe>` where all the inner pages are shown.
   - A shared data object: `window.persistentData = {}`.
   - Logic that mirrors the iframe's current path into the URL hash
     (`#cart.html`, `#counters.html`, …) and, conversely, drives the iframe
     from the hash. This makes navigation linkable/bookmarkable and lets the
     browser back/forward buttons work.
   - A click handler that opens *external* links in a new tab so they don't
     take over the iframe.

2. **Inner pages** (everything else) run inside the iframe and reach the
   shared object through `window.parent.persistentData`. Anything they store
   there remains available to the next page loaded in the iframe.

## Project structure

| File | Purpose |
| ---- | ------- |
| `ht-persist.html` | The iframe shell that owns `persistentData` and syncs navigation with the URL hash. |
| `initial.html` | Landing page; links to the examples. |
| `inner-1.html` | Example: a persistent counter, incremented on every visit. |
| `inner-2.html` | Example: same shared counter as `inner-1.html`. |
| `product-1.html` | Example: a product page that adds items to a shared cart. |
| `product-2.html` | Example: a second product page for the same cart. |
| `cart.html` | Example: renders the shared cart with [Ractive.js](https://ractive.js.org) (loaded from CDN) and lets you remove items. |
| `counters.html` | Example: two independent counters with a `data_switch` toggle between persistent and non-persistent mode. |
| `show-source.js` | Small helper that fetches and displays the source of the current page. |

## The examples

- **Persistent counter** (`inner-1.html` ↔ `inner-2.html`): each visit to
  either page increments a single `persistentData.counter`, demonstrating state
  shared across different pages.

- **Shopping cart** (`product-1.html` / `product-2.html` → `cart.html`):
  product pages push `{ name, price }` items into `persistentData.cart`; the
  cart page reads that array and shows it reactively via Ractive.js.

- **Counters** (`counters.html`): two independent counters. The
  `data_switch` constant chooses where data lives:

  ```js
  const data_switch = false // false for persistent data
  const data = data_switch ? window : parent.persistentData
  ```

  - `false` → data goes into `parent.persistentData` (persists across
    navigation).
  - `true` → data goes into the page's own `window` (reset on reload).

## Running it

Serve the directory with any static HTTP server and open `ht-persist.html`:

```bash
# Python 3
python3 -m http.server

# or Node
npx serve
```

Then visit `http://localhost:8000/ht-persist.html`.

> A static server is recommended; opening `file://` directly can restrict
> iframe/fetch access in some browsers.

## Related

- [github.com/arkenidar/ht-persist](https://github.com/arkenidar/ht-persist) — this project.
- [github.com/arkenidar/editor](https://github.com/arkenidar/editor) — an editor
  that applies the same `ht-persist.html` shell pattern.
- [Counters example (original)](https://arkenidar.github.io/exercises_in_js_html/beginner/counters.html) —
  the plain counter exercise that `counters.html` adapts.
