# 002 — Highlight the nav link for the section currently in view

- **Status**: TODO
- **Commit**: no git repo (single-file artifact: `index.html`, published as https://claude.ai/code/artifact/2913ce18-83df-4471-af7d-c7ea54ec275a)
- **Severity**: MEDIUM
- **Category**: 8. Missed opportunities (additive)
- **Estimated scope**: 1 file (the artifact HTML), ~15 new CSS lines + ~20 new JS lines

## Problem

The sticky top nav (`.toplinks`, `index.html:106-120`) links to
`#about`, `#work`, `#now`, `#contact` but gives no feedback about which
section the reader is currently scrolled into — every link looks identical
regardless of scroll position. The user explicitly asked for this: the nav
should show which area is "focused" (in view), the same way the cursor
marks the current typing position.

Current markup and CSS:

```html
<!-- index.html:410-425 -->
<div class="topbar">
  <div class="topbar-inner">
    <a class="brand" href="#top"><span class="dot"></span>ivaan.sondhi</a>
    <nav class="toplinks">
      <a href="#about">about</a>
      <a href="#work">work</a>
      <a href="#now">now</a>
      <a href="#contact">contact</a>
    </nav>
  </div>
</div>
```

```css
/* index.html:112-117 — current */
.toplinks a {
  text-decoration: none;
  color: var(--muted);
  transition: color 0.15s ease;
}
.toplinks a:hover { color: var(--ink); }
```

There is no `.is-active` (or equivalent) state, and nothing in the file
tracks scroll position against section boundaries.

## Target

The nav link for the section currently in the viewport turns `var(--ink)`
(matching the existing hover color, so active and hover read consistently)
and gains a small accent-colored underline dot that slides between links
rather than popping in fresh each time — reusing this file's existing
"small accent dot" motif already used for `.brand .dot` at line 101-105.

```css
/* target — replace the block at index.html:112-117 */
.toplinks a {
  position: relative;
  text-decoration: none;
  color: var(--muted);
  transition: color 0.15s ease;
}
.toplinks a:hover { color: var(--ink); }
.toplinks a.is-active { color: var(--ink); }
.toplinks a.is-active::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: -0.4rem;
  height: 2px;
  background: var(--accent);
  border-radius: 1px;
}
```

No sliding-underline element is introduced (that would need a positioned
wrapper this nav doesn't have); the per-link `::after` underline is the
target — simple, and it matches the file's preference for plain CSS over
extra wrapper markup.

JS: reuse the same `IntersectionObserver` pattern plan 001 introduces (if
001 has already been applied, add to the same `<script>` block instead of a
second one — see Repo conventions below). This does not fade sections in; it
only toggles `.is-active` on the matching nav link as each section crosses a
fixed point near the top of the viewport, so it must observe with a tight
`rootMargin` rather than the `0.15` threshold plan 001 uses for reveals.

```html
<!-- target — nav active-state tracking -->
<script>
  (function () {
    var sections = ['about', 'work', 'now', 'contact']
      .map(function (id) { return document.getElementById(id); })
      .filter(Boolean);
    var links = Array.prototype.slice.call(
      document.querySelectorAll('.toplinks a')
    );
    function linkFor(id) {
      return links.find(function (a) { return a.getAttribute('href') === '#' + id; });
    }
    if (!('IntersectionObserver' in window) || sections.length === 0) return;

    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        var link = linkFor(entry.target.id);
        if (!link) return;
        if (entry.isIntersecting) {
          links.forEach(function (a) { a.classList.remove('is-active'); });
          link.classList.add('is-active');
        }
      });
    }, { rootMargin: '-45% 0px -50% 0px', threshold: 0 });

    sections.forEach(function (section) { io.observe(section); });
  })();
</script>
```

The `rootMargin: '-45% 0px -50% 0px'` shrinks the observer's trigger zone to
a thin horizontal band roughly in the middle of the viewport, so the active
link switches when a section's content is genuinely centered in view, not
the instant its top edge appears.

## Repo conventions to follow

- The file's existing "accent marker" pattern is `.brand .dot` (line
  101-105): a small solid accent-colored shape next to a nav-adjacent label.
  The `.is-active::after` underline in Target reuses `var(--accent)` for the
  same reason — it is the file's one sanctioned accent color, per the
  Color Consistency Lock already followed everywhere else on the page.
- If plan 001 (`001-scroll-reveal.md`) has already been executed, this file
  will already contain one `<script>` IIFE before the closing `</div>` at the
  end of the body. In that case, add this plan's IntersectionObserver logic
  as a second, separate IIFE in the *same* `<script>` tag (do not create a
  second `<script>` tag) — matching the file's one-script-block convention.
  If 001 has not been applied yet, add a new `<script>` tag in the same
  location 001 specifies (just before the final closing `</div>` of `.wrap`).
- Transition duration/easing for `.toplinks a` color already uses `0.15s
  ease` (line 115) — keep that value for the color change; do not introduce
  a new duration for this plan's color transition, only add the new
  `::after` underline which appears instantly with `.is-active` (no
  transition needed on an underline that pops in with its link's own
  color-fade).

## Steps

1. Replace the `.toplinks a` / `.toplinks a:hover` block at
   `index.html:112-117` with the Target CSS above (adds
   `position: relative`, `.is-active`, and `.is-active::after`).
2. Add the nav-active-state `<script>` IIFE from Target. If a `<script>` tag
   already exists in the file (e.g. from plan 001), insert this IIFE inside
   it as a second, separate `(function () { ... })();` block. Otherwise add
   a new `<script>` tag just before the closing `</div>` of `.wrap` (after
   line 552 in the current file).
3. Republish the artifact (same file path, same URL) so the change is live.

## Boundaries

- Do NOT add an active state for `#top` / `.brand` — only the four
  `.toplinks` entries (`about`, `work`, `now`, `contact`) are in scope.
- Do NOT build a sliding/animated underline that moves between links (no
  shared positioned element, no `layoutId`-style morph) — a per-link
  `::after` that appears with its link is the full scope of this plan.
- Do NOT change `.topbar` or `.topbar-inner` positioning/sizing.
- If the four section IDs (`about`, `work`, `now`, `contact`) do not match
  what's in the file when you open it (drift since this plan was written),
  STOP and report instead of guessing new IDs.

## Verification

- **Mechanical**: open the file (or published artifact URL) in a browser,
  open the console, confirm no errors on load or scroll.
- **Feel check**: scroll slowly from the hero to the footer and confirm:
  - Exactly one `.toplinks` link is `.is-active` (has the accent underline)
    at any scroll position past the hero, never zero and never more than
    one.
  - The active link updates to `work` as the project list scrolls into the
    middle of the viewport, then to `now`, then to `contact`, in that order,
    each roughly when that section's content is centered on screen rather
    than the instant its top edge appears.
  - Scrolling back up returns the active state to `about` correctly (the
    observer must not get "stuck" on a previously active link).
  - In DevTools, temporarily narrow the viewport to mobile width and confirm
    the underline still renders correctly under the shortened `.toplinks`
    (the `now` link is hidden below 640px per the existing
    `.toplinks a:nth-child(3) { display: none; }` rule at line 118-120 — the
    active-state logic must not error when that link is hidden, since
    `linkFor('now')` will still find the element even though it's
    `display: none`).
- **Done when**: the nav link matching the in-view section is visually
  distinct (ink color + accent underline) throughout a full scroll from top
  to bottom, with no flicker between two active links at once.
