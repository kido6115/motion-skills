---
name: anim-draft-verify
description: 'Build a single-file animated HTML card with two rows: a draft row that races ahead filling slots, then a verify row that stamps each slot accepted or rejected. Use this whenever the idea is "do the work optimistically, then check" — speculative decoding, optimistic concurrency control, prefetching, branch prediction, cache-then-validate, drafts sent for review. Reach for it for any animated explainer or infographic about speculation, prediction, rollback or why guessing ahead can be a net win.'
---

# Draft and Verify

A draft row fills fast, then a verification row stamps each slot with a check or
a cross, keeping a prefix and discarding the rest. The motion carries the whole
bargain: the speedup is real, and it is a gamble that sometimes loses work.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- optimistic execution followed by validation — speculative decoding, OCC, prefetch
- branch prediction and misprediction cost
- cache-then-revalidate, or write-ahead then commit
- any "cheap guess checked by an expensive authority" relationship

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function speculative({ n = 4, accepted = 3, period = 5 }) {
  const node = el('div');
  const mk = label => {
    const r = el('div', 'specrow'); r.appendChild(el('span', 'k', label));
    for (let i = 0; i < n; i++) r.appendChild(el('div', 'slot'));
    node.appendChild(r); return r;
  };
  const draft = mk('draft'), target = mk('target');
  return { node, tick(t) {
    const p = saw(t, period);
    const d = clamp(Math.floor(p / .45 * n), 0, n);
    const v = p < .5 ? 0 : clamp(Math.floor((p - .5) / .4 * n), 0, n);
    [...draft.querySelectorAll('.slot')].forEach((s, i) => s.className = 'slot' + (i < d ? ' draft' : ''));
    [...target.querySelectorAll('.slot')].forEach((s, i) => {
      s.className = 'slot' + (i < v ? (i < accepted ? ' ok' : ' no') : '');
      s.textContent = i < v ? (i < accepted ? '\u2713' : '\u2715') : '';
    });
  }};
}
```

Paired CSS:

```css
.specrow{display:flex;align-items:center;gap:7px;font-size:10px;color:var(--dim);margin-bottom:7px}
.specrow .k{width:38px}
.slot{flex:1;height:22px;border:1px solid var(--faint);border-radius:4px;display:grid;
      place-items:center;font-size:11px;transition:.22s}
.slot.draft{background:color-mix(in srgb,var(--blue) 13%,transparent);
            border-color:color-mix(in srgb,var(--blue) 34%,transparent)}
.slot.ok{color:var(--green);border-color:color-mix(in srgb,var(--green) 42%,transparent);
         background:color-mix(in srgb,var(--green) 9%,transparent)}
.slot.no{color:#f0808a;border-color:#5a2b31;background:rgba(240,128,138,.09)}
```

## Knobs

- `accepted` — must be less than `n`. A run where everything is accepted teaches the wrong lesson about why this is a gamble.
- `n` — 4 to 6 slots. The draft phase runs over the first 45% of the loop, verification over the next 40%, leaving a beat to read the result.
- The annotation should carry the accounting: `3 of 4 kept · one pass`.

## Making it teach instead of decorate

- Show at least one rejection. The rejected slot is the reason this technique needs an explanation at all.
- Keep the draft row visually cheaper than the verify row (lighter fill, no marks) — the asymmetry in cost between the small model and the big one is half the idea.
- Don't let both rows fill simultaneously; the sequence is the mechanism.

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
