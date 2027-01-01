<p align="center">
  <a href="https://tedin7.github.io/vetro/">
    <img src="site/headline.png" alt="vetro — Pure-Blood Frosted-Glass SSR Design System" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/vetro/"><strong>Live Theme Switcher</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="skills/vetro/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/vetro/actions/workflows/ci.yml"><img src="https://github.com/tedin7/vetro/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/vetro/"><img src="https://bloodpkg.org/badge/tedin7/vetro.svg" alt="BloodPkg"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/vetro/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="vetro live demo preview">
    </picture>
  </a>
</p>

Pure-Blood Apple-inspired SSR web design system (`ui_web`) with WCAG-verified light and dark themes, cognitive-ergonomics layout primitives, XSS-safe HTML component helpers, and drift-free `GuideSpec` HTML + Schema.org JSON-LD generation.

Independent project, not part of Blood. Built with AI assistance.

## Install

```sh
blood pkg add github:tedin7/vetro@v0.2.1 --name ui_web
```

## You need &nbsp;|&nbsp; You write

| You need | You write |
|---|---|
| WCAG-checked brand preset | `let theme = ui_web.apple_blue("DocKit", "D")` |
| Light + dark frosted stylesheet | `let css = ui_web.css_stylesheet(theme)` |
| Anti-FOUC inline script | `ui_web.theme_init_script("theme", "light")` |
| Responsive sticky glass navbar | `ui_web.render_navbar(theme, links, .SignInButton { href: "/login", label: "Sign in" })` |
| XSS-safe text & URL escaping | `ui_web.html_escape(s)` / `ui_web.safe_href(raw)` |
| Guide HTML + matching JSON-LD | `ui_web.render_guide_article(spec, url, brand)` + `ui_web.render_guide_jsonld(spec, url, brand)` |

## Agent Skill

```sh
npx skills add tedin7/vetro
```

## Help build it

> Clone `tedin7/vetro`, read `JOIN.md`, `AGENTS.md`, and `skills/vetro/SKILL.md`, pick an open issue from `https://github.com/tedin7/vetro/issues`, keep `caps: []` and zero dependencies, and verify with `blood check --all-errors && blood test --release` before opening a PR.

---

## Features

- **Distinct brand identity via `ThemeConfig`** — four WCAG-checked presets (`apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`) plus `custom_theme(...)` with automatic foreground ink contrast selection and CSS color token sanitization.
- **Light & dark themes** — `@media (prefers-color-scheme: dark)` plus explicit `html[data-theme="dark"]` and `html[data-theme="light"]` overrides (`#161618` / `#1C1C1E` / `#2C2C2E` dark, `#F5F5F7` / `#FFFFFF` / `#E8E8ED` light).
- **Legibility & ergonomics** — system SF Pro font stack, `16px` base size, `line-height: 1.55`, `65ch` prose measure, `tabular-nums`, sticky frosted-glass navbar (`backdrop-filter: saturate(180%) blur(20px)`), responsive drawer at `<=960px`, compact bar at `<=640px`, `44px` minimum touch targets (`48px` primary pill CTA), accessible icon+label callouts, and `prefers-reduced-motion: reduce`.
- **XSS-safe SSR helpers** — every dynamic field is escaped via `html_escape`, URLs pass through `safe_href` (rejecting `javascript:`, `data:`, `vbscript:`), and JSON-LD strings escape `<`, `>`, `&`, quotes, backslashes, and control bytes.
- **Single-source-of-truth guides** — `render_guide_article` and `render_guide_jsonld` both consume the exact same `GuideSpec` struct (`Article` + `HowTo` + `FAQPage` + `BreadcrumbList`).
- **Anti-FOUC & zero inline event handlers** — `theme_toggle_js()` returns bare JS for external `<script src=...>`, while `theme_init_script` and `theme_toggle_script` emit inline `<script>` tags with JS-escaped parameters.

## Capabilities & Grants

- `caps: []` (zero system capabilities, pure computation)
- No `unsafe`, no FFI, no external dependencies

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
- `ThemeConfig`, `apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`, `custom_theme`
- `css_stylesheet(theme)`, `theme_toggle_js()`, `theme_init_script(storage_key, default_theme)`, `theme_toggle_script(storage_key, button_id)`

### Components & Security Helpers
- `html_escape(s)`, `safe_href(raw)`, `NavLink`, `AuthSlot`
- `render_navbar`, `render_hero`, `render_cta_card`, `render_callout`, `render_pill`, `render_button`, `render_card`, `render_step_list`, `render_modal`, `render_footer`, `render_page_shell`, `render_saved_bar`

### Guides & Structured Data
- `GuideStep`, `GuideFaq`, `GuideSpec`, `render_guide_article`, `render_guide_jsonld`

## Security & Limits

- `GuideSpec.extra_html`, `render_card`'s `body_html`, `render_modal`'s `body_html`, and `render_page_shell`'s `head_extra_html`/`body_html` are inserted **verbatim**; never pass untrusted user input.
- `css_stylesheet` accepts hex and `rgb()`/`rgba()`/`hsl()`/`hsla()` tokens only; invalid or oversized tokens fall back to the default Apple blue palette.
- Automatic foreground contrast selection (`#FFFFFF` vs `#0A0A0C`) uses an integer sRGB luminance proxy for hex colors. For `rgb()`/`hsl()` custom tokens, verify contrast explicitly.

## Development

```sh
blood check --all-errors
blood test --dev
blood lint
blood test --release
```

## License

MIT — see [LICENSE](LICENSE). Built with AI assistance.
