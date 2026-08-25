# 004 — Use linear easing for the looping brand-dot pulse

- **Status**: DONE
- **Commit**: 19104f4
- **Severity**: MEDIUM
- **Category**: 2. Easing & duration
- **Estimated scope**: 1 file (`index.html`), 1 line changed

## Problem

`.brand .dot::after` runs the `dot-pulse` keyframe animation forever, on a
2.4s loop, using `var(--ease-ui)` — the file's one shared easing token,
defined as a strong ease-out curve intended for entrances and exits:

```css
/* index.html:17 — current */
--ease-ui: cubic-bezier(0.23, 1, 0.32, 1);
```

```css
/* index.html:146-158 — current */
.brand .dot::after {
  content: "";
  position: absolute;
  inset: -4px;
  border-radius: 50%;
  border: 1px solid var(--accent);
  opacity: 0.6;
  animation: dot-pulse 2.4s var(--ease-ui) infinite;
}
@keyframes dot-pulse {
  0% { transform: scale(0.6); opacity: 0.6; }
  100% { transform: scale(1.6); opacity: 0; }
}
```

Per this repo's own animation decision tree (AUDIT.md §2, "Easing &
duration"):

> Constant motion (marquee, progress) → `linear`

`.brand .dot::after` is exactly that case — a continuous, infinitely
repeating loop, not a one-off entrance or exit. Using a strong ease-out
curve on a repeating animation means each cycle decelerates hard toward
the end of its scale/fade, then jumps straight back to the start of the
next cycle at full speed — visually reads as a stutter or snap at the loop
seam, especially since this element lives in the sticky top nav and is
visible continuously for as long as the page is open.

## Target

```css
/* target — index.html:153, only the animation line changes */
.brand .dot::after {
  content: "";
  position: absolute;
  inset: -4px;
  border-radius: 50%;
  border: 1px solid var(--accent);
  opacity: 0.6;
  animation: dot-pulse 2.4s linear infinite;
}
```

No other property changes. The `dot-pulse` `@keyframes` block
(`index.html:155-158`), the 2.4s duration, and the `infinite` repeat count
all stay exactly as they are — only the easing keyword changes from
`var(--ease-ui)` to `linear`.

## Repo conventions to follow

- This is the only continuously-looping (`infinite`) CSS animation in the
  file that currently uses `var(--ease-ui)`. The other two `infinite`
  loops — `.cursor` (`index.html:298`, `animation: blink 1.05s step-end
  infinite`) and `.terminal-caret` (`index.html:283`, `animation: blink
  1.05s step-end infinite`) — already correctly use `step-end`, not
  `var(--ease-ui)` or `ease`, because a blinking caret is a binary
  on/off state, not a continuous tween. `dot-pulse` is a continuous
  scale/fade tween, so `linear` (not `step-end`) is the correct match per
  AUDIT.md's decision tree — use `.cursor`/`.terminal-caret` as the
  reference for "this file already treats infinite loops specially," not
  as a literal value to copy.
- Do not introduce a new `--ease-linear` token for this — `linear` is a
  CSS keyword, not a custom curve, and the file does not tokenize built-in
  keywords elsewhere (e.g. `step-end` above is used bare).

## Steps

1. In `index.html`, on the line currently reading
   `animation: dot-pulse 2.4s var(--ease-ui) infinite;` (line 153, inside
   the `.brand .dot::after` rule), change `var(--ease-ui)` to `linear`,
   producing `animation: dot-pulse 2.4s linear infinite;`.
2. Do not change any other line in the file.
3. Republish/redeploy (commit and push to `main`).

## Boundaries

- Do NOT change the `dot-pulse` `@keyframes` block itself, the 2.4s
  duration, or the `infinite` keyword.
- Do NOT change `.cursor` or `.terminal-caret`'s `step-end` easing — those
  are correct as-is and out of scope.
- Do NOT touch the `prefers-reduced-motion` override for this element at
  `index.html:159-161` (`.brand .dot::after { animation: none; display:
  none; }`) — it already correctly disables the loop entirely under
  reduced motion, which is the right behavior and needs no change.
- If line 153 does not read exactly
  `animation: dot-pulse 2.4s var(--ease-ui) infinite;` when you open the
  file (drift since this plan was written), STOP and report instead of
  guessing which line to change.

## Verification

- **Mechanical**: open the file in a browser, confirm no console errors.
- **Feel check**:
  - Watch the small accent-colored ring around the nav dot (top-left,
    next to "ivaan.sondhi") for at least 3 full cycles (~7.2s).
  - Confirm the ring now expands and fades at a constant, even rate
    throughout each 2.4s cycle — no more deceleration-then-snap at the
    loop boundary.
  - In Chrome DevTools' Animations panel, select the `dot-pulse`
    animation and set playback to 10%; scrub through one full cycle and
    confirm the easing curve shown is a straight diagonal line (linear),
    not the S-curve `var(--ease-ui)` previously produced.
  - Confirm the ring still fully disappears (via the existing
    `display: none` override) when "Emulate CSS media feature
    prefers-reduced-motion: reduce" is set in DevTools Rendering panel.
- **Done when**: the pulse loop reads as a smooth, continuous ripple with
  no visible snap at the seam between cycles, and the reduced-motion
  behavior is unchanged from before.
