---
name: anim-size-morph
description: 'Build a single-file animated HTML card with a box that resizes between discrete labelled states while attached metrics update. Use this whenever the idea is "the same thing at different sizes, and shrinking costs you something" — quantization, compression, image or video encoding tiers, instance sizing, pricing tiers, model distillation, resolution tradeoffs, storage classes. Reach for it for any animated explainer or infographic about tradeoffs between size, cost and quality.'
---

# Size Morph

A box snaps between labelled states while its metrics update alongside. The
motion only teaches if the metrics include what shrinking *costs* — otherwise the
card is an advertisement for the smallest option.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- precision or fidelity tiers — FP16 / INT8 / INT4, image quality levels, bitrates
- instance or plan sizing where each step trades money for capability
- compression and distillation
- storage classes with retrieval-time penalties

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function sizeBox({ states, period = 5, readout = null }) {
  const node = el('div', 'box');
  const b = el('i'); node.appendChild(b);
  return { node, tick(t) {
    const s = states[Math.floor(saw(t, period) * states.length) % states.length];
    b.style.width = (s.w * 100) + '%';
    b.textContent = s.label;
    if (readout) readout(s);
  }};
}
```

Paired CSS:

```css
.box{height:44px;display:flex;align-items:center}
.box i{height:38px;border:1px solid color-mix(in srgb,var(--a) 45%,transparent);border-radius:5px;
       background:color-mix(in srgb,var(--a) 10%,transparent);display:grid;place-items:center;
       font-size:11px;color:#dbe4ee;transition:width .5s cubic-bezier(.4,0,.2,1)}
```

## Knobs

- `states` — `[{ label, w, ...metrics }]` where `w` is width as a fraction of the card. Attach any metrics you like and surface them from `readout(state)`.
- Make `w` proportional to the real quantity. A 4-bit state at half the width of an 8-bit state is a lie the reader can see.
- `period` — 4.5 to 6 seconds so each state holds long enough to read its numbers.

## Making it teach instead of decorate

- Always show the cost. `quality 0.96` next to `4 GB` is the card; `4 GB` alone is marketing.
- Snap between states rather than interpolating continuously — the states are discrete choices, and a smooth slide implies you can sit between them.
- Include the baseline state (the unshrunk one) or the reader has no reference for what was given up.

## Design contract

Dark ground (`#07080a`), one monospace stack, and a single accent per card applied
through `color-mix()` from the `--a` variable — borders around 20%, fills 8–26%, and
only small marks at full strength. The card is always: number badge + title, then the
animation, then live readout lines, then a lowercase caption, then a `?` question.
The caption states the mechanism in plain words; the question points at what a
beginner gets wrong.

Animation runs off one `requestAnimationFrame` clock calling `tick(t)` with seconds.
Build DOM once in the factory and only mutate inside `tick` — creating nodes per
frame is what turns a page of these into a space heater. Drive every style from `t`
rather than an internal counter, so a page left open all afternoon doesn't drift.
Honor `prefers-reduced-motion` by ticking one representative mid-state frame.

## Combining with other cards

Every pattern in this family exposes the same `{ node, tick(t) }` contract, so
several can share one clock in a 3-column grid to make a full poster. When they do,
give each card a slightly different loop period (4–7s, deliberately unequal) — equal
periods make the whole grid pulse in unison and hide the individual ideas.
