# Join `tedin7/vetro`

Welcome — `vetro` (package `ui_web`) is a pure-Blood (`caps: []`), zero-dependency Apple-inspired SSR web design system with WCAG-verified light/dark themes, XSS-safe HTML helpers, and drift-free `GuideSpec` HTML + Schema.org JSON-LD generation.

## 1-Line Coding-Agent Prompt

Copy and paste this into Claude Code, Codex, Antigravity, OpenCode, or another coding agent:

```text
Clone https://github.com/tedin7/vetro, read JOIN.md, docs/ROADMAP.md, and llms.txt, pick an open `good first issue` or `help wanted` issue (or ask me which one), keep `caps: []` and XSS-safe escaping intact, verify with `blood check --all-errors && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test`, and prepare a PR.
```

## Local Setup (Blood 0.0.28)

```sh
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.28/blood-0.0.28-linux-x86_64.tar.gz -o /tmp/blood.tar.gz
echo "6722f48ec0407017595c0539682077132385607710f1657e3766884a6483365b  /tmp/blood.tar.gz" | sha256sum -c -
mkdir -p "$HOME/.blood" && tar -xzf /tmp/blood.tar.gz -C "$HOME/.blood" --strip-components=1
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

Use `blood guide` for syntax/ownership rules and `blood guide std` for standard library signatures.

## Verify Before Opening a PR

```sh
git clone https://github.com/tedin7/vetro
cd vetro
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Code Map

| File | Responsibility |
| --- | --- |
| `src/theme.blood` | `ThemeConfig`, presets (`apple_blue`, `apple_indigo`, `apple_coral`, `apple_teal`, `custom_theme`), `css_stylesheet`, `theme_toggle_js`, `theme_init_script`, `theme_toggle_script` |
| `src/html.blood` | `html_escape`, `safe_href`, layout/UI component renderers, `GuideSpec`, `GuideLabels` (`en`/`it`), `render_guide_article`, `render_guide_jsonld` |
| `src/ui_tests.blood` | Unit tests covering escaping, theme tokens, components, and JSON-LD (15 tests) |

## PR Rules

- Keep `package.blood` at `caps: []` — no I/O, no FFI, no `unsafe`, no external dependencies.
- Escape every dynamic text/attribute field via `html_escape` and every URL via `safe_href`.
- Never introduce inline event handlers (`onclick=...`, etc.) or unescaped `</script>` sequences.
- Add tests in `src/ui_tests.blood` for new helpers, presets, or escaping edge cases.
