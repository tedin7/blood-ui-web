# AGENTS.md

This is a pure-Blood library package (`package.blood` + `src/`).

- Run `blood guide` for syntax/laws, `blood guide std` for stdlib signatures, and `blood map --sig` for module signatures.
- Keep `caps: []`, zero `unsafe`, zero FFI, and zero external dependencies.
- Never pass untrusted input into verbatim HTML slots (`extra_html`, `body_html`, `head_extra_html`).
- Run `blood check --all-errors`, `blood lint`, and `blood test --release` after edits.
