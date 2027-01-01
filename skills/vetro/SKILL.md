---
name: vetro
description: Pure-Blood (caps: []) Apple-inspired frosted-glass SSR design system (package ui_web). Use when building light/dark WCAG-verified web pages, navbars, CTAs, modals, XSS-safe HTML/URL escaping, anti-FOUC theme toggles, or single-source-of-truth GuideSpec HTML + Schema.org JSON-LD in Blood.
---

# vetro (`ui_web`)

Pure-Blood (`caps: []`, zero `unsafe`, zero FFI, zero dependencies) Apple-inspired SSR design system with 4 WCAG-checked presets (`apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`), light & dark frosted-glass surfaces, XSS-safe HTML helpers, and drift-free `GuideSpec` HTML + JSON-LD.

## Install

```sh
blood pkg add github:tedin7/vetro@v0.2.1 --name ui_web
```

Use `blood map --sig` to inspect exported signatures in `src/theme.blood` and `src/html.blood`.

## Key API

- **Themes (`src/theme.blood`):** `apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`, `custom_theme(...)`, `css_stylesheet(theme)`, `theme_toggle_js()`, `theme_init_script(storage_key, default_theme)`, `theme_toggle_script(storage_key, button_id)`.
- **Security helpers (`src/html.blood`):** `html_escape(s)`, `safe_href(raw)` (rejects `javascript:`, `data:`, `vbscript:`).
- **Components:** `render_navbar`, `render_hero`, `render_cta_card`, `render_callout`, `render_pill`, `render_button`, `render_card`, `render_step_list`, `render_modal`, `render_footer`, `render_page_shell`, `render_saved_bar`.
- **Guides & JSON-LD:** `GuideSpec`, `GuideStep`, `GuideFaq`, `render_guide_article`, `render_guide_jsonld`.

## Verification

```sh
blood check --all-errors && blood test --dev && blood lint && blood test --release
```

## Security Notes

- Never pass untrusted user input into verbatim HTML parameters (`extra_html`, `body_html`, `head_extra_html`).
- Keep `caps: []` and zero external dependencies.
