## 🎨 Theming

Watchforge supports **runtime UI theming** using CSS variables ("theme tokens"). Themes are applied dynamically at request time and affect **all pages**, including the Dashboard and Services management views.

The active theme is served via a lightweight stylesheet:

```
GET /theme.css
```

This endpoint returns a `:root { ... }` block containing only the **allowed theme tokens** for the currently active theme.

---

## Theme Schema Overview

Themes are stored as JSON (persisted in the database as `tokens_json`, and optionally importable/exportable as files). Conceptually, a theme follows this structure:

```json
{
  "schema": "watchforge-theme@1",
  "id": "lantern-light",
  "name": "Lantern Light",
  "mode": "dark",
  "author": "optional",
  "description": "optional",
  "tokens": {
    "--bg": "#0b0f14",
    "--surface": "rgba(255,255,255,0.06)",
    "--text": "rgba(255,255,255,0.92)",
    "--accent": "#ff7a18"
  }
}
```

---

## Required Fields

These fields must be present for a theme to be considered valid:

* **`schema`**
  Identifies the theme schema version. Used for compatibility and future migrations.

* **`id`**
  A stable, unique identifier for the theme (slug-safe). Used internally.

* **`name`**
  Human-readable name shown in the UI.

* **`mode`**
  Either `"light"` or `"dark"`. This value is mapped to the browser’s `color-scheme` so native UI elements (scrollbars, inputs) match the theme.

* **`tokens`**
  A key/value map of CSS variables. Only variables included in the server-side allow-list are emitted into `/theme.css`.

---

## Optional Fields

These fields are not required but are recommended for maintainability and sharing:

* **`author`**
  Theme creator or source attribution.

* **`description`**
  Short description of the theme’s intent or style.

* *(Future-ready)* **`version`**, **`updated_at`**
  Useful for cache-busting, auditing, and theme lifecycle management.

---

## Theme Token Groups

Theme tokens are organized into four conceptual groups: **colors**, **typography**, **spacing/layout**, and **accents/status**.

### 🎨 Colors

These control backgrounds, surfaces, borders, and text contrast:

* **`--bg`**
  Primary page background color.

* **`--surface`**
  Main surface color (cards, tables, panels).

* **`--surface-2`** *(optional)*
  Secondary surface (headers, hover states, subtle contrast).

* **`--text`**
  Primary text color.

* **`--muted`** *(optional)*
  Secondary / helper text color.

* **`--border`** *(optional)*
  Border and divider color.

---

### 🔤 Typography

Defines the base font stacks and sizing for the UI:

* **`--ui-font`** *(optional)*
  Font stack for general UI text.

* **`--mono-font`** *(optional)*
  Font stack for monospace/code fields.

* **`--text-size`** *(optional)*
  Base font size.

* **`--title-size`** *(optional)*
  Heading/title font size.

---

### 📐 Spacing & Layout

Controls density, shape, and visual rhythm:

* **`--radius`** *(optional)*
  Border radius for buttons, inputs, cards.

* **`--shadow`** *(optional)*
  Shadow definition for elevated surfaces.

* **`--pad`** *(optional)*
  Default padding value used by layout components.

* **`--gap`** *(optional)*
  Default spacing between UI elements.

* **`--compact`** *(optional)*
  Density toggle value (implementation-specific).

---

### 🚦 Accents & Status Colors

Used for links, highlights, and health/danger indicators:

* **`--accent`**
  Primary accent color (links, emphasis).

* **`--accent-2`** *(optional)*
  Secondary accent color.

* **`--good`** *(optional)*
  Success / healthy state color.

* **`--warn`** *(optional)*
  Warning / attention state color.

* **`--bad`** *(optional)*
  Error / danger state color.

---

## How Themes Are Applied

* Base layout and component styles are provided by application CSS (e.g. `dashboard.css`, `services.css`).
* The active theme is loaded last via `/theme.css`, overriding CSS variables at runtime.
* Pages should **avoid inline styles** and instead rely on theme tokens to ensure consistent theming.

---

## Caching & Per-User Themes

If themes vary per user or per session, `/theme.css` must not be cached in a way that allows stale or cross-user theme leakage.

Recommended behavior:

* Disable shared caching for `/theme.css` (e.g. `Cache-Control: no-store`).
* Vary responses by session/cookie where applicable.

This ensures the correct theme is always applied across all pages without requiring users to clear their browser cache.

---

## Validation & Troubleshooting

To verify theme application:

1. Open browser DevTools → Network tab.
2. Reload the page and inspect `theme.css`.
3. Confirm:

   * Response headers match expected cache behavior.
   * `:root` contains the expected token values.

If a page does not reflect the active theme:

* Check for inline styles or hardcoded colors.
* Ensure all CSS links are inside the document `<head>`.
* Confirm `theme.css` is loaded last.
