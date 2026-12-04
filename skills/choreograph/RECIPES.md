# Choreography Recipes

Copy-ready patterns for the relationships in [SKILL.md](SKILL.md). The values are starting points, so tune them on a recording. The code uses CSS and the Web Animations API (`element.animate()`), so it runs in any stack; in a component framework, run it on the elements your components render.

## Overlap: CSS stagger with a delay variable

For one-shot entrances (a hero, a personal site intro). Each element carries its own delay in a custom property, so you don't need one class per item. The gaps shrink as the group goes on (120ms, then 80ms), so it reads as a wave, not a metronome.

```html
<div class="stagger">
  <h1 style="--delay: 0ms">Title</h1>
  <p style="--delay: 0ms">First paragraph, same beat as the title</p>
  <p style="--delay: 120ms">Supporting paragraph</p>
  <div style="--delay: 200ms">CTAs</div>
</div>
```

```css
.stagger > * {
  animation: enter 0.6s ease both;
  animation-delay: var(--delay, 0ms);
}

@keyframes enter {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .stagger > * {
    animation-name: fade;
    animation-delay: 0ms;
  }
  @keyframes fade {
    from { opacity: 0; }
  }
}
```

- `both` is required. `backwards` applies the first keyframe during the delay, so later items don't flash their final state before they animate. `forwards` keeps the end state.
- Omitting `to` makes the keyframe animate to the element's own styles.
- Changing a custom property on a parent recalculates styles for every descendant. That's fine for a one-shot entrance, but don't drive per-frame values (a drag) through an inherited variable on a large tree.

## Overlap: a non-uniform stagger in JS

Compute the delays, then hand them to `element.animate()`. Each role gets its own keyframes and timing.

```html
<section class="intro">
  <span data-role="decoration">New</span>
  <h1 data-role="lead">Title</h1>
  <p data-role="support">Subtitle</p>
  <div data-role="support">CTAs</div>
</section>
```

```js
const EASE = "cubic-bezier(0.23, 1, 0.32, 1)";
const easeOut = (t) => 1 - (1 - t) * (1 - t);

// Delays in ms. `from` is the index the wave starts at: 0, the centre, or the item the user touched.
// Easing the delays (ease-out) makes the gaps shrink as the group goes on: a wave, not a metronome.
function staggerDelays(count, step, from = 0, ease = easeOut) {
  const reach = Math.max(from, count - 1 - from); // furthest distance from the origin
  return Array.from({ length: count }, (_, i) =>
    reach === 0 ? 0 : ease(Math.abs(i - from) / reach) * step * reach,
  );
}

const roles = {
  lead: {
    keyframes: [{ opacity: 0, transform: "translateY(12px)" }, { opacity: 1, transform: "none" }],
    timing: { duration: 500, easing: EASE },
  },
  support: {
    keyframes: [{ opacity: 0, transform: "translateY(6px)" }, { opacity: 1, transform: "none" }],
    timing: { duration: 400, easing: EASE },
  },
  decoration: {
    keyframes: [{ opacity: 0 }, { opacity: 1 }],
    timing: { duration: 300, easing: "ease-out" },
  },
};

function enter(group) {
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  const items = [...group.querySelectorAll("[data-role]")];
  const delays = staggerDelays(Math.min(items.length, 5), 60);

  items.forEach((el, i) => {
    const { keyframes, timing } = roles[el.dataset.role];
    el.animate(reduce ? roles.decoration.keyframes : keyframes, {
      ...timing,
      delay: reduce ? 0 : delays[Math.min(i, delays.length - 1)],
      fill: "backwards", // show the first keyframe during the delay, no flash of the end state
    });
  });
}

enter(document.querySelector(".intro"));
```

- Each role gets its own keyframes (distance, duration). The stagger only sets *when* each one starts.
- `staggerDelays(count, 50, (count - 1) / 2)` radiates out from the middle. Pass the index of the item the user interacted with to radiate from that item.
- A linear `ease` (`(t) => t`) gives equal gaps, which is the metronome. Keep an ease-out on the delays.
- For long lists, items beyond the first 5 reuse the 5th delay (that's what `Math.min(i, delays.length - 1)` does), so the group never takes longer than ~300ms.
- Run `enter()` before the group is first painted, or keep the group hidden until it runs; otherwise the items flash at their final state and then animate in.

## Together: remove the exiting element from the flow

Siblings close the gap *while* the removed item fades, not after. Two small helpers carry through the rest of these recipes:

```js
// Stop an element's running animations where they are, instead of snapping back to base styles
function stopInPlace(el) {
  for (const a of el.getAnimations()) {
    a.commitStyles();
    a.cancel();
  }
}

// Take an element out of flow at the spot it occupies now.
// Its offset parent needs `position: relative`.
function takeOutOfFlow(el) {
  const { offsetTop, offsetLeft, offsetWidth, offsetHeight } = el;
  Object.assign(el.style, {
    position: "absolute",
    top: `${offsetTop}px`,
    left: `${offsetLeft}px`,
    width: `${offsetWidth}px`,
    height: `${offsetHeight}px`,
    margin: "0",
    boxSizing: "border-box",
    pointerEvents: "none",
  });
}
```

```js
const T = { duration: 200, easing: "cubic-bezier(0.23, 1, 0.32, 1)" };

async function removeChip(chip) {
  const siblings = [...chip.parentElement.children].filter(
    (el) => el !== chip && !("leaving" in el.dataset),
  );

  // First: where the siblings are on screen now, mid-animation included
  const first = new Map(siblings.map((el) => [el, el.getBoundingClientRect()]));

  stopInPlace(chip);
  chip.dataset.leaving = "";
  takeOutOfFlow(chip);

  // Last, Invert, Play: each sibling starts where it was and slides into its new slot
  for (const el of siblings) {
    el.getAnimations().forEach((a) => a.cancel()); // a newer removal replaces the older slide
    const last = el.getBoundingClientRect();
    const dx = first.get(el).left - last.left;
    const dy = first.get(el).top - last.top;
    if (dx || dy) {
      el.animate([{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }], T);
    }
  }

  // The chip fades while the gap closes, and leaves the DOM only once its exit is done
  await chip.animate([{ opacity: 0, transform: "scale(0.95)" }], { ...T, fill: "forwards" }).finished;
  chip.remove();
}
```

- The single-keyframe exit starts from whatever the chip shows right now, which `stopInPlace` has just written to its inline style.
- Leaving chips are marked with `data-leaving` and skipped, so a fast second removal doesn't try to FLIP an element that's already fading out of flow.
- If your stack removes the node as soon as the data changes, the animation layer has to provide exit tracking: keep the node mounted until its exit's `.finished` resolves, and let you take it out of flow at exit start.

## Together: crossfade views in a resizing container

The container's height and the content swap are one object: same duration, same easing family.

```css
.panel {
  position: relative;
  overflow: hidden;
  box-sizing: border-box;
}
```

```js
const HEIGHT = { duration: 270, easing: "cubic-bezier(0.25, 1, 0.5, 1)" };
const MIN_FADE = 150;
const MAX_FADE = 270;

function swapView(panel, next) {
  const current = panel.querySelector(":scope > [data-view]:not([data-leaving])");

  // First: the height the user sees now, mid-animation included
  const from = panel.getBoundingClientRect().height;
  panel.getAnimations().forEach((a) => a.cancel());

  // Rapid switching: the previous leaver goes now, never two at once
  panel.querySelectorAll(":scope > [data-leaving]").forEach((el) => el.remove());

  stopInPlace(current);
  current.dataset.leaving = "";
  takeOutOfFlow(current);
  panel.append(next);

  // Last: the height the new view needs
  const to = panel.getBoundingClientRect().height;

  // The fade scales with how far the container moves: Δheight / 500 in seconds, clamped to 150–270ms
  const fade = Math.min(Math.max(Math.abs(to - from) * 2, MIN_FADE), MAX_FADE);
  const content = { duration: fade, easing: "ease-out" };

  panel.animate([{ height: `${from}px` }, { height: `${to}px` }], HEIGHT);
  next.animate([{ opacity: 0, transform: "scale(0.96)" }, { opacity: 1, transform: "none" }], content);
  current
    .animate([{ opacity: 0, transform: "scale(0.96)" }], { ...content, fill: "forwards" })
    .finished.then(() => current.remove(), () => {});
}
```

- The height uses a strong `ease-out`, and the content uses a lighter curve from the same family, so the swap stays visible without falling out of sync.
- Each view needs a stable identity (`data-view` here, and the incoming `next` must carry it too, or the next swap won't find it). When an exit doesn't play, first check that the old view was actually kept and marked as leaving instead of being replaced in place.
- If the content changes size on its own (not through a swap), a `ResizeObserver` on an inner wrapper reports the new height; animate the panel from the last observed height to the new one in the observer callback, which runs before paint, so there's no frame at the new size first.
- If the container is part of a larger component (a drawer), bring that component's own open duration in line with this one so the whole thing feels like one entity.

## Direction-aware steps

The direction comes from the action that triggers the exit, and it's read at the moment the exit starts.

```css
.steps {
  position: relative;
  overflow: hidden;
}
```

```js
// Stands in for a 0.5s spring with no bounce; use a real spring if your animation layer has one
const STEP = { duration: 500, easing: "cubic-bezier(0.23, 1, 0.32, 1)" };

// direction: 1 = Continue, -1 = Back. `next` carries `data-step` so the following call finds it.
function goTo(viewport, next, direction) {
  const current = viewport.querySelector(":scope > [data-step]:not([data-leaving])");
  viewport.querySelectorAll(":scope > [data-leaving]").forEach((el) => el.remove());

  stopInPlace(current);
  current.dataset.leaving = "";
  takeOutOfFlow(current);
  viewport.append(next);

  next.animate(
    [{ transform: `translateX(${110 * direction}%)`, opacity: 0 }, { transform: "none", opacity: 1 }],
    STEP,
  );
  current
    .animate([{ transform: `translateX(${-110 * direction}%)`, opacity: 0 }], { ...STEP, fill: "forwards" })
    .finished.then(() => current.remove(), () => {});
}
```

Because the exit is started inside the same call that knows the new direction, the leaving step always goes the right way. If an animation layer runs exits for you, make sure it hands the leaving element the *current* direction at exit time; otherwise it uses the direction it had when it entered. Back / Continue below the viewport follow the height change: animate the viewport's height as in the crossfade recipe, or FLIP the buttons.

For small containers or similar views, swap the 110% slide for a crossfade with an 8px shift and a light blur. The eyes barely move and the change still reads.

## Sequence: one draw after another

```css
.square {
  animation: draw 0.6s cubic-bezier(0.645, 0.045, 0.355, 1) forwards;
}

.checkmark {
  animation: draw 0.4s cubic-bezier(0.645, 0.045, 0.355, 1) forwards;
  animation-delay: 0.5s; /* just before the square's 0.6s ends */
}

@keyframes draw {
  to { stroke-dashoffset: 0; }
}
```

With `pathLength="100"` on both paths, `stroke-dasharray: 100; stroke-dashoffset: 100` hides each one with round numbers. Starting the checkmark 0.1s before the square finishes makes the handoff read as one gesture.

## Sequence: morph between two rich states with a crossfade

Waiting (the exit's `.finished` resolves, then the enter starts) is the safe default when a container changes width *and* height between dense views. To keep a crossfade anyway:

1. Render the active view twice. Copy A animates only the **enter**. Copy B is `position: absolute`, sits at `opacity: 0`, and only becomes visible while **exiting**: its exit is a keyframe that starts at `opacity: 1` and fades out. (Without an exit-tracking layer, this is the same as cloning the outgoing view at its measured rect when the switch starts and fading the clone.)
2. Give the exiting copy its own transform depending on where the container is going. Scale it up if the next state is larger and down if it's smaller, with `scaleX` pulling it toward the center when the container narrows so it doesn't bleed out of the edges.
3. With a handful of states, hardcode these values (and the spring bounce) per state pair, and look them up when the exit starts. Smaller states get more bounce.

## Carry: steer a shared-element move through its parent

A shared-element transition (FLIP, or one your animation layer computes from layout measurement) decides its own path. You can't customize that path, but you can move the container the elements land in.

```js
const EASE = "cubic-bezier(0.23, 1, 0.32, 1)";

function dropIntoBin(images, binContent) {
  // First: where each image is now
  const first = images.map((img) => img.getBoundingClientRect());

  // The DOM change: the images now belong to the bin
  images.forEach((img) => binContent.append(img));

  // Last, Invert, Play: each image starts at its old rect and morphs into its slot
  images.forEach((img, i) => {
    const last = img.getBoundingClientRect();
    const dx = first[i].left - last.left;
    const dy = first[i].top - last.top;
    const sx = first[i].width / last.width;
    const sy = first[i].height / last.height;
    img.style.transformOrigin = "0 0";
    img.animate(
      [{ transform: `translate(${dx}px, ${dy}px) scale(${sx}, ${sy})` }, { transform: "none" }],
      { duration: 300, easing: EASE },
    );
  });

  // Carry: the bin's content drops, and the images ride along with it
  binContent.animate([{ transform: "translateY(73px)" }], {
    delay: 130,
    duration: 300,
    easing: EASE,
    fill: "forwards",
  });
}
```

The images morph into the bin *and* drop with it. Show the bin's front face with a delay timed to when the images have almost landed, so they never visibly pass through it.

## Imperative orchestration

Use this only when several elements coordinate across several events and you need to await completion.

```js
const EASE = "cubic-bezier(0.23, 1, 0.32, 1)";
const root = document.querySelector("[data-feature]");
const $$ = (name) => [...root.querySelectorAll(`[data-animate='${name}']`)];
let running = [];

// Every animation ends by writing its end value inline, so the next step starts from it
function run(el, keyframes, options) {
  const a = el.animate(keyframes, { fill: "forwards", ...options });
  a.finished.then(() => {
    a.commitStyles();
    a.cancel();
  }, () => {});
  return a;
}

// Never stack sequences: stop what's in flight where it is, then start the new set.
// Resolves true when every animation finished, false when a newer play() interrupted it.
function play(start) {
  for (const a of running) {
    a.commitStyles();
    a.cancel();
  }
  running = start();
  return Promise.all(running.map((a) => a.finished)).then(() => true, () => false);
}

function onEnter() {
  play(() => [
    run($$("icon")[0], [{ transform: "translateY(-4px)" }], { duration: 300, easing: EASE }),
    // The lines land with the icon: hold until 70%, draw by 90% (paths use pathLength="1")
    ...$$("line").map((el, i) =>
      run(
        el,
        [
          { strokeDashoffset: 1.05, offset: 0 },
          { strokeDashoffset: 1.05, offset: 0.7, easing: "ease-out" },
          { strokeDashoffset: 0, offset: 0.9 },
          { strokeDashoffset: 0, offset: 1 },
        ],
        { duration: 500, delay: i === 1 ? 0 : 40 }, // the most important line starts first
      ),
    ),
  ]);
}

function onClick() {
  // A repeat action skips the buildup: the same proportions, earlier in the timeline
  play(() => [
    run($$("bg")[0], { transform: ["scale(1)", "scale(0.96)", "scale(1.02)", "scale(1)"] }, { duration: 400 }),
  ]);
}

async function onLeave() {
  const done = await play(() => [/* reset every element to its rest state */]);
  if (done) startIdle(); // only once the whole reset has finished, and not if something interrupted it
}

function startIdle() {
  // WAAPI has no repeat delay: each iteration is the bob plus a hold at rest
  const RUN = 600;
  const REST = 6000;
  const k = RUN / (RUN + REST);
  // Tracked in `running`, so the next play() stops the loop
  play(() => [
    $$("icon")[0].animate(
      [
        { transform: "translateY(0)", offset: 0, easing: "ease-in-out" },
        { transform: "translateY(-3px)", offset: k / 2, easing: "ease-in-out" },
        { transform: "translateY(0)", offset: k },
        { transform: "translateY(0)", offset: 1 },
      ],
      { duration: RUN + REST, delay: 2500, iterations: Infinity },
    ),
  ]);
}
```

- Target elements with `data-animate` selectors inside one root instead of keeping a reference per element.
- Await every `.finished` (`Promise.all`) when the durations differ. Awaiting just one animation is only safe when they all share a duration.
- `.finished` rejects when an animation is cancelled. `play()` turns that into `false` instead of an unhandled rejection, and a chained step checks it before it runs.
- Stop with `commitStyles()` and then `cancel()`: `cancel()` alone snaps the element back to its base styles. `commitStyles()` throws on elements that aren't rendered (`display: none`), so don't orchestrate hidden ones.
- Put the easing on the moving keyframes of a loop with a hold. An easing on the whole iteration would stretch the bob across all 6.6s.
