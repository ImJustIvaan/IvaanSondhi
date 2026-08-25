# 005 — Consolidate the two hand-rolled typewriter implementations

- **Status**: TODO
- **Commit**: 19104f4
- **Severity**: LOW
- **Category**: 7. Cohesion & tokens
- **Estimated scope**: 1 file (`index.html`), ~60 JS lines replaced with ~25

## Problem

`index.html` contains two separate, near-identical hand-rolled typewriter
implementations, each using `setTimeout` to reveal text one character at a
time, each with its own slightly different per-character delay and no
shared helper or timing token:

Implementation 1 — hero heading, `index.html:736-781` (46 lines), delay
`34` ms/char:

```js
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

Implementation 2 — terminal command, `index.html:826-858` (33 lines),
delay `32` ms/char:

```js
(function () {
  var el = document.getElementById('osPrompt');
  if (!el) return;
  var ua = navigator.userAgent || '';
  var commands = {
    windows: 'rmdir /s /q .\\limits',
    mac: 'sudo rm -rf ./limits',
    linux: 'sudo rm -rf --no-preserve-root /limits'
  };
  var text = commands.mac;
  if (/Windows/i.test(ua)) {
    text = commands.windows;
  } else if (/Linux/i.test(ua) && !/Android/i.test(ua)) {
    text = commands.linux;
  } else if (/Mac OS X|Macintosh/i.test(ua)) {
    text = commands.mac;
  }

  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduceMotion) {
    el.textContent = text;
    return;
  }

  var i = 0;
  (function type() {
    el.textContent = text.slice(0, i);
    i++;
    if (i <= text.length) {
      setTimeout(type, 32);
    }
  })();
})();
```

Two near-identical loops with two arbitrary, unrelated per-character
delays (34ms vs 32ms) is a token-consolidation finding per AUDIT.md §7:
"Curves and durations should live as shared tokens. Five hand-typed
cubic-beziers that almost match is a consolidation finding" — the same
logic applies to these two hand-typed millisecond delays.

**Dependency note**: plan `003-hero-heading-accessible-text.md` (also
written from this same audit) replaces Implementation 1 entirely with a
CSS `clip-path` wipe, removing the hero typewriter's `setTimeout` loop
altogether. If plan 003 has already been executed before this plan is
picked up, only Implementation 2 (the terminal command) remains, and there
is nothing left to consolidate — see Boundaries below for what to do in
that case.

## Target

A single shared `typeText(el, text, delayMs)` helper used by whichever
typewriter loop(s) still exist at execution time, with one shared delay
constant instead of two arbitrary ones:

```js
/* target — shared helper, replaces per-implementation typing loops */
function typeText(el, text, delayMs, onDone) {
  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduceMotion) {
    el.textContent = text;
    if (onDone) onDone();
    return;
  }
  var i = 0;
  (function tick() {
    el.textContent = text.slice(0, i);
    i++;
    if (i <= text.length) {
      setTimeout(tick, delayMs);
    } else if (onDone) {
      onDone();
    }
  })();
}
```

Use one shared delay for both call sites: `32` ms/char (the terminal
command's existing value — keep it, since it is the delay that survives if
plan 003 has already removed the hero implementation; do not invent a
third value).

If **only** the terminal typewriter remains (plan 003 already executed),
the terminal IIFE at `index.html:826-858` becomes:

```js
(function () {
  var el = document.getElementById('osPrompt');
  if (!el) return;
  var ua = navigator.userAgent || '';
  var commands = {
    windows: 'rmdir /s /q .\\limits',
    mac: 'sudo rm -rf ./limits',
    linux: 'sudo rm -rf --no-preserve-root /limits'
  };
  var text = commands.mac;
  if (/Windows/i.test(ua)) {
    text = commands.windows;
  } else if (/Linux/i.test(ua) && !/Android/i.test(ua)) {
    text = commands.linux;
  } else if (/Mac OS X|Macintosh/i.test(ua)) {
    text = commands.mac;
  }
  typeText(el, text, 32);
})();
```

If plan 003 has **not** been executed yet and both typewriters still
exist, the hero implementation's `segments`-based typing (which types
across three text/em segments, not one flat string) does not fit the
single-string `typeText` helper as-is — in that case, only consolidate the
terminal command call site to use `typeText`, and leave a `// TODO:
plan 003 will replace this typewriter entirely` comment above the hero
IIFE rather than trying to force the segmented hero logic into the
flat-string helper. Do not invent a segmented variant of `typeText` — that
duplicates plan 003's work with a different, throwaway design.

## Repo conventions to follow

- Both existing implementations already check `prefers-reduced-motion`
  and short-circuit to instant full text — `typeText` preserves that
  exact behavior as its first branch, matching the pattern used
  throughout this file (e.g. `.reveal`'s reduced-motion override at
  `index.html:317-322`).
- Place the new `typeText` function as its own top-level function
  declaration inside the single `<script>` tag, above the first IIFE that
  uses it — this file currently uses IIFEs for every other behavior block,
  but a shared helper used by multiple call sites should be a named
  function, not wrapped in its own IIFE, so both call sites can reference
  it.

## Steps

1. Open `index.html` and check whether `index.html:736-781` (the hero
   `#typeTarget` segmented typewriter IIFE) still exists as quoted in
   Implementation 1 above.
2. **If it still exists** (plan 003 not yet executed): add the `typeText`
   helper function (Target above) as a new top-level function at the start
   of the `<script>` block (immediately after the opening `<script>` tag,
   before the first IIFE). Leave the hero IIFE untouched. Replace only the
   terminal IIFE's typing loop (the `var i = 0; (function type() {...})();`
   block inside Implementation 2) with a call to `typeText(el, text, 32)`,
   keeping everything else in that IIFE (the UA sniffing, the
   `reduceMotion` early-return is now handled inside `typeText`, so remove
   the terminal IIFE's own now-redundant `reduceMotion` check and early
   return, since `typeText` handles it).
3. **If it does not exist** (plan 003 already executed, hero heading now
   uses the CSS `clip-path` approach): add the `typeText` helper as in
   step 2, and replace the terminal IIFE's typing loop the same way. There
   is no hero IIFE to touch in this case.
4. Republish/redeploy (commit and push to `main`).

## Boundaries

- Do NOT modify the UA-sniffing logic (`commands` object, the
  `Windows`/`Linux`/`Mac OS X` regex checks) inside the terminal IIFE —
  only its typing-loop internals change.
- Do NOT attempt to force the hero's segmented (`em`-aware) typing into
  the flat-string `typeText` helper — if the hero IIFE still exists when
  this plan runs, leave it as its own implementation with a `// TODO:
  plan 003` comment, per Target above.
- Do NOT change the `32` ms delay value — it is the one surviving value
  from the two originals, chosen because it is the terminal command's
  existing delay and plan 003 removes the hero's `34` ms value entirely.
- If neither typewriter IIFE is found at their expected locations (drift
  beyond just plan 003 having run), STOP and report instead of guessing.

## Verification

- **Mechanical**: open the file in a browser, confirm no console errors,
  confirm `typeText` is defined before any call site that uses it (check
  DevTools console for `ReferenceError: typeText is not defined`, which
  would indicate ordering was done wrong).
- **Feel check**:
  - Reload the page and confirm the terminal command in the `.terminal`
    chip still types out character-by-character at the same visible speed
    as before this change.
  - If the hero IIFE still exists post-change, confirm it still types out
    exactly as before (untouched).
  - Toggle "Emulate CSS media feature prefers-reduced-motion: reduce" in
    DevTools and reload: the terminal command should appear instantly,
    fully formed, with no typing animation.
- **Done when**: there is exactly one typing implementation (`typeText`)
  backing every remaining char-by-char reveal on the page, with no
  duplicated `setTimeout` loop logic left in the file.
