# Roadmap — `vetro`

## What it does today (`v0.2.1`)

`vetro` (package `ui_web`) is a pure-Blood (`caps: []`), zero-dependency SSR design-system and component library:

- **Theming & anti-FOUC assets (`src/theme.blood`):**
  - Four presets (`apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`) plus `custom_theme(...)` with CSS color token validation/fallback and integer sRGB luminance foreground selection (`#FFFFFF` vs `#0A0A0C`) for hex colors.
  - Dual light/dark theme tokens (`@media (prefers-color-scheme: dark)` plus `html[data-theme="dark"|"light"]`), `65ch` prose measure, `tabular-nums`, sticky frosted-glass navbar responsive breakpoints (`<=960px`, `<=640px`), `44px`/`48px` touch targets, and `prefers-reduced-motion: reduce`.
  - Bare JS `theme_toggle_js()`, inline anti-FOUC `theme_init_script(storage_key, default_theme)`, and `theme_toggle_script(storage_key, button_id)` with JS-escaped parameters and zero inline HTML event handlers.
- **XSS-safe SSR components (`src/html.blood`):**
  - `html_escape`, `safe_href` (rejecting `javascript:`, `data:`, `vbscript:`).
  - `render_navbar`, `render_hero`, `render_cta_card`, `render_callout`, `render_pill`, `render_button`, `render_card`, `render_step_list`, `render_modal`, `render_footer`, `render_page_shell`, `render_saved_bar`.
- **Single-source-of-truth guides (`src/html.blood`):**
  - `GuideSpec` with localized `GuideLabels` (`guide_labels_en()`, `guide_labels_it()`).
  - `render_guide_article` and `render_guide_jsonld` (`Article` + `HowTo` + `FAQPage` + `BreadcrumbList`) with JSON-LD `</script>` breakout escaping.
- **Verification:** `15` unit tests passing under Blood `0.0.28` (`check`, `lint`, `test`).

## How we're expanding it

### Near-term

- **True WCAG contrast calculation for `rgb()`/`hsl()` tokens:** Extend `theme.blood` beyond `#RGB`/`#RRGGBB` hex inputs so `rgb()`, `rgba()`, `hsl()`, and `hsla()` custom theme colors receive automatic accessible foreground contrast selection instead of manual verification.
- **More built-in `GuideLabels` locales:** Add localized presets alongside `guide_labels_en()` and `guide_labels_it()` (e.g., `fr`, `de`, `es`, `pt`) to match multilingual SSR sites.
- **Richer SSR primitives:** Add common form/feedback helpers (pagination bar, breadcrumb trail, alert banner, empty-state block, and accessible data table wrapper) following the same `44px` touch-target and `tabular-nums` rules.

### Medium-term

- **Structured-data coverage:** Support optional `SoftwareApplication` / `WebApplication` / `Product` JSON-LD helpers alongside `GuideSpec` using the same safe JSON string escaper.
- **Strict CSP / nonce support:** Add optional `nonce` attribute variants for `theme_init_script`, `theme_toggle_script`, and `render_guide_jsonld` for sites deploying `script-src 'nonce-...'`.
- **Color-token & escaping property tests:** Expand `src/ui_tests.blood` with edge-case URL schemes (mixed-case, control chars, percent-encoded schemes), oversized CSS tokens, and full HTML/JSON-LD validation fixtures.

### Longer-term

- **Modular CSS tree-shaking / opt-in bundles:** Let consumers emit core tokens/layout separately from guide/modal styles when minimizing inline `<style>` payload size.
- **Static visual gallery example:** Ship a small Blood script that renders all presets and components to a static HTML preview page for visual review across light/dark and mobile viewports.
