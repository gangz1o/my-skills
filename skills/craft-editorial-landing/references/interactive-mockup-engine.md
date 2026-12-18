# Interactive DOM Mockup Engine Reference

How to replace blurry MP4/GIF product demos with a **razor-sharp, proportionally scaled HTML/CSS simulated app stage** driven by a `<20 KB` zero-dependency JavaScript playback engine.

---

## 1. Proportional Scaling Trick: `container-type: inline-size` + `cqw` + `em`

**Never use `transform: scale()` to shrink a desktop mockup on smaller screens** — it breaks layout box height, blurs text, and complicates `getBoundingClientRect()` coordinate math.

Instead, make the wrapper an inline container, set a fluid `cqw` font size on `.stage`, and express **every single dimension inside the mockup in `em`**:

```css
.demo-wrap {
  container: hero / inline-size;
}

.stage {
  isolation: isolate;
  font: 400 clamp(10.5px, 1.08cqw, 13.5px) / 1.4 var(--font-mac);
  color: #1d1d1f;
  border-radius: 15px;
  padding: 4.5em 3% 5.6em;
  position: relative;
  overflow: hidden;
  background:
    radial-gradient(60% 70% at 100% 100%, #f4a27c6b, #0000 70%),
    radial-gradient(60% 60% at 0 0, #8db3ec80, #0000 70%),
    linear-gradient(170deg, #dce5f7eb, #ece8f0e0 50%, #f6deceeb);
}

/* Simulated OS Menubar */
.mb {
  position: absolute;
  inset: 0 0 auto;
  height: 2.2em;
  padding: 0 1.2em;
  display: flex;
  align-items: center;
  gap: 1.45em;
  font-size: .96em;
  font-weight: 500;
  background: #ffffff9e;
}

/* Simulated App Window */
.win {
  width: 100%;
  background: #fff;
  border-radius: .85em;
  box-shadow: var(--sh-win);
  position: relative;
  overflow: hidden;
}
```

Result: resizing from `1440px` to `375px` scales every border radius, icon, title bar, padding, and virtual cursor in exact lockstep with crisp native text rendering.

---

## 2. Pure-CSS Sub-View State Machine (`data-v` & `data-k`)

Avoid React re-renders inside the demo loop. Render all sub-views in semantic HTML and flip views via a single `data-v` attribute:

- `data-v="inbox"` → `data-v="read"` → `data-v="compose"` → `data-v="sent"`
- `data-k="reply"` / `data-k="send"` / `data-k="search"` marks interactive DOM targets so the engine can measure their exact `(x, y)` coordinates relative to `.stage`.
- `.tp` marks live typing targets.

On initialization, snapshot initial state into `data-v0`, `data-t0`, `data-c0` so resetting any scene between loops is instant and bug-free:

```js
// Snapshot initial DOM state once on boot
scenes.forEach(scn => {
  scn.querySelectorAll('[data-v]').forEach(el => el.dataset.v0 ??= el.dataset.v);
  scn.querySelectorAll('.tp').forEach(el => el.dataset.t0 ??= el.textContent || '');
  scn.querySelectorAll('.win').forEach(el => el.dataset.c0 ??= el.className);
});
```

---

## 3. Lifecycle & Pause-Aware rAF Clock

Wrap all page interactivity in a single `requestIdleCallback`-deferred initializer with one shared `AbortController`, a timer `Set`, and an `IntersectionObserver` list for leak-free cleanup in React/Next.js `useEffect`:

```js
export function createAutoClock({ el, interval, enabled, onAdvance, onProgress, signal, observe, reducedMotion }) {
  const state = { t: 0, last: performance.now(), hover: false, visible: false };

  el.addEventListener('pointerenter', () => { state.hover = true; }, { signal });
  el.addEventListener('pointerleave', () => { state.hover = false; }, { signal });
  el.addEventListener('focusin', () => { state.hover = true; }, { signal });
  el.addEventListener('focusout', e => {
    if (!el.contains(e.relatedTarget)) state.hover = false;
  }, { signal });

  observe(el, entries => { state.visible = entries[0].isIntersecting; }, { threshold: 0.3 });

  let stopped = false;
  signal.addEventListener('abort', () => { stopped = true; });

  const tick = now => {
    if (stopped) return;
    const dt = Math.min(now - state.last, 100); // Clamp frame spikes after tab switch
    state.last = now;

    if (enabled() && !state.hover && state.visible && !document.hidden && !reducedMotion.matches) {
      state.t += dt;
      if (state.t >= interval) {
        state.t = 0;
        onAdvance();
      }
    }
    onProgress?.(!enabled() || reducedMotion.matches ? 1 : state.t / interval);
    requestAnimationFrame(tick);
  };
  requestAnimationFrame(tick);

  return { reset() { state.t = 0; } };
}
```

---

## 4. Declarative Reel Engine (Bézier Trail + Async Step Runner)

### Scene Script Schema
Express every product workflow as pure data:

```js
const HERO_SCENES = [
  {
    title: 'Reply to Grace',
    voice: 'Reply to Grace at Elm Physio. Tuesday at 10 works.',
    rest: 4, // Static keyframe index for prefers-reduced-motion
    steps: [
      { log: 'Heard “reply to Grace”', t: '0.9 s' },
      { log: 'Opened the email', to: 'row', ax: 0.32, ay: 0.5, click: 1, then: s => s.v('read'), t: '0.6 s' },
      { log: 'Clicked Reply', to: 'reply', ax: 0.32, ay: 0.55, click: 1, then: s => s.v('compose'), t: '0.4 s' },
      { log: 'Typed the reply', to: 'compose', ax: 0.1, ay: 0.5, type: 'Tuesday at 10:00 works for me.', into: 'typed', keep: 1, t: '1.3 s' },
      { log: 'Press Send', to: 'send', ax: 0.3, ay: 0.5, confirm: 'Send', anchor: 'compose', then: s => s.v('sent'), t: '3.0 s' },
      { log: 'Checked it was sent', final: 1, t: '0.3 s' },
    ],
  },
];
```

### Core Engine Primitives

1. **Pause-Aware, Cancellable Wait (`runId` guard)**
   When the user clicks a different tab/scene, increment `state.run++`. Every pending `wait()` immediately rejects with `Error('stop')` so overlapping async loops can never corrupt the DOM.

```js
const wait = (ms, runId) => new Promise((resolve, reject) => {
  let rem = ms;
  let last = performance.now();
  const frame = now => {
    if (runId !== state.run) return reject(new Error('stop'));
    if (!state.paused && state.vis && !document.hidden) rem -= (now - last);
    last = now;
    if (rem <= 0) resolve();
    else requestAnimationFrame(frame);
  };
  requestAnimationFrame(frame);
});
```

2. **Coordinate Mapping (`data-k` element + relative anchor `ax, ay`)**
```js
const pointOn = (stageEl, targetEl, ax = 0.5, ay = 0.5) => {
  const sr = stageEl.getBoundingClientRect();
  const tr = targetEl.getBoundingClientRect();
  return {
    x: tr.left - sr.left + tr.width * ax,
    y: tr.top - sr.top + tr.height * ay,
  };
};
```

3. **Quadratic Bézier 13-Dot SVG Cursor Trail**
When moving from `from` to `to`, compute an organic arced control point and spawn 13 `<circle>` dots with staggered `opacity` fade-in and fade-out:

```js
function drawTrail(svgTrailEl, from, to, scheduleTimeout) {
  svgTrailEl.replaceChildren();
  // Control point bowed perpendicular/upward for natural cursor arc
  const cx = (from.x + to.x) / 2 + (to.y - from.y) * 0.18;
  const cy = (from.y + to.y) / 2 - 0.18 * Math.abs(to.x - from.x);

  for (let i = 1; i < 14; i++) {
    const t = i / 14;
    const inv = 1 - t;
    const x = inv * inv * from.x + 2 * inv * t * cx + t * t * to.x;
    const y = inv * inv * from.y + 2 * inv * t * cy + t * t * to.y;

    const dot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
    dot.setAttribute('cx', x.toFixed(1));
    dot.setAttribute('cy', y.toFixed(1));
    dot.setAttribute('r', (1.3 + 1.6 * t).toFixed(2));
    dot.style.opacity = '0';
    dot.style.transition = `opacity .25s ease ${(0.7 * t).toFixed(2)}s`;
    svgTrailEl.appendChild(dot);

    requestAnimationFrame(() => { dot.style.opacity = String(0.25 + 0.55 * t); });
    scheduleTimeout(() => {
      dot.style.transition = 'opacity .5s ease';
      dot.style.opacity = '0';
    }, 1100 + 500 * t);
  }
}
```

4. **Virtual Cursor CSS & Click Ripple Retrigger**
```css
.ff-drop {
  z-index: 8;
  width: 2.6em;
  height: 2.6em;
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
  transform: translate(var(--x, -100px), var(--y, -100px));
  transition: transform .95s cubic-bezier(.55, .05, .25, 1);
  filter: drop-shadow(0 .35em .55em #e34a1c52);
}
```
```js
function triggerPing(pingEl, pos) {
  pingEl.style.left = `${pos.x}px`;
  pingEl.style.top = `${pos.y}px`;
  pingEl.classList.remove('go');
  void pingEl.offsetWidth; // Force reflow to restart CSS keyframe cleanly
  pingEl.classList.add('go');
}
```

5. **Collision-Aware Confirmation Popover & SVG 3-2-1 Countdown Ring (`.cd`)**
When a sensitive step specifies `confirm: 'Send'`, measure target bounds vs `.win` bounds:
- If the target button is narrow (`< 30%` of stage width) and there is room to its right (`target.right + 14 + popW < win.right - 6`), dock the popover horizontally to the right of the button.
- Otherwise, clamp it horizontally above the `anchor` element (e.g., compose box) with `8px` stage edge padding.

Pair the popover with a smooth SVG radial countdown ring (`stroke-dasharray: 100`, rotated `-90deg`):
```css
.cd { flex: none; width: 2.3em; height: 2.3em; position: relative; }
.cd svg { width: 100%; height: 100%; transform: rotate(-90deg); }
.cd circle { fill: none; stroke-width: 3px; }
.cd .trk { stroke: #f7e7c2; }
.cd .bar { stroke: var(--hold); stroke-linecap: round; stroke-dasharray: 100; stroke-dashoffset: 0; }
.cd b { font: 600 .95em/1 var(--font-mono); position: absolute; inset: 0; display: grid; place-items: center; }
```
```js
async function runCountdown(popoverEl, runId, waitFn) {
  const bar = popoverEl.querySelector('.cd .bar');
  const num = popoverEl.querySelector('.cd-n');
  for (let sec = 3; sec >= 1; sec--) {
    num.textContent = String(sec);
    bar.style.transition = 'none';
    bar.style.strokeDashoffset = String(100 - (sec / 3) * 100);
    requestAnimationFrame(() => {
      bar.style.transition = 'stroke-dashoffset 1s linear';
      bar.style.strokeDashoffset = String(100 - ((sec - 1) / 3) * 100);
    });
    await waitFn(1000, runId);
  }
}
```

6. **Hand-Drawn SVG Callout Circle + Arrow via Ramanujan's Ellipse Perimeter Formula (`.ff-ink`)**
For "Guide / Explain" product modes, dynamically circle any target UI control and draw a curved pointer arrow from a floating tooltip — without hardcoding coordinates or SVG lengths:
```js
function drawCalloutAnnotation(stageEl, inkSvgEl, labelEl, targetEl, knobEl) {
  const sr = stageEl.getBoundingClientRect();
  const tr = targetEl.getBoundingClientRect();
  const cx = tr.left - sr.left + tr.width / 2;
  const cy = tr.top - sr.top + tr.height / 2;
  const rx = tr.width / 2 + Math.max(9, 0.016 * sr.width);
  const ry = Math.max(0.4 * tr.height, 12);

  inkSvgEl.setAttribute('viewBox', `0 0 ${sr.width.toFixed(0)} ${sr.height.toFixed(0)}`);
  const ellipse = inkSvgEl.querySelector('ellipse');
  ellipse.setAttribute('cx', cx.toFixed(1));
  ellipse.setAttribute('cy', cy.toFixed(1));
  ellipse.setAttribute('rx', rx.toFixed(1));
  ellipse.setAttribute('ry', ry.toFixed(1));

  // Ramanujan's ellipse perimeter approximation sets exact stroke-dasharray length
  const perimeter = Math.PI * (3 * (rx + ry) - Math.sqrt((3 * rx + ry) * (rx + 3 * ry)));
  inkSvgEl.style.setProperty('--len', perimeter.toFixed(0));

  // Draw quadratic Bézier arrow from label up to the circled control
  const kr = knobEl.getBoundingClientRect();
  const tipX = kr.left - sr.left + kr.width / 2 - 3;
  const tipY = cy + Math.min(ry, kr.height) - 1;
  const startX = parseFloat(labelEl.style.left) + 10;
  const startY = parseFloat(labelEl.style.top) - 3;
  inkSvgEl.querySelector('path').setAttribute(
    'd',
    `M${startX.toFixed(1)} ${startY.toFixed(1)} Q ${(startX - 8).toFixed(1)} ${((startY + tipY) / 2).toFixed(1)} ${tipX.toFixed(1)} ${tipY.toFixed(1)} ` +
    `M${(tipX - 5).toFixed(1)} ${(tipY + 6).toFixed(1)} L${tipX.toFixed(1)} ${tipY.toFixed(1)} L${(tipX + 5).toFixed(1)} ${(tipY + 6).toFixed(1)}`
  );
  inkSvgEl.classList.add('on');
}
```
```css
.ff-ink ellipse, .ff-ink path { fill: none; stroke: var(--accent); stroke-width: 2.5px; stroke-linecap: round; stroke-linejoin: round; }
.ff-ink.on ellipse { stroke-dasharray: var(--len, 400); stroke-dashoffset: var(--len, 400); animation: draw .6s var(--ease-out) forwards; }
```

7. **Static Reduced-Motion Fallback (`renderRest`)**
If `window.matchMedia('(prefers-reduced-motion: reduce)').matches` is true, do **not** run the async timer loop. Instead, synchronously apply steps `0..scene.rest`, teleport the virtual cursor (`transition: none`) to the last `to` target, and render any confirmation badge or SVG callout in its crisp resting state.
