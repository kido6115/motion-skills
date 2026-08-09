---
name: anim-ratio-meters
description: 'Build a single-file animated HTML card with two or more horizontal meters filling to different lengths, so the ratio between them is the message. Use this whenever the idea is "these two quantities are not equal and the gap matters" — input versus output token cost, read/write ratios, budget burn, storage versus egress, time split across phases, conversion funnels, revenue mix. Reach for it for any animated explainer, cheat-sheet card or infographic about proportion, imbalance or where the money actually goes.'
---

# Ratio Meters

Two or more meters fill to lengths set by their real proportions. The card works
because the eye compares lengths far faster than it compares numbers — the ratio
registers before the labels are read.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- asymmetric pricing or cost — output tokens against input tokens, egress against storage
- read/write, hit/miss, or send/receive imbalance
- where time actually goes across phases of a process
- budget burn against budget remaining

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function meters({ rows, period = 4.5 }) {
  const node = el('div', 'meters');
  const built = rows.map(r => {
    const m = el('div', 'meter');
    const top = el('div', 'top');
    top.append(el('span', null, r.label), el('span', null, r.value));
    const bar = el('div', 'bar'); const fill = el('i');
    fill.style.background = r.color; bar.appendChild(fill);
    m.append(top, bar); node.appendChild(m); return fill;
  });
  return { node, tick(t) {
    const p = ease(Math.min(1, saw(t, period) * 1.6));
    rows.forEach((r, i) => built[i].style.width = (p * r.frac * 100) + '%');
  }};
}
```

Paired CSS:

```css
.meters{display:flex;flex-direction:column;gap:11px}
.meter{font-size:10px;color:var(--dim)}
.meter .top{display:flex;justify-content:space-between;margin-bottom:4px}
.meter .bar{height:3px;background:var(--faint);border-radius:2px;overflow:hidden}
.meter .bar i{display:block;height:100%;width:0;border-radius:2px;transition:width .1s linear}
```

## Knobs

- `rows` — `[{ label, value, frac, color }]`. Set the dominant row's `frac` to `1` and scale the others against it.
- `color` — differentiate direction or sentiment (cost red, credit green). Use it sparingly; two colors is plenty.
- `value` — the exact figure, right-aligned. The meter gives the ratio, the text gives the precision.

## Making it teach instead of decorate

- `frac` must be the true ratio. A 5x difference drawn as 2x is the one mistake that makes this card actively misleading.
- Two or three rows. Four or more and it becomes a bar chart, which wants axes and a different card.
- The annotation should name the actionable consequence (`shorter answers, smaller bill`), not restate the ratio.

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
