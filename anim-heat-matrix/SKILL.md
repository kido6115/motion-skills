---
name: anim-heat-matrix
description: 'Build a single-file animated HTML card with a grid of cells whose intensity varies, revealed row by row so structure emerges as it fills. Use this whenever the idea is "a two-dimensional relationship between two sets of things" — attention weights, causal masking, similarity or correlation matrices, confusion matrices, adjacency, availability grids, coverage maps. Reach for it for any animated explainer or infographic about pairwise relationships, and especially when a triangular or blocky pattern in the grid is itself the lesson.'
---

# Heat Matrix

A grid of cells whose intensity encodes a pairwise relationship, revealed row by
row. Revealing progressively rather than all at once lets the structure — a
triangle, a diagonal, a block — assemble in front of the reader, which is a much
stronger teaching move than presenting the finished pattern.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- attention weights and causal masking (the triangle is the lesson)
- similarity, correlation or distance matrices
- confusion matrices where the diagonal is the story
- adjacency, coverage or availability grids

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function matrix({ n = 8, period = 6, causal = true, readout = null }) {
  const node = el('div', 'mtx');
  const cellsArr = [];
  for (let i = 0; i < n; i++) {
    const row = el('div', 'mrow');
    for (let j = 0; j < n; j++) { const c = el('i'); row.appendChild(c); cellsArr.push({ c, i, j }); }
    node.appendChild(row);
  }
  const w = cellsArr.map(({ i, j }) =>
    Math.exp(-Math.abs(i - j) * .6) * (.4 + .6 * Math.abs(Math.sin(i * 1.7 + j * 2.3))));
  return { node, tick(t) {
    const rows = Math.min(n, Math.floor(saw(t, period) * (n + 1)));
    cellsArr.forEach((o, k) => {
      const visible = o.i < rows && (!causal || o.j <= o.i);
      o.c.style.opacity = visible ? (.12 + w[k] * .88) : .05;
    });
    if (readout) readout(rows, n);
  }};
}
```

Paired CSS:

```css
.mtx{display:flex;flex-direction:column;gap:2px;align-items:center}
.mrow{display:flex;gap:2px}
.mrow i{width:13px;height:13px;border-radius:2px;background:var(--a);transition:opacity .2s}
```

## Knobs

- `n` — 8 to 10 per side at card width. Beyond that the cells drop below 10px and the pattern turns to mush.
- `causal: true` masks the upper triangle — the visual signature of "can only see the past". Set `false` for symmetric relationships.
- Swap the weight function `w` for your real data; keep values normalized to 0–1 and let opacity carry them.
- `readout(rows, n)` — report progress, e.g. `row ${rows} / ${n}`.

## Making it teach instead of decorate

- Opacity alone encodes magnitude here. Don't also vary hue per cell — two encodings for one variable makes the grid unreadable.
- Keep the masked cells faintly visible rather than blank, so the reader sees a mask rather than an absence of data.
- Label what the axes are in the annotation. A heat grid with unlabelled axes is decoration.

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
