---
name: anim-range-track
description: 'Build a single-file animated HTML card with one or more markers sliding along a shared rail, each labelled with what it measures. Use this whenever the idea is "two or more numbers on the same axis that people confuse for each other" — latency versus throughput, TTFT versus tokens per second, p50 versus p99, threshold dials, temperature ranges, tolerance bands, budget versus spend. Reach for it for any animated explainer or infographic about tradeoff dials, thresholds or competing metrics.'
---

# Range Track

Markers of different kinds slide along one rail, offset in time so they never
move as a rigid body. Putting the measures on a shared axis is the argument: they
are not the same number, and moving one does not move the other.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- two metrics people conflate — latency and throughput, TTFT and tok/s
- a threshold or dial being tuned within a range
- percentile spread — p50 against p99
- a value drifting inside a tolerance band

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function track({ markers, period = 6 }) {
  const node = el('div');
  const rail = el('div', 'track'); node.appendChild(rail);
  const nodes = markers.map(m => {
    const x = el('div', m.kind === 'dot' ? 'dot' : 'mk'); rail.appendChild(x); return x;
  });
  return { node, tick(t) {
    markers.forEach((m, i) => nodes[i].style.left = (m.at(pingpong(t + i * .8, period)) * 100) + '%');
  }};
}
```

Paired CSS:

```css
.track{position:relative;height:24px;margin:4px 2px}
.track:before{content:"";position:absolute;top:11px;left:0;right:0;height:1px;background:var(--faint)}
.track .mk{position:absolute;top:4px;width:2px;height:15px;background:var(--a);transform:translateX(-50%)}
.track .dot{position:absolute;top:7px;width:9px;height:9px;border-radius:50%;background:var(--a);
            transform:translateX(-50%)}
```

## Knobs

- `markers` — `[{ kind: 'mk' | 'dot', at(p) }]` where `p` oscillates 0→1→0 and the return is a rail position 0–1. `mk` is a tick, `dot` is a puck.
- Offset markers in time (the primitive adds `i * .8` seconds) so the pair doesn't read as one object.
- Keep travel ranges small (`.18 + p * .12`). A marker sweeping the full rail reads as "unstable", not "varies".

## Making it teach instead of decorate

- Label both ends of the rail, or the positions mean nothing.
- If the two markers always move together, you've drawn one metric twice — either they're genuinely independent or this isn't the right pattern.
- Put the human consequence in the annotation: `users judge the first one`.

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
