# Security Policy

## Reporting a Vulnerability

Please report vulnerabilities privately via GitHub Security Advisories (`https://github.com/tedin7/vetro/security/advisories/new`).

## Security Model

- `caps: []` — pure string computation, zero filesystem/network/process access, zero `unsafe`, zero FFI.
- All dynamic text fields pass through `html_escape`, URLs through `safe_href` (rejecting `javascript:`, `data:`, `vbscript:`), and JSON-LD strings escape `<`, `>`, `&`, quotes, backslashes, and control bytes.
- Verbatim HTML slots (`GuideSpec.extra_html`, `render_card` / `render_modal` `body_html`, `render_page_shell` `head_extra_html` / `body_html`) must only receive trusted or pre-escaped HTML.
