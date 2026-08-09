---
name: anim-sequence-chips
description: 'Build a single-file animated HTML card that reveals a short sequence of labelled chips one at a time, with an optional second row of IDs or values underneath. Use this whenever an idea is "a thing gets split into discrete ordered pieces" — tokenization, a request passing through stages, steps of a proof, parsing, a checklist executing, an assembly line. Reach for it any time someone wants an animated explainer, cheat-sheet card, infographic or teaching visual for something that happens in a short ordered series, even if they only say "animate this" or "make a visual for X".'
---

# Sequence Chips

Reveals 3–5 labelled chips left to right on a loop, each with an optional
sub-label. The motion says: this is not one thing, it is several discrete things,
and their order matters.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- one input becomes several discrete units — tokenization, chunking, parsing, sharding
- a short ordered pipeline where each stage has a name — extract, transform, load
- a mapping from human-readable labels to machine values (the `subs` row)
- any "it's N pieces, not one" correction of a common misconception

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function chips({ items, subs = null, period = 4.5 }) {
  const node = el('div');
  const row = el('div', 'chips');
  items.forEach(x => row.appendChild(el('div', 'chip', x)));
  node.appendChild(row);
  let sub = null;
  if (subs) {
    sub = el('div', 'chips'); sub.style.marginTop = '6px';
    subs.forEach(x => sub.appendChild(el('div', 'chip sub', x)));
    node.appendChild(sub);
  }
  return { node, tick(t) {
    const n = Math.floor(saw(t, period) * (items.length + 1.2));
    [...row.children].forEach((c, i) => c.classList.toggle('on', i < n));
    if (sub) [...sub.children].forEach((c, i) => c.style.opacity = i < n ? 1 : .18);
  }};
}
```

Paired CSS:

```css
.chips{display:flex;justify-content:center;gap:9px}
.chip{min-width:56px;padding:5px 9px;text-align:center;font-size:11px;border-radius:5px;
      border:1px solid var(--faint);color:var(--dim);transition:.28s}
.chip.on{border-color:color-mix(in srgb,var(--a) 45%,transparent);color:#dbe4ee;
         background:color-mix(in srgb,var(--a) 7%,transparent)}
.chip.sub{font-size:10px;padding:3px 9px}
```

## Knobs

- `items` — 3 to 5 chips. More and they get too narrow to read; use `cells` instead if you need many.
- `subs` — optional second row that fades in with its parent chip. Good for IDs, costs, types, byte sizes. Omit for a cleaner card.
- `period` — 4 to 5.5 seconds. Slower than that and the reveal feels stalled.

## Making it teach instead of decorate

- The chips should be *unequal* in a visible way — "st / raw / berry" teaches that splits don't respect word boundaries. Three chips reading "one / two / three" teach nothing.
- Put the surprising fact in the annotation: `3 tokens, not 10 letters`. The reveal is evidence; the annotation is the claim.
- If the pieces are actually simultaneous rather than ordered, this pattern lies. Use `ratio-meters` or `capacity-cells`.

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
