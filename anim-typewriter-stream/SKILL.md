---
name: anim-typewriter-stream
description: 'Build a single-file animated HTML card where characters appear one at a time in boxed cells behind a blinking caret. Use this whenever the idea is "output arrives incrementally instead of all at once" — token streaming, server-sent events, progressive rendering, CI logs tailing, time-to-first-byte, perceived latency. Reach for it for any animated explainer, teaching card or infographic about streaming, incremental delivery or why the first unit of output matters more than the rest.'
---

# Typewriter Stream

One boxed cell per character, revealed left to right behind a caret, looping.
The motion says: the answer is not delivered, it is produced — and the reader
feels the wait before the first character in a way no static diagram conveys.

The output is one self-contained `.html` file — inline CSS and JS, no CDN, no web
fonts, no `localStorage`. It renders as an artifact, as a local file, and as a clean
screen-recording source.

## When this is the right shape

Match the *shape* of the idea, not its subject. This one fits when:

- incremental delivery — token streaming, SSE, chunked transfer, progressive rendering
- time-to-first-anything versus sustained throughput
- perceived versus actual speed
- a log or transcript filling in real time

If the idea doesn't bend into that shape, pick a different pattern rather than
forcing it — a mismatched animation actively teaches the wrong thing.

## Use it

1. Copy `assets/demo.html`. It is a complete, running single-card example.
2. Rewrite the config in the `build` call, plus the title, caption and question.
3. Save into the outputs directory and present the file. Tell the user it loops,
   so a screenshot won't show what it does.

## The primitive

```js
function typewriter({ text, period = 4.5 }) {
  const node = el('div', 'type');
  [...text].forEach(ch => node.appendChild(el('b', null, ch)));
  const caret = el('span', 'caret'); node.appendChild(caret);
  return { node, tick(t) {
    const k = Math.floor(saw(t, period) * (text.length + 2));
    const boxes = [...node.querySelectorAll('b')];
    boxes.forEach((b, i) => b.classList.toggle('on', i < k));
    caret.style.opacity = k <= text.length ? 1 : 0;
    const last = boxes[Math.min(k, text.length) - 1];
    if (last) node.insertBefore(caret, last.nextSibling);
  }};
}
```

Paired CSS:

```css
.type{display:flex;gap:4px;justify-content:center;align-items:center}
.type b{width:23px;height:27px;display:grid;place-items:center;font-size:11px;font-weight:500;
        border:1px solid var(--faint);border-radius:4px;color:transparent;transition:.16s}
.type b.on{color:#dbe4ee;border-color:color-mix(in srgb,var(--a) 42%,transparent);
           background:color-mix(in srgb,var(--a) 8%,transparent)}
.caret{width:1.5px;height:17px;background:var(--a);animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
```

## Knobs

- `text` — up to about 10 characters. Longer strings shrink the cells below reading size; use the concept's own name.
- `period` — 4 to 5 seconds for a ~9 character string, so each character lands around 400ms.
- Pair it with a split annotation (`TTFT 180ms||then 60 tok/s`) to name the two numbers users actually feel.

## Making it teach instead of decorate

- Give the caret a real pause at the start of each loop if the point is time-to-first-token — instant typing depicts throughput, not latency.
- Don't stream a full sentence. The card is a demonstration of the mechanism, not a message.
- If the thing genuinely arrives all at once, this pattern misrepresents it.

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
