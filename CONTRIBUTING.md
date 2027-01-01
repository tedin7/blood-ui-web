# Contributing to `vetro`

Thank you for contributing! `vetro` (`ui_web`) is an independent MIT-licensed pure-Blood SSR design-system library.

## Prerequisites

- Blood `0.0.28` (`blood --version`)

See [JOIN.md](JOIN.md) for install commands and the 1-line coding-agent prompt.

## Development Workflow

1. Fork and create a branch from `main`.
2. Keep `package.blood` at `caps: []` with zero external dependencies, zero FFI, and zero `unsafe`.
3. Add or update unit tests in `src/ui_tests.blood` covering new components, theme rules, or security edge cases.
4. Run all checks:
   ```sh
   blood check --all-errors
   blood lint
   BLOOD_NO_VERDICT_CACHE=1 blood test
   ```
5. Open a pull request explaining the change, accessibility/security considerations, and test results.

## Conventions

- **XSS safety:** Escape all dynamic text/attribute strings via `html_escape` and validate URLs with `safe_href`. Document any new verbatim HTML slot explicitly.
- **Accessibility:** Preserve WCAG contrast in both light and dark modes, `44px` minimum touch targets, semantic landmarks, ARIA attributes, and `prefers-reduced-motion: reduce`.
- **No inline event handlers:** Keep JS CSP-friendly (no `onclick=...` attributes).

## AI Assistance

AI-assisted contributions are welcome provided the author verifies the diff, confirms all checks pass, and notes any caveats clearly in the PR.
