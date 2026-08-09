---
name: anim-distribution-histogram
description: 'Build a single-file animated HTML card showing a probability distribution that either reshapes (flattening and sharpening) or gets truncated to a highlighted subset, with a live parameter readout. Use this whenever the idea is "a distribution and what you do to it" — temperature, top-p / nucleus sampling, top-k, softmax, confidence, long-tail effects, thresholds on a ranked list, cutoffs in search results. Reach for it for any animated explainer, teaching card or infographic about sampling, randomness, ranking or selection cutoffs.'
---

# Distribution Histogram

A decaying probability distribution that either reshapes under a temperature
sweep or keeps a highlighted prefix under a top-p or top-k cutoff, with the
parameter shown live. Because all three modes share one base distribution, cards
built from this primitive stay directly comparable side by side — which is the
reason to put them next to each other at all.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- reshaping a distribution — temperature, sharpening, smoothing, calibration
- cutting a distribution off — top-p, top-k, thresholds, quorum, pagination cutoffs
- long-tail arguments: how much mass lives in the head
- any ranked list where the question is "how many do you keep?"

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function histogram({ n = 12, mode = 'temp', range = [.3, 1.05], period = 7, readout = null }) {
  const node = el('div', 'hist');
  for (let i = 0; i < n; i++) node.appendChild(el('i'));
  const base = Array.from({ length: n }, (_, i) => Math.exp(-i * .52) * (1 + Math.sin(i * 2.1) * .12));
  const bars = [...node.children];
  return { node, tick(t) {
    const v = range[0] + pingpong(t, period) * (range[1] - range[0]);
    const T = mode === 'temp' ? Math.max(.05, v) : .8;
    let p = base.map(w => Math.pow(w, 1 / T));
    const sum = p.reduce((a, b) => a + b, 0); p = p.map(x => x / sum);
    const top = Math.max(...p);
    let keep = n, cum = 0;
    if (mode === 'topp') { keep = 0; for (const x of p) { cum += x; keep++; if (cum >= v) break; } }
    if (mode === 'topk') keep = Math.round(v);
    bars.forEach((b, i) => {
      b.style.height = Math.max(2, (p[i] / top) * 100) + '%';
      b.classList.toggle('off', i >= keep);
    });
    if (readout) readout(v, keep);
  }};
}
```

Paired CSS:

```css
.hist{display:flex;align-items:flex-end;gap:3px;height:66px;padding:0 4px}
.hist i{flex:1;border-radius:2px 2px 0 0;min-height:1px;
        background:color-mix(in srgb,var(--a) 58%,transparent)}
.hist i.off{background:transparent;border:1px solid var(--faint);border-bottom:none}
```

## Knobs

- `mode: 'temp'` — reshapes everything; `range` is the temperature sweep, e.g. `[.3, 1.05]`. Readout: `T = ${v.toFixed(2)}`.
- `mode: 'topp'` — highlights the smallest prefix whose cumulative mass reaches `v`; `readout(v, keep)` gives both the threshold and the surviving count.
- `mode: 'topk'` — highlights the first `round(v)` bars; use an integer `range` like `[3, 7]`.
- `n` — 10 to 14 bars. Fewer loses the tail, which is where the argument lives.

## Making it teach instead of decorate

- Keep the same base distribution across a set of these cards. Different curves make the comparison between top-p and top-k illegible, and that comparison is usually the point.
- Excluded bars should stay visible as outlines, not vanish — "still there, just unreachable" is a different and more accurate claim than "deleted".
- Name the edge case in the annotation (`0 = always the top token`); the sweep never reaches it, so the text has to.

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
