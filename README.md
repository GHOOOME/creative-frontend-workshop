# Creative Frontend Workshop

English | [简体中文](README.zh-CN.md)

An Agent Skill that turns everyday design feedback into tunable frontend behavior: a design decision, an implementation, and a browser check. You can describe the result you want without naming the technique.

## Quick Start

Install with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add GHOOOME/creative-frontend-workshop --skill creative-frontend-workshop
```

Then ask your coding agent:

```text
Use creative-frontend-workshop. Make these particles feel alive without flashing.
Deliver a runnable prototype and verify that it respects reduced motion.
```

The [Living Particles example](examples/living-particles.html) uses a 4.5-second sine wave with a displacement amplitude of 0.05 in normalized device coordinates (2.5% of canvas height) and stable phase offsets. It can pause, stays still with reduced motion enabled, and shows a static fallback without WebGL. Open it locally in a browser. These are starting values for this example, not defaults for every project.

Use it for creative frontend implementation: scroll choreography, SVG motion, particles, and WebGL. It does not require a specific frontend framework.

## Playground

Open the [Playground](https://ghooome.github.io/creative-frontend-workshop/) in a browser, or run [the same page](examples/playground/index.html) locally. It indexes six studies, each on its own page: **Into the Bamboo Forest** (first-person camera, instanced bamboo, vertex shaders), [Cosmic Atlas](examples/playground/cosmic-drift/cosmic-drift.html) (Canvas 2D starfield with WebGL2 planets and scroll-driven docking), [Pixel World](examples/playground/pixel-guide/index.html) (world-as-page: a pixel astronaut runs, flies, and parachutes onto content platforms), Living Particles, [MĒRIDIAN](examples/playground/liquid-glass/index.html) (liquid glass), and [Visitor Pass](examples/playground/field-pass/index.html) (an editorial welcome page with a flip-to-browse index). The exhibits are in Chinese.

Cosmic Atlas uses resized and compressed [Solar System Scope textures](https://www.solarsystemscope.com/textures/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), separate from the workshop’s MIT license.

## What's inside

| Guide | Use it for |
| --- | --- |
| [Skill entry](SKILL.md) | Workflow and language routing for agents |
| [Glossary](references/glossary.en.md) | Everyday feedback → design concept → first implementation |
| [Case studies](references/case-study.en.md) | Reusable mechanisms from Codrops and GSAP examples, plus icon selection |
| [From intent to parameters](references/motion-translation.en.md) | Units, timing, spatial offsets, and interruption behavior |
| [Scroll choreography](references/scroll.en.md) | Native scroll, pinning, scrubbing, and cleanup |
| [GPU and shaders](references/gpu.en.md) | GLSL, particles, glyphs, resource budgets, and fallback |
| [Performance and usability](references/verification.en.md) | First frames, frame time, memory, compatibility, and accessibility |
| [Choosing a library](references/libraries.en.md) | PixiJS, Phaser, KAPLAY, LittleJS, GSAP, Lenis — when to take each and when to stay dependency-free |
| [Liquid glass](references/liquid-glass.en.md) | A six-layer thick-glass material: rim lens, adaptive tint, ink blending, browser fallbacks |
| [Concepts and forms](references/concepts.en.md) | Pick the page's metaphor first: world-as-page, docking, cinematic scroll, console — then style it |
| [Living Particles](examples/living-particles.html?lang=en) | A dependency-free WebGL2 example with a static fallback. Open locally in a browser. |

Start with the simplest technique that serves the experience. Give every parameter a unit and a reference frame. Keep content and controls usable without motion or WebGL, and report what was actually measured separately from what is still unverified.

## References and License

The [case study notes](references/case-study.en.md) extract reusable mechanisms from [Codrops](https://tympanus.net/codrops/) and point to the [GSAP Showcase](https://gsap.com/showcase/) for visual references. The workshop and its original example are available under the [MIT License](LICENSE).
