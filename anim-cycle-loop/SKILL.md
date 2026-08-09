---
name: anim-cycle-loop
description: 'Build a single-file animated HTML card with steps arranged around a ring and a sweeping hand highlighting each in turn. Use this whenever the idea is "a process that repeats without an endpoint" — agent loops, OODA, plan-do-check-act, event loops, retry cycles, sprint ceremonies, feedback loops, refresh cycles. Reach for it for any animated explainer, teaching card or infographic about an iterative or self-returning process, and prefer it over a left-to-right diagram whenever the last step feeds the first.'
---

# Cycle Loop

Steps sit around a ring while a hand sweeps and highlights each in turn. The
closed shape is the claim: there is no final step, and whatever the last step
produces becomes the next step's input.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- iterative processes with no terminal state — agent loops, OODA, PDCA, event loops
- feedback and control loops where output feeds back to input
- retry and backoff cycles
- recurring rituals — sprints, review cadences, refresh intervals

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function cycle({ steps, period = 7 }) {
  const node = el('div', 'cyc');
  node.appendChild(el('div', 'ring'));
  const dots = steps.map((s, i) => {
    const d = el('div', 'step', s);
    const a = (i / steps.length) * Math.PI * 2 - Math.PI / 2;
    d.style.left = (50 + Math.cos(a) * 42) + '%';
    d.style.top  = (50 + Math.sin(a) * 42) + '%';
    node.appendChild(d); return d;
  });
  const hand = el('div', 'hand'); node.appendChild(hand);
  return { node, tick(t) {
    const p = saw(t, period);
    hand.style.transform = `translate(-50%,0) rotate(${180 + p * 360}deg)`;
    const k = Math.floor(p * steps.length) % steps.length;
    dots.forEach((d, i) => d.classList.toggle('on', i === k));
  }};
}
```

Paired CSS:

```css
.cyc{position:relative;height:118px;width:100%}
.ring{position:absolute;left:50%;top:50%;width:88px;height:88px;margin:-44px 0 0 -44px;
      border:1px solid var(--faint);border-radius:50%}
.step{position:absolute;transform:translate(-50%,-50%);font-size:9.5px;color:var(--dim);
      padding:2px 6px;border:1px solid var(--faint);border-radius:4px;background:var(--card);
      transition:.25s;white-space:nowrap}
.step.on{color:#dbe4ee;border-color:color-mix(in srgb,var(--a) 45%,transparent);
         background:color-mix(in srgb,var(--a) 8%,transparent)}
.hand{position:absolute;left:50%;top:50%;width:1.5px;height:38px;transform-origin:50% 0;
      background:linear-gradient(var(--a),transparent)}
```

## Knobs

- `steps` — 3 to 5 short labels. Six starts to crowd the ring at card width.
- `period` — 6 to 8 seconds; a fast sweep reads as frantic rather than steady.
- Adjust the `42` radius percentage if labels collide; shorten labels first.

## Making it teach instead of decorate

- Use this only when the process genuinely returns. If there's a terminal state, a ring hides the most important fact about it — use `flow-pipeline`.
- Highlight one step at a time. A ring where everything is lit says "these exist", not "this is the order".
- Put the exit condition in the annotation if there is one; the ring can't show it.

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
