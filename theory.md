# Theory: anime

Anime.js is a JavaScript animation engine that moves numbers over time and writes them to DOM elements, SVG, plain objects or Three.js objects. This describes version 5.1.0, commit `271ec67` (16 December 2026).

## The core idea

Every playable thing is a function of a local time. Playing, seeking, scrubbing with scroll and rendering one exact frame are the same operation: compute a time and call `tick(thing, time)`. The engine loop is only one possible caller.

Two consequences shape the code. First, almost all thinking happens at creation. A `JSAnimation` resolves targets, functions, units, colours and conflicts once, and stores the result as flat "tween" records. A tween is one property of one target going from one value to another. Second, the per-frame code only interpolates and writes, so it can be small and fast.

The remaining question is ownership: when two tweens want the same property, who writes? The engine calls this composition, and answers it separately from interpolation.

## How it works

**The class chain.** `Clock` (`src/core/clock.js`) holds start time, speed and frame rate. `Timer` (`src/timer/timer.js`) adds duration, delay, loops, direction, callbacks and controls. `JSAnimation` (`src/animation/animation.js`) and `Timeline` (`src/timeline/timeline.js`) extend `Timer`. Children are held in linked lists (`addChild`, `forEachChildren` in `src/core/helpers.js`): the engine lists timers, a timeline lists child timers, and an animation lists tweens.

**One path, from `animate(box, { x: 100 })` to a pixel:**

1. `registerTargets` in `src/core/targets.js` resolves the selector. It marks each target with symbols that hold its cached transforms and the current tween for each property.
2. The `JSAnimation` constructor loops over targets, properties and keyframes. `getTweenType` decides where to write: object, attribute, CSS, transform or CSS variable.
3. `decomposeRawValue` in `src/core/values.js` parses each value into one of four kinds: number, number with unit, colour, or complex string. A complex string becomes an array of numbers plus the text between them.
4. From and to values are made compatible, including unit conversion. The tween record is built, then `composeTween` settles conflicts.
5. `init()` renders the starting state and calls `resume()`, which adds the timer to the engine and wakes the loop.
6. On each frame, `Engine.update` in `src/engine/engine.js` turns host time into local time for each active timer and calls `tick`.
7. `render` in `src/core/render.js` works out the iteration, direction and eased iteration time, then walks the tweens. Transforms go into a cache first, and `buildTransformString` writes one string per target.

A timeline does the same one level down. `Timeline.renderChildren` converts its own time into each child's time and calls `render` on the child.

**Composition has three public modes:**

- `replace` is the default. A new tween takes the property from the old one. If the old animation has nothing left to write, it is cancelled.
- `blend` adds overlapping movements together (`src/animation/additive.js`).
- `none` skips conflict tracking. It is chosen automatically from 1,000 targets unless you set `composition`.

**The other features reuse this core:**

- `Animatable` keeps one paused animation per property and retargets it from its current value.
- `Draggable` drives an animatable, using a `Timer` as its update loop.
- `ScrollObserver` calls `linked.seek()` or methods such as `play` and `pause`.
- `AutoLayout` measures the page before and after a change, then builds a timeline between the two.
- `stagger`, `morphTo` and `scrambleText` return function-based values, called per target when tweens are built.
- `waapi.animate` is the exception. It hands keyframes to the browser's Web Animations API behind similar controls.

## What to learn from it

**1. Derive ownership from time, not from history.** Inside a timeline, several children may animate the same property. Each handover is recorded as `{ time, tween }` in a sorted list. An index moves forward or backward to match the playhead:

```js
while (index < takeovers.length && takeovers[index].time <= time) {
  const tween = takeovers[index++].tween;
  setPropertyOwner(tween._prevSibling, overrideTypes.TIMELINE);
  setPropertyOwner(tween, overrideTypes.NONE);
  timeline._changedOwners.push(tween);
}
// A mirrored loop walks back while takeovers[index - 1].time > time.
```

This is `updateTimelineTakeovers` in `src/timeline/composition.js`. Seeking to 500 ms therefore gives the same owner from either direction. I checked this with two overlapping children: the values matched before and after seeking to the end. The new child also needs a start value. `sampleTween` computes what the earlier child will hold at the handover, without rendering it.

**2. Store blended motion as a remaining offset.** `addAdditiveTween` rewrites a tween so that it runs from `old target - new target` down to zero. A hidden lookup tween holds the newest destination:

```js
const toNumber = tween._toNumber;
tween._fromNumber = lookupTween._fromNumber - toNumber;
tween._toNumber = 0;
// ...
lookupTween._fromNumber = toNumber;
```

Each frame, the final value is the destination plus all unfinished offsets. Retargeting never jumps, because the new offset exactly cancels the change of destination. Old movements fade on their own curves.

**3. Separate reading and writing from interpolation.** `registerAdapter` in `src/adapters/registry.js` lets a library supply a getter and setter per property. The setter is found once and stored on the tween. The Three.js adapter (`src/adapters/three/instance.js`) uses this to write `InstancedMesh` positions straight into the matrix buffer. It allocates extra rows only when rotation, scale or skew is first written. The timeline applies the same trick to synced children: `seekTimerTarget` makes "write `currentTime`" mean "seek that timer".

**4. Classify work before the hot loop.** `initTweens` checks whether all tweens are plain numbers on objects, and whether they share one ease and timing. `render` then picks the short `renderSimpleTweens` loop, or calls the ease once for all tweens. When a conflict appears later, composition clears the flag. Comments record what rejected alternatives cost; `tests/README.md` describes the benchmarks.

**5. Turn a spring into a duration and a curve.** `Spring.compute` in `src/easings/spring/index.js` samples the solver until it has rested for 200 ms, and uses that as the duration. `Spring.ease` then maps progress from 0 to 1 onto the solved motion. The result is seekable, unlike a spring that integrates each frame. `Draggable.handleUp` sets the release velocity on such a spring. Without a spring `releaseEase`, it uses only the spring's duration.

**6. Make smoothing independent of frame rate.** `damp` in `src/utils/number.js` uses `1 - Math.exp(-factor * deltaTime * .1)` instead of a fixed fraction per frame. Smoothed scroll sync uses it with measured time between scroll samples.

**7. Animate layout by measuring twice.** `AutoLayout.update` records, runs your callback, and records again. During the transition, children become absolutely positioned and move with `translate`. Images, videos and canvases can scale instead of resizing when `canScaleBetween` says the content will still match.

**8. Collect everything that needs cleanup.** Constructors register themselves with `scope.current`. `Scope.revert` in `src/scope/scope.js` undoes them in reverse order, and a media query change reruns the setup.

## Traps and limits

- **Autoplay is not exact to the first frame.** `Timer.resume` moves the start time back 12 ms so the first tick makes progress. In my test, an update 500 ms after creation rendered 512 ms. For exact frames, set `autoplay: false` and call `seek`.
- **`blend` does not write during `seek`.** The sum is applied by `additive.update()` inside `Engine.update`. A paused blend animation that I sought left its target unchanged until the next engine update.
- **Avoid `blend` for colours.** Colour interpolation squares its inputs, but blended offsets can be negative, so the sign is lost. Blending an object property from black to white gave `rgba(510,510,510,1)` at the start in my run.
- **`replace` outside a timeline is destructive.** A second animation on the same property takes it from an unfinished first one immediately, even if the second has not played. The first is cancelled if it has nothing else to write; seeking or playing it then revives it and takes the property back. To scrub both, use one timeline.
- **Values are captured early.** Start values and function results are stored at construction. If the scene changes, call `refresh()`; only function-based values are resolved again.
- **Parameter names are reserved.** `isKey` treats every name in `globals.defaults` as an option. You cannot directly animate a property called `duration`, `loop`, `muted` or `id`.
- **Other writers can be overwritten or kept.** `render` normally skips a tween whose time has not changed, and overwrites the property when it has. Jumps of 200 ms or more force a write. The cached transform is also rebuilt as a whole string.
- **WAAPI is a different contract.** Most eases that are not CSS syntax, including the default `out(2)` and springs, are sampled into a `linear()` string with 100 steps. Individual transforms depend on registered CSS properties. A comment in `WAAPIAnimation.revert` says that reverting one animation can also remove another's transform.
- **Scroll measurement has side effects.** `ScrollObserver.updateBounds` temporarily seeks the linked animation to zero and makes sticky parents static before measuring.

## How to use it in your own work

**Video from HTML.** Build one paused timeline and seek it for every frame. This follows the same model as the engine:

```js
const film = createTimeline({ autoplay: false });
// film.add(...)
const drawFrame = frame => film.seek(frame * 1000 / 30);
```

Prefer `JSAnimation` with `replace`. Use `createSeededRandom` or a non-zero `seed` for randomness. Keep state changes in tweens, so frames can be rendered in any order; callbacks depend on direction and previous time.

**Games and 3D.** Set `engine.useDefaultMainLoop = false` and call `engine.update(timestamp)` from your own loop, so animation and rendering share one tick. Timestamps must come from the `performance.now()` clock. Use a physics engine for collisions and forces, because tweens know nothing about them.

**Your own engine or editor.** The portable design is: resolve once into flat records, render from a time, and keep an ordered list of ownership changes.

**When not to choose it.** A hover effect needs only a CSS transition. Choose `waapi.animate` when browser-run DOM animation matters more than custom targets or detailed timeline composition. Write a dedicated typed-array system for very large particle counts; one record per property per target will probably become the limit.

## Where to start reading

1. `src/core/clock.js`: the smallest base class, including frame-rate limiting.
2. `src/engine/engine.js`: how host time becomes local time.
3. `src/timer/timer.js`: seeking, reversing and the start-time arithmetic.
4. `src/core/values.js`: how any value becomes numbers.
5. `src/animation/animation.js`: the constructor that builds tween records.
6. `src/core/render.js`: the hot path; read `render` before `renderSimpleTweens`.
7. `src/animation/composition.js` and `src/animation/additive.js`: replace and blend.
8. `src/timeline/composition.js`: time-based ownership, the most original part.
9. `src/adapters/registry.js`: the extension point for your own targets.
10. `tests/node/engine-scheduler.test.mjs`: how to test animation with a controlled clock.
