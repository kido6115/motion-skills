---
name: anim-parallel-lanes
description: 'Build a single-file animated HTML card with several progress lanes advancing at different rates, each finishing with a tick, clearing, and restarting so a freed slot is visibly reused. Use this whenever the idea is "many things in flight at once at different speeds" — continuous batching, worker pools, job queues, concurrent requests, CI runners, staged rollouts, multi-tenant scheduling. Reach for it for any animated explainer or infographic about concurrency, throughput, scheduling or utilization, even from a bare "visualize how this works".'
---

# Parallel Lanes

Three or more lanes advance at deliberately unequal rates. A lane that finishes
ticks, empties, and sits idle for a beat before restarting — that gap is the whole
argument: the slot frees and the next piece of work joins mid-flight.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- concurrent work with independent completion times — batching, worker pools, queues
- utilization: something is always running even though individual jobs come and go
- the difference between static batching (all lanes wait for the slowest) and continuous (each restarts alone)
- staged or overlapping rollouts

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function lanes({ n = 3, speeds = [.5, .31, .72] }) {
  const node = el('div', 'lanes');
  const rows = [];
  for (let i = 0; i < n; i++) {
    const l = el('div', 'lane');
    l.appendChild(el('span', null, 'r' + (i + 1)));
    const rail = el('div', 'rail'); const fill = el('i'); rail.appendChild(fill);
    const tick = el('span', 'tick', '\u2713');
    l.append(rail, tick); node.appendChild(l); rows.push({ fill, tick });
  }
  return { node, tick(t) {
    rows.forEach((r, i) => {
      const p = (t * speeds[i] + i * .37) % 1.35;   // >1 leaves the slot visibly free
      const done = p >= 1;
      r.fill.style.width = (done ? 0 : p * 100) + '%';
      r.tick.style.opacity = done ? 1 : 0;
    });
  }};
}
```

Paired CSS:

```css
.lanes{display:flex;flex-direction:column;gap:9px}
.lane{display:flex;align-items:center;gap:7px;font-size:10px;color:var(--dim)}
.rail{flex:1;height:2px;background:var(--faint);border-radius:2px;overflow:hidden}
.rail i{display:block;height:100%;width:0;background:var(--a);border-radius:2px}
.tick{width:11px;font-size:10px;color:var(--green);opacity:0}
```

## Knobs

- `speeds` — one rate per lane. Keep them mutually irrational-ish (`.5, .31, .72`) so lanes never sync into a single pulse.
- The `% 1.35` in the tick is the idle gap. Shrink toward `1.0` for saturated systems; widen for a system with slack.
- To depict *static* batching instead, drive all lanes from one shared progress value and reset them together — the visual difference is exactly the lesson.

## Making it teach instead of decorate

- If every lane moves at the same speed, the card says "parallel" but not "independent", and the interesting half of the idea is gone.
- Three lanes is usually enough. Five starts to read as a bar chart.
- The tick mark needs to be visible for a real beat — it's the completion event, not decoration.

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
