# Animation plans — index.html

| # | Title | Severity | Status |
| --- | --- | --- | --- |
| 001 | [Add scroll-reveal to section content and project rows](001-scroll-reveal.md) | MEDIUM | TODO |
| 002 | [Highlight the nav link for the section currently in view](002-nav-active-state.md) | MEDIUM | TODO |

## Recommended order

1. **001 first.** It introduces the `--ease-out` token and the file's first
   `<script>` tag — 002 depends on that `<script>` tag existing (or, if run
   first, 002 creates its own and 001 must then append to it instead of
   adding a second one; either plan's Repo Conventions section calls this
   out explicitly).
2. **002 second.** Purely additive on top of 001's nav markup; no shared
   CSS with 001 beyond both using `var(--ease-out)`/`var(--accent)`, which
   already exist as tokens either way.

## Dependencies

- Both plans target the same file: `index.html`, now living in this repo
  (https://github.com/ImJustIvaan/IvaanSondhi), also published as
  https://claude.ai/code/artifact/2913ce18-83df-4471-af7d-c7ea54ec275a.
- The repo was empty when `index.html` was added — no prior commit to stamp
  these plans against. Line references in both plans match `index.html`'s
  content as committed; re-verify against `git blame`/`git diff` before
  applying either plan if the file has changed since.
