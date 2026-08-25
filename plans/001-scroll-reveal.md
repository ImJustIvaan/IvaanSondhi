# 001 — Add scroll-reveal to section content and project rows

- **Status**: DONE
- **Commit**: no git repo (single-file artifact: `index.html`, published as https://claude.ai/code/artifact/2913ce18-83df-4471-af7d-c7ea54ec275a)
- **Severity**: MEDIUM
- **Category**: 8. Missed opportunities (additive)
- **Estimated scope**: 1 file (the artifact HTML), ~25 new CSS lines + ~15 new JS lines

## Problem

The page has no motion opportunities category — everything below the hero
snaps into the viewport with no transition. Sections (`#about`, `#work`,
`#now`, `#contact`) and the six project rows inside `#work` all render fully
static; there is no `@keyframes`, no `IntersectionObserver`, no
`whileInView`-equivalent anywhere in the file outside the hero's
`.cursor` blink.

Relevant current markup, `index.html`:

```html
<!-- line 442 -->
<section id="about">
  ...
</section>

<!-- line 462 -->
<section id="work">
  <div class="section-head">...</div>
  <div class="projects">
    <a class="project" href="#contact">
      <span class="idx">01</span>
      <div><h3>Minimal Clock</h3></div>
      <span class="go">view &rarr;</span>
    </a>
    <!-- 4 more identical .project rows -->
  </div>
  <p class="more-note">(and many more to come)</p>
</section>
```

No CSS class currently controls entrance opacity/transform state for
`section` or `.project`.

## Target

Each top-level section fades and rises into place the first time it enters
the viewport; the five `.project` rows inside `#work` do the same but
staggered 60ms apart so the list reads as a sequence, not a single block.
Reduced motion drops the movement but keeps the fade.

```css
/* target — insert near the other keyframe/animation rules, after the .cursor block (~line 183) */
.reveal {
  opacity: 0;
  transform: translateY(16px);
  transition: opacity 500ms var(--ease-out), transform 500ms var(--ease-out);
}
.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}
.reveal-stagger.is-visible {
  transition-delay: calc(var(--reveal-index, 0) * 60ms);
}

@media (prefers-reduced-motion: reduce) {
  .reveal {
    transform: none;
    transition: opacity 300ms ease;
  }
}
```

Add the shared easing token to `:root` (it does not exist yet):

```css
/* target — inside :root, after --code-bg (~line 16) */
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);
```

Markup changes — add `class="reveal"` to each `section` that should animate,
and `class="reveal reveal-stagger" style="--reveal-index: N"` to each
`.project` row (N = 0-indexed row position):

```html
<!-- target -->
<section id="about" class="reveal">

<section id="work" class="reveal">
  ...
  <div class="projects">
    <a class="project reveal reveal-stagger" style="--reveal-index: 0" href="#contact">
      <span class="idx">01</span>
      <div><h3>Minimal Clock</h3></div>
      <span class="go">view &rarr;</span>
    </a>
    <a class="project reveal reveal-stagger" style="--reveal-index: 1" href="#contact">
      <span class="idx">02</span>
      <div><h3>Dice Roller</h3></div>
      <span class="go">view &rarr;</span>
    </a>
    <!-- --reveal-index: 2, 3, 4 for the remaining three rows, same pattern -->
  </div>
</section>

<section id="now" class="now reveal">

<section id="contact" class="reveal">
```

Do **not** add `.reveal` to the `.hero` section — the hero is above the fold
on load and should not fade in after a scroll trigger; it is out of scope for
this plan (see Boundaries).

JS to drive the reveal, appended at the end of the file in a `<script>` tag
(there is currently no `<script>` tag in the file — add one just before the
closing `</div>` of `.wrap`, i.e. after line 552):

```html
<script>
  (function () {
    var targets = document.querySelectorAll('.reveal');
    if (!('IntersectionObserver' in window)) {
      targets.forEach(function (el) { el.classList.add('is-visible'); });
      return;
    }
    var io = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          io.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });
    targets.forEach(function (el) { io.observe(el); });
  })();
</script>
```

## Repo conventions to follow

- This file has no existing motion tokens; `--ease-out` above is the first
  one. Place it inside the existing `:root { ... }` block (line 7-21),
  directly after `--code-bg: #eee9df;` (line 16), so it sits alongside the
  other design tokens rather than floating in a separate block.
- The file's existing reduced-motion pattern is the `.cursor` block at line
  181-183 (`@media (prefers-reduced-motion: reduce) { .cursor { animation: none; } }`).
  Follow the same shape: keep the opacity feedback, drop the transform.
- The file has no `<script>` tag today. Use a single IIFE like the example
  above rather than multiple inline scripts, matching the file's existing
  practice of one `<style>` block for all CSS.

## Steps

1. In the `:root` block (line 7-21 of `index.html`), add
   `--ease-out: cubic-bezier(0.23, 1, 0.32, 1);` immediately after
   `--code-bg: #eee9df;`.
2. Immediately after the existing `.cursor` / `@keyframes blink` /
   reduced-motion block (ends at line 183), insert the `.reveal`,
   `.reveal.is-visible`, `.reveal-stagger.is-visible`, and the
   `prefers-reduced-motion` override shown in Target above.
3. Add `class="reveal"` to the four section elements: `#about` (line 442),
   `#work` (line 462), `#now` (line 497 — append to the existing
   `class="now"`, giving `class="now reveal"`), and `#contact` (line 532).
4. Add `class="project reveal reveal-stagger" style="--reveal-index: N"` to
   each of the five `.project` anchors inside `#work` (lines 468, 473, 478,
   483, 488), replacing the current bare `class="project"`, with N = 0, 1, 2,
   3, 4 in row order.
5. Add the `<script>` block from Target directly before the final closing
   `</div>` at line 552.
6. Republish the artifact (same file path, same URL) so the change is live.

## Boundaries

- Do NOT add `.reveal` to `.hero` — it must render fully visible on first
  paint with no observer-driven delay.
- Do NOT change any section's existing layout, grid, or spacing rules —
  opacity/transform only.
- Do NOT add a new animation library (Motion, GSAP, etc.) — plain CSS +
  `IntersectionObserver` only, matching the file's current zero-dependency,
  single-file approach.
- Do NOT change the `.cursor` blink animation or its reduced-motion block.
- If the `#work` section no longer has exactly five `.project` rows when you
  open the file (drift since this plan was written), STOP and report instead
  of guessing indices.

## Verification

- **Mechanical**: open the HTML file directly in a browser (or via the
  published artifact URL) and confirm no console errors on load.
- **Feel check**: scroll from the top of the page down to the footer and
  confirm:
  - `#about`, `#work`, `#now`, and `#contact` each fade+rise in once, the
    first time they cross into view, and never repeat on scroll-back-up.
  - The five project rows reveal in a visible left-to-right... actually
    top-to-bottom cascade, roughly 60ms apart, not all at once.
  - The hero content is visible immediately on load with no fade delay.
  - In DevTools Rendering panel, set "Emulate CSS media feature
    prefers-reduced-motion: reduce" and reload: sections still fade in
    (opacity change) but do not rise (no `translateY` movement).
- **Done when**: all four sections and all five project rows have working
  reveal-on-scroll behavior, the hero is unaffected, and reduced-motion
  drops the vertical movement while keeping the fade.
