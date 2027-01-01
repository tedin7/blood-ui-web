# vetro

[![CI](https://github.com/tedin7/vetro/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/vetro/actions/workflows/ci.yml)
[![BloodPkg](https://bloodpkg.org/badge/tedin7/vetro.svg)](https://bloodpkg.org/pkg/tedin7/vetro/)

[Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood Apple-inspired SSR web design system with WCAG-verified light and dark themes, cognitive-ergonomics layout primitives, XSS-safe HTML component helpers, and drift-free `GuideSpec` HTML + Schema.org JSON-LD generation.

Independent project, not part of Blood.

## Features

- **Distinct brand identity via `ThemeConfig`** — four WCAG-checked presets (`apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`) plus `custom_theme(...)` with automatic foreground ink contrast selection and CSS color token sanitization.
- **Light & dark themes** — `@media (prefers-color-scheme: dark)` plus explicit `html[data-theme="dark"]` and `html[data-theme="light"]` overrides, avoiding pure black-on-white halation (`#161618` / `#1C1C1E` / `#2C2C2E` surfaces distinguished by lightness in dark mode, `#F5F5F7` / `#FFFFFF` / `#E8E8ED` in light mode).
- **Legibility & ergonomics** — system SF Pro font stack, `16px` base size, `line-height: 1.55`, tight title tracking (`-0.025em`), `65ch` prose measure, `tabular-nums` on `.num`/`table`/`.metric`/`.kpi`, sticky frosted-glass navbar (`backdrop-filter: saturate(180%) blur(20px)`) collapsing to a single-row drawer at `<=960px` and compact top bar (brand + theme + menu, moving auth into the drawer) at `<=640px`, fluid `.apple-grid` / `.apple-grid-2` / `.apple-grid-3`, `.apple-input` + CSP-safe CSS `select` chevron, `overflow-x: clip`, `44px` minimum touch targets (`48px` primary pill CTA), accessible icon+label callouts (never color-only), responsive tables, and `prefers-reduced-motion: reduce`.
- **XSS-safe SSR helpers** — every dynamic field is escaped via `html_escape`, URLs pass through `safe_href` (rejecting `javascript:`, `data:`, `vbscript:`), and JSON-LD strings escape `<`, `>`, `&`, quotes, backslashes, and control bytes to prevent `</script>` breakout.
- **Single-source-of-truth guides** — `render_guide_article` and `render_guide_jsonld` both consume the exact same `GuideSpec` struct to emit editorial HTML (hero, TL;DR, numbered stepper, mid-article + bottom CTA cards, `<details>` FAQ accordion) and matching `Article` + `HowTo` + `FAQPage` + `BreadcrumbList` JSON-LD with zero drift.
- **Anti-FOUC & zero inline event handlers** — `theme_toggle_js()` returns bare JS for external `<script src=...>`, while `theme_init_script(storage_key, default_theme)` and `theme_toggle_script(storage_key, button_id)` emit inline `<script>` tags with JS-escaped parameters.

## Capabilities & Grants

- `caps: []` (zero system capabilities, pure computation)
- No `unsafe`, no FFI, no external dependencies

## Install

```sh
blood pkg add github:tedin7/vetro@v0.2.1 --name ui_web
```

## Quick Start

```blood
let theme = ui_web.apple_blue("DocKit", "D")
let css = ui_web.css_stylesheet(theme)
let js = ui_web.theme_toggle_js()

let nav = ui_web.render_navbar(
    theme,
    [
        ui_web.NavLink { label: "Tools", href: "/tools", active: true },
        ui_web.NavLink { label: "Guides", href: "/guides", active: false },
    ],
    .SignInButton { href: "/login", label: "Sign in" },
)
let cta = ui_web.render_cta_card(
    "Fast tool",
    "Resize PDF",
    "Trim margins losslessly in your browser.",
    "Open tool",
    "/tools/crop",
)
```

## Public API

### Theme & Assets

- `pub struct ThemeConfig` (`brand_name`, `brand_mark`, `accent_light`, `accent_hover_light`, `accent_tint_light`, `accent_dark`, `accent_hover_dark`, `accent_tint_dark`)
- `pub fn apple_blue(brand_name: str, brand_mark: str) -> ThemeConfig`
- `pub fn apple_indigo(brand_name: str, brand_mark: str) -> ThemeConfig`
- `pub fn apple_coral(brand_name: str, brand_mark: str) -> ThemeConfig`
- `pub fn apple_teal(brand_name: str, brand_mark: str) -> ThemeConfig`
- `pub fn custom_theme(brand_name: str, brand_mark: str, accent_light: str, accent_hover_light: str, accent_tint_light: str, accent_dark: str, accent_hover_dark: str, accent_tint_dark: str) -> ThemeConfig`
- `pub fn css_stylesheet(theme: ThemeConfig) -> str`
- `pub fn theme_toggle_js() -> str` (bare JS, no `<script>` wrapper; handles `[data-theme-toggle]` and `[data-nav-toggle]`)
- `pub fn theme_init_script(storage_key: str, default_theme: str) -> str` (inline anti-FOUC `<script>` for `<head>`; defaults to `"light"` when not `"dark"`)
- `pub fn theme_toggle_script(storage_key: str, button_id: str) -> str` (inline `<script>` binding click toggle to `#button_id` or `[data-theme-toggle]` when empty)

### Components & Security Helpers

- `pub fn html_escape(s: str) -> str`
- `pub fn safe_href(raw: str) -> str`
- `pub struct NavLink { pub label: str, pub href: str, pub active: bool }`
- `pub enum AuthSlot { Hidden, SignInButton { href: str, label: str }, SignedIn { name: str, email: str, avatar_initial: str, saved_count: i64, logout_href: str } }`
- `pub fn render_navbar(theme: ThemeConfig, links: Vec<NavLink>, auth: AuthSlot) -> str`
- `pub fn render_hero(eyebrow: str, title: str, lead: str) -> str`
- `pub fn render_cta_card(eyebrow: str, title: str, description: str, button_label: str, href: str) -> str`
- `pub fn render_callout(kind: str, label: str, body: str) -> str`
- `pub fn render_pill(label: str, tone: str) -> str` (`"neutral"`, `"info"`, `"success"`, `"warning"`, `"danger"`)
- `pub fn render_button(label: str, href: str, variant: str, small: bool) -> str` (`"primary"`, `"secondary"`, `"ghost"`)
- `pub fn render_card(title: str, subtitle: str, body_html: str) -> str`
- `pub fn render_step_list(steps: Vec<GuideStep>) -> str`
- `pub fn render_modal(modal_id: str, title: str, body_html: str) -> str` (`role="dialog" aria-modal="true" hidden`)
- `pub fn render_footer(brand: str, links: Vec<NavLink>, note: str) -> str`
- `pub fn render_page_shell(title: str, description: str, theme: ThemeConfig, head_extra_html: str, body_html: str) -> str`
- `pub fn render_saved_bar(items_title: str, empty_hint: str) -> str`

### Guides & Structured Data

- `pub struct GuideStep { pub title: str, pub body: str, pub tip: str }`
- `pub struct GuideFaq { pub question: str, pub answer: str }`
- `pub struct GuideSpec { pub slug: str, pub title: str, pub meta_desc: str, pub category: str, pub reading_min: i64, pub updated_iso: str, pub hero_img: str, pub hero_alt: str, pub tldr: Vec<str>, pub steps: Vec<GuideStep>, pub tool_cta_title: str, pub tool_cta_desc: str, pub tool_cta_label: str, pub tool_cta_href: str, pub extra_html: str, pub faqs: Vec<GuideFaq> }`
- `pub fn render_guide_article(spec: GuideSpec, canonical_url: str, brand_name: str) -> str`
- `pub fn render_guide_jsonld(spec: GuideSpec, canonical_url: str, brand_name: str) -> str`

## Security & Limits

- `GuideSpec.extra_html`, `render_card`'s `body_html`, `render_modal`'s `body_html`, and `render_page_shell`'s `head_extra_html`/`body_html` are inserted **verbatim** so callers can embed pre-escaped HTML fragments. Never pass untrusted user input into these verbatim HTML slots.
- `css_stylesheet` accepts hex (`#RGB`, `#RGBA`, `#RRGGBB`, `#RRGGBBAA`) and `rgb()`/`rgba()`/`hsl()`/`hsla()` color tokens only; invalid or oversized tokens fall back to the default Apple blue palette.
- Automatic foreground contrast selection (`#FFFFFF` vs `#0A0A0C`) uses an integer sRGB luminance proxy for `#RGB`/`#RRGGBB` hex colors. For `rgb()`/`hsl()` custom tokens, verify contrast explicitly.
- Components emit HTML strings and CSS/JS assets only; they do not bundle an HTTP server, router, or template file loader.

## Development

```sh
blood check --all-errors
blood test --dev
blood lint
blood test --release
```

## License

MIT — see [LICENSE](LICENSE). Built with AI assistance.
