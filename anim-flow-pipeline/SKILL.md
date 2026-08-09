---
name: anim-flow-pipeline
description: 'Build a single-file animated HTML card showing named stages in a row with a packet travelling between them, lighting each stage as it arrives. Use this whenever the idea is "something moves through a fixed sequence of components" — a request path, ETL, CI/CD stages, message queues, network hops, an order fulfilment flow, an agent loop laid out linearly. Reach for it for any animated explainer, architecture card or infographic that traces a journey through a system, even when the request is just "diagram how this works".'
---

# Flow Pipeline

Named stages sit in a row; a packet travels the rail and each stage lights as it
arrives. Unlike a static architecture diagram, this shows *where the thing is right
now* — which is what makes a reader think about what happens at each hop.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- a request or record traversing components — gateway, service, cache, database
- build and deploy stages, ETL steps, message queue hops
- a linear agent or approval loop
- network paths where latency accumulates per hop

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function pipeline({ nodes, period = 5, cumulative = true }) {
  const node = el('div', 'pipe');
  const stops = nodes.map((label, i) => {
    if (i) node.appendChild(el('span', 'link'));
    const b = el('div', 'stop', label); node.appendChild(b); return b;
  });
  const pkt = el('i', 'pkt'); node.appendChild(pkt);
  return { node, tick(t) {
    const p = saw(t, period);
    const k = Math.min(nodes.length - 1, Math.floor(p * nodes.length));
    stops.forEach((b, i) => b.classList.toggle('on', cumulative ? i <= k : i === k));
    pkt.style.left = (4 + p * 92) + '%';
  }};
}
```

Paired CSS:

```css
.pipe{position:relative;display:flex;align-items:center;padding-top:8px}
.pipe .stop{flex:1;height:26px;display:grid;place-items:center;font-size:9.5px;color:var(--dim);
            border:1px solid var(--faint);border-radius:5px;transition:.25s}
.pipe .stop.on{color:#dbe4ee;border-color:color-mix(in srgb,var(--a) 45%,transparent);
               background:color-mix(in srgb,var(--a) 8%,transparent)}
.pipe .link{width:12px;height:1px;background:var(--faint);flex:0 0 12px}
.pipe .pkt{position:absolute;top:0;width:6px;height:6px;border-radius:50%;background:var(--a);
           transform:translateX(-50%)}
```

## Knobs

- `nodes` — 3 to 5 short labels. Longer names shrink the boxes; abbreviate rather than wrap.
- `period` — 4 to 6 seconds. One hop per `period / nodes.length` should be slow enough to follow.
- To depict a bottleneck, make the packet linger: warp `p` before computing position, e.g. `p < .6 ? p * .5 : ...`.

## Making it teach instead of decorate

- A packet that moves at constant speed says every hop costs the same. If the point is that one stage dominates, the packet has to slow there.
- Light stages cumulatively (everything behind the packet stays on) to show progress, or light only the current stage to show handoff — pick one and mean it.
- If the stages are actually concurrent, use `parallel-lanes` instead.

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
