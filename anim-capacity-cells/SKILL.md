---
name: anim-capacity-cells
description: 'Build a single-file animated HTML card showing a fixed row (or stacked rows) of cells filling up left to right with a live count. Use this whenever the idea is "a bounded space that fills" — context windows, KV cache growth, memory or disk usage, connection pools, rate-limit budgets, sprint capacity, seats sold, storage tiers. Reach for it for any animated explainer, cheat-sheet card, dashboard visual or infographic about occupancy, capacity or accumulation, even when the request is just "make a visual for X".'
---

# Capacity Cells

A fixed number of cells fills left to right on a loop while a live counter
tracks the fill. Stacked rows share one count, so paired structures (keys and
values, primary and replica) stay in lockstep. The motion says: this space is
finite and it is being consumed.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- a hard limit being approached — context window, quota, pool, disk
- something that accumulates one unit per step and never shrinks — a cache
- paired structures that grow together (use two `rows`)
- occupancy where the *count* is the story, not the rate

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function cells({ rows = [{ label: '', n: 14 }], from = 0, period = 6, palette = null, readout = null }) {
  const node = el('div');
  const built = rows.map(r => {
    const line = el('div', 'cells');
    if (r.label) line.appendChild(el('span', 'lbl', r.label));
    for (let i = 0; i < r.n; i++) line.appendChild(el('i', 'cell'));
    node.appendChild(line);
    return { line, n: r.n };
  });
  return { node, tick(t) {
    const max = built[0].n;
    const k = Math.round(from + saw(t, period) * (max - from + .999));
    built.forEach(b => [...b.line.querySelectorAll('.cell')].forEach((c, i) => {
      const on = i < k;
      c.style.background = on ? (palette ? palette[i % palette.length] : 'color-mix(in srgb,var(--a) 26%,transparent)') : 'transparent';
      c.style.borderColor = on ? 'color-mix(in srgb,var(--a) 45%,transparent)' : 'var(--faint)';
    }));
    if (readout) readout(k, max);
  }};
}
```

Paired CSS:

```css
.cells{display:flex;gap:3px;justify-content:center;margin-bottom:5px}
.cells .lbl{width:12px;font-size:10px;color:var(--dim);align-self:center}
.cell{flex:1;max-width:24px;height:26px;border-radius:3px;border:1px solid var(--faint);
      background:transparent;transition:.25s}
```

## Knobs

- `rows` — `[{ label, n }]`. Multiple rows share the fill count on purpose; that shared count is the claim that they grow together.
- `from` — starting fill, so the card is never empty at the loop seam. Set it around a third of `n`.
- `palette` — per-cell colors when cells represent different kinds of content. Omit to use the card accent and let the count carry the meaning.
- `readout(k, max)` — fires every frame; write `${k} / ${max} tokens` or `cached: ${k}||+1 per step`.

## Making it teach instead of decorate

- Decide what happens at full and say it in the annotation. "everything still fits" and "oldest messages drop" are different lessons from the same animation.
- Uniform cells are what let the eye count. Don't label individual cells — if each cell needs a name, use `sequence-chips`.
- 14–16 cells is the readable ceiling on a card at one column.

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
