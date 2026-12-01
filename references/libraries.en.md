# Choosing a Library

The workshop's default is the smallest technique that expresses the effect. Reach for a library when it replaces work you would otherwise write badly or slowly, not because it exists.

Before adding one: check what the project already ships; read its license; check whether it ships ESM and types; confirm it degrades gracefully. Bundle sizes below are qualitative and must be measured in the actual build (`bundlephobia`, or your bundler's report) — do not quote them to users as fact.

## Decision table

| Need | Take this | It is the right call when | It is the wrong call when |
| --- | --- | --- | --- |
| A pixel-art character or small game layer inside a normal page | **PixiJS** (renderer only) | You need many sprites at high frame rate and will write movement/camera yourself | The page is mostly text; a canvas and 100 lines would do |
| The page *is* a game: gravity, collisions, tilemaps, scenes, input | **Phaser 3** (framework) | You want Arcade/Matter physics, tilemap collision, scene flow out of the box | You only need to move a sprite along a line |
| Fast prototype of a playful interaction | **KAPLAY** (maintained fork of Kaboom.js; Kaboom.js itself is no longer maintained) | You want the fastest path to "it feels like a game" | You need long-term stability, or React-style structure |
| Engine feel with minimal weight | **LittleJS** (MIT, dependency-free) | You want WebGL2 sprite batching in a small payload | You need a large ecosystem of plugins and examples |
| Two sprites, a walk cycle, and a scroll | **Canvas 2D by hand** | Single-file or offline delivery; assets drawn from code | You will need hundreds of sprites or real collisions |
| True 3D | **Three.js** (already in this workshop) | Real perspective, lighting, GLTF models | The effect is shallow perspective — CSS 3D is cheaper |
| React 3D | **react-three-fiber** | The host project is React and wants declarative scene graph | A one-off hero; plain Three.js avoids the extra layer |
| Scroll-linked choreography with reversibility | **GSAP + ScrollTrigger** | Many layers, scrubbing, pinning, timelines that must reverse | One element fading in — `IntersectionObserver` or CSS scroll-driven animations |
| Smoothed scrolling | **Lenis** | The design depends on a weighted, continuous scroll feel | The page is a product UI where native scroll and accessibility matter more |
| Vector-era micro-interaction, path drawing | **GSAP DrawSVG / MorphSVG**, or CSS | Icons drawing on, shapes morphing | It is a hover state; use CSS transitions |
| React motion | **Motion** (formerly Framer Motion) | Layout animations, presence, gestures inside React | Vanilla page; adds a large dependency for little gain |
| Rigid-body physics | **Rapier** (WASM) or **matter.js** | Objects must collide and stack believably | Everything is decorative; fake it with keyframes |
| Audio | **Howler.js** | You need reliable cross-browser audio, sprites, and unlocking on gesture | One short sound effect; an `<audio>` element suffices |
| Icons | [IconMCP](https://iconmcp.com/agents) at design time | The project library lacks the concept | Runtime dependency — export the SVG into the repo instead |

## Rules that survive any choice

- **One renderer per page.** Two WebGL contexts fight for memory and Safari limits them; route everything through one canvas.
- **Measure the delta.** Record bundle size and frame time before and after adding the library, on a mid-range device or a throttled CPU profile. An unmeasured dependency is a guess.
- **Keep an escape hatch.** The effect should have a static fallback; a library failure must not blank the content.
- **Check the license before shipping.** MIT/Apache are safe; watch GPL and non-commercial tiers, and check whether the license changed in a recent major version.
- **Pin and prune.** Exact version, and delete what you are not using; a library pulled in "for later" is dead weight.
- **Prefer what the project already has.** A second animation library with a different easing vocabulary is a maintenance cost, not a capability.

Sources checked while writing this card: [Phaser](https://phaser.io/), [PixiJS](https://pixijs.com/), [KAPLAY](https://kaplayjs.com/), [LittleJS](https://github.com/KilledByAPixel/LittleJS), [GSAP Showcase](https://gsap.com/showcase/), [IconMCP](https://iconmcp.com/agents).
