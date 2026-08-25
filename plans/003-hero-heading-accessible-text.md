# 003 — Make the hero heading's real text available immediately

- **Status**: DONE
- **Commit**: 19104f4
- **Severity**: HIGH
- **Category**: 6. Accessibility / correctness
- **Estimated scope**: 1 file (`index.html`), ~15 CSS lines changed, ~45 JS lines changed, 1 markup line changed

## Problem

The hero `<h1>` has no real text content in the DOM until the JS typewriter
finishes writing it in, character by character, roughly 1.2 seconds after
page load. The only immediate fallback is a `<noscript>` block, which only
helps visitors with JavaScript fully disabled — it does nothing for:

- Screen reader users with JS enabled who land on the page while the
  heading is still empty or mid-type.
- Search engine crawlers or link-preview bots that snapshot the DOM before
  the typing loop completes.
- Any visitor on a slow connection where the script tag hasn't executed yet.

Current markup, `index.html:608`:

```html
<h1><noscript>Ivaan Sondhi builds <em>small</em> things well</noscript><span id="typeTarget"></span><span class="cursor" aria-hidden="true"></span></h1>
```

Current JS that builds the visible text one character at a time into
`#typeTarget`, `index.html:736-781`:

```js
<script>
  (function () {
    var target = document.getElementById('typeTarget');
    if (!target) return;
    var segments = [
      { text: 'Ivaan Sondhi builds ', em: false },
      { text: 'small', em: true },
      { text: ' things well', em: false }
    ];
    var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    if (reduceMotion) {
      segments.forEach(function (seg) {
        var node = seg.em ? document.createElement('em') : document.createTextNode('');
        if (seg.em) { node.textContent = seg.text; target.appendChild(node); }
        else { target.appendChild(document.createTextNode(seg.text)); }
      });
      return;
    }

    var segIndex = 0;
    var charIndex = 0;
    var currentEl = null;

    function typeNext() {
      if (segIndex >= segments.length) return;
      var seg = segments[segIndex];
      if (charIndex === 0) {
        currentEl = seg.em ? document.createElement('em') : document.createTextNode('');
        target.appendChild(currentEl);
      }
      charIndex++;
      var slice = seg.text.slice(0, charIndex);
      if (seg.em) { currentEl.textContent = slice; }
      else { currentEl.textContent = slice; }

      if (charIndex >= seg.text.length) {
        segIndex++;
        charIndex = 0;
      }
      if (segIndex < segments.length) {
        setTimeout(typeNext, 34);
      }
    }
    typeNext();
  })();
```

## Target

The `<h1>` always contains its real, final text in the DOM — visible to
screen readers, crawlers, and no-JS visitors from the very first paint. The
typewriter becomes a purely decorative overlay: the real text is rendered
invisibly (but present, so it reserves layout space and is announced
correctly), and a visual copy on top of it is revealed left-to-right using a
`clip-path` wipe (mask-style reveal, per this repo's own AUDIT.md §8 "Missed
opportunities" guidance to use `clip-path: inset()` reveals rather than
per-character DOM mutation). This replaces the char-by-char `textContent`
approach entirely, so there is no window where the accessible text is empty.

Target markup, replacing `index.html:608`:

```html
<h1 class="hero-heading">
  <span class="hero-heading-real">Ivaan Sondhi builds <em>small</em> things well</span>
  <span class="hero-heading-reveal" aria-hidden="true">Ivaan Sondhi builds <em>small</em> things well<span class="cursor" aria-hidden="true"></span></span>
</h1>
```

Target CSS — add near the existing `.hero h1` rule (`index.html:208-217`),
replacing nothing (this is additive; `.hero h1` itself stays as the shared
font/size rule and now applies to `.hero-heading`):

```css
/* target — rename .hero h1 selector to .hero .hero-heading, keep all existing declarations unchanged */
.hero .hero-heading {
  position: relative;
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(2.9rem, 7.4vw, 5.4rem);
  line-height: 1.03;
  letter-spacing: -0.02em;
  margin: 0 0 1.1rem;
  text-wrap: balance;
  max-width: 16ch;
}
.hero-heading-real {
  visibility: hidden;
}
.hero-heading-reveal {
  position: absolute;
  inset: 0;
  visibility: visible;
  clip-path: inset(0 100% 0 0);
}
.hero-heading-reveal.is-typed {
  clip-path: inset(0 0 0 0);
  transition: clip-path 1100ms var(--ease-ui);
}
@media (prefers-reduced-motion: reduce) {
  .hero-heading-reveal {
    clip-path: inset(0 0 0 0);
    transition: none;
  }
}
```

`.hero h1 em` (`index.html:218-221`) stays exactly as-is — it already
targets any `em` inside `.hero h1`, and since `.hero-heading` keeps the
`.hero h1`-equivalent selector rename, update that selector too (see Steps).

Target JS — replace the entire IIFE at `index.html:736-781` with:

```js
<script>
  (function () {
    var reveal = document.querySelector('.hero-heading-reveal');
    if (!reveal) return;
    var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (reduceMotion) return;
    requestAnimationFrame(function () {
      reveal.classList.add('is-typed');
    });
  })();
```

## Repo conventions to follow

- Reuse the existing `--ease-ui: cubic-bezier(0.23, 1, 0.32, 1)` token
  (`index.html:17`) for the reveal transition — do not introduce a new
  curve.
- The repo already uses `clip-path` nowhere else, but AUDIT.md (loaded for
  this audit) explicitly recommends `clip-path: inset()` reveals over
  hardcoded pixel offsets or DOM text mutation for this exact scenario —
  follow that guidance rather than keeping the character-by-character
  `textContent` approach.
- Keep the existing `.cursor` blink element and its reduced-motion guard
  (`index.html:293-303`) unchanged; it now lives inside
  `.hero-heading-reveal` at the end of the text, same visual position as
  before.
- `prefers-reduced-motion` handling in this file always keeps final content
  visible with a shorter/no transition rather than removing content — match
  that pattern (see `.reveal` at `index.html:317-322` as the exemplar).

## Steps

1. In `index.html`, rename the CSS selector `.hero h1` (`index.html:208`) to
   `.hero .hero-heading`, keeping every declaration inside identical.
2. Rename the CSS selector `.hero h1 em` (`index.html:218`) to
   `.hero .hero-heading em`, keeping its declarations (`font-style: normal;
   color: var(--accent);`) identical.
3. Immediately after the renamed `.hero .hero-heading` block, add the four
   new rules from Target above: `.hero-heading-real`,
   `.hero-heading-reveal`, `.hero-heading-reveal.is-typed`, and the
   `prefers-reduced-motion` override.
4. Replace the `<h1>` markup at `index.html:608` with the Target markup
   above — note the class changes from `hero h1` bare tag to
   `<h1 class="hero-heading">`, and the old `<noscript>` /
   `<span id="typeTarget">` structure is fully replaced by the two new
   spans.
5. Replace the entire typewriter IIFE at `index.html:736-781` with the
   Target JS above (7 lines). Delete the old 46-line implementation in
   full — do not leave the old `typeNext` function dead in the file.
6. Republish/redeploy (commit and push to `main`, matching how prior plans
   in this repo were shipped).

## Boundaries

- Do NOT change the `.hero p.lede`, `.eyebrow`, or `.hero-side` rules —
  out of scope.
- Do NOT change the `.cursor` blink keyframes or its existing
  reduced-motion guard — only its DOM position changes (now inside
  `.hero-heading-reveal`), not its CSS.
- Do NOT add `aria-live` to any element in this heading — the real text is
  static and present on load, so no live-region behavior is needed or
  wanted.
- Do NOT touch the separate terminal-command typewriter IIFE
  (`index.html:826-858`) — that one is in scope for plan 005, not this one.
- If the `<h1>` markup at line 608 doesn't match what's quoted above
  (drift since this plan was written), STOP and report instead of
  guessing a replacement.

## Verification

- **Mechanical**: open the file in a browser, view page source /
  "Inspect Element" on the `<h1>` immediately after load (before the reveal
  transition finishes) and confirm `.hero-heading-real` contains the full
  text "Ivaan Sondhi builds small things well" in the DOM at all times,
  not just after the transition completes.
- **Feel check**:
  - Load the page and watch the heading: it should wipe in from left to
    right over ~1.1s, ending in the same visual position/size as before.
  - Run a screen reader (or Chrome DevTools' Accessibility Tree panel) and
    confirm the `<h1>` announces the full sentence immediately on page
    load, not empty and not character-by-character.
  - Disable JavaScript entirely and reload: the heading should render
    fully and instantly (no `<noscript>` needed anymore since the real
    text is always in the DOM — confirm no visual difference from the
    JS-enabled static end-state).
  - In DevTools Rendering panel, set "Emulate CSS media feature
    prefers-reduced-motion: reduce" and reload: the heading should appear
    fully formed instantly, no wipe animation.
  - Confirm "small" still renders in the accent color (`var(--accent)`) in
    both the hidden real text and the visible reveal layer.
- **Done when**: the `<h1>`'s real text is present in the DOM from first
  paint (verifiable via view-source or an immediate DOM inspection), the
  visual wipe-in effect still plays for JS+motion-enabled visitors, and the
  old empty-then-typed window is fully eliminated.
