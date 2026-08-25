# Animation plans — index.html

| # | Title | Severity | Status |
| --- | --- | --- | --- |
| 001 | [Add scroll-reveal to section content and project rows](001-scroll-reveal.md) | MEDIUM | DONE |
| 002 | [Highlight the nav link for the section currently in view](002-nav-active-state.md) | MEDIUM | DONE |
| 003 | [Make the hero heading's real text available immediately](003-hero-heading-accessible-text.md) | HIGH | DONE |
| 004 | [Use linear easing for the looping brand-dot pulse](004-dot-pulse-linear-easing.md) | MEDIUM | DONE |
| 005 | [Consolidate the two hand-rolled typewriter implementations](005-consolidate-typewriter-helper.md) | LOW | DONE |

## Recommended order

1. **001, then 002** (already done — see above).
2. **003 next.** Highest severity (accessibility/correctness) and it
   removes the hero's `setTimeout` typewriter entirely, replacing it with a
   CSS `clip-path` wipe. This changes what plan 005 has to consolidate.
3. **004 any time.** Fully independent one-line change (`.brand
   .dot::after` easing) — no dependency on 003 or 005, can run before,
   after, or in parallel with either.
4. **005 last.** Its Steps explicitly branch on whether 003 has already
   run: if it has, 005 only touches the terminal typewriter and adds the
   shared `typeText` helper; if 003 hasn't run yet, 005 leaves the hero
   typewriter untouched (with a `// TODO: plan 003` marker) and only
   consolidates the terminal call site. Running 003 first is recommended
   so 005 does strictly less work.

## Dependencies

- All five plans target the same file: `index.html`, living in this repo
  (https://github.com/ImJustIvaan/IvaanSondhi), also published as
  https://claude.ai/code/artifact/2913ce18-83df-4471-af7d-c7ea54ec275a and
  served live at https://imjustivaan.github.io/IvaanSondhi/.
- **003 and 005 interact**: 005 checks, as its first step, whether 003's
  hero-heading changes are already present, and branches its own scope
  accordingly (see plan 005's Steps and Boundaries). Neither plan requires
  the other to run first, but running 003 before 005 means 005 has less to
  do.
- **004 is fully independent** of every other plan in this directory — a
  single easing-keyword change with no shared markup or token overlap.
- Plans 001-002 were written and stamped when the repo had no commits yet
  ("no git repo" in their headers). Plans 003-005 are stamped against
  commit `19104f4`. Re-verify line numbers against the current file before
  applying any plan if it has drifted since its stamped commit.
