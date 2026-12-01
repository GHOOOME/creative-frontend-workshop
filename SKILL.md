---
name: creative-frontend-workshop
description: Translate creative frontend direction into measurable visual and motion specifications and implement accessible, performant effects. Use for creative web engineering, scroll choreography, GSAP, SVG motion, WebGL2 fragment shaders, particles, 3D, and animation performance or Safari compatibility. 创意前端工坊：从日常反馈找设计概念，将动效转成可调参数，并在目标浏览器验收。
---

# Creative Frontend Workshop

English | [简体中文](references/workflow.zh-CN.md)

Follow the user's requested language or the language of the conversation. For Chinese, use the [Chinese workflow and reference index](references/workflow.zh-CN.md). Otherwise, use the English references below. Load only the cards needed for the task, and open one language version per card.

1. Confirm the deliverable. For a still image, deliver the image. A prototype proves the core mechanism. A production implementation must also address real content, interaction, lifecycle, and regressions. Looking for inspiration does not authorize installing packages, uploading assets, or redesigning the entire page.
2. Open the [concepts card](references/concepts.en.md), the [case study card](references/case-study.en.md), and the [glossary](references/glossary.en.md) before choosing a direction. Choose the page's spatial metaphor from the theme first — what the page IS (a game world, a cosmos, a walk, an archive, a console) — and only then its style. Answer its three questions in one sentence each and keep the answers coherent. Do this on every creative task, in the same turn, without waiting for the user to ask for references. Scan two or three sources from the card's library for the requested style, extract one mechanism you can test on its own, and note its cost and where it would be a poor fit. Then resolve vague feedback through the glossary mapping. Do not ask users to name a technique. Keep high-frequency work surfaces quiet.
3. Turn the chosen mechanism and direction into a [parameter card](references/motion-translation.en.md): intent, visible change, inputs, states, units, ranges, timing, implementation, fallback, and acceptance checks. Treat suggested values as starting points. When asked to build, deliver code or the requested visual artifact. A list of terms is not a result.
4. Use the simplest technique that expresses the effect: CSS/WAAPI for component feedback, SVG for icons or paths, Canvas 2D for many simple marks, GLSL for per-pixel effects, and Three.js for true 3D. When a library could genuinely help, choose from the [library card](references/libraries.en.md) instead of reaching for the popular one; it lists when to take PixiJS, Phaser, KAPLAY, LittleJS, GSAP, Lenis, and friends, and when to stay dependency-free. Reuse existing dependencies first.
5. Preserve semantic HTML, navigation, keyboard focus, touch access, and readable content without motion. Allow the effect to degrade gracefully. Check the first frame, slow frames, and fallbacks on target browsers when needed. Separate results from untested claims.

| Need | Reference |
| --- | --- |
| Pick the page's form and spatial metaphor for the theme | [Concepts and forms](references/concepts.en.md) |
| Translate everyday feedback into a design decision | [Glossary](references/glossary.en.md) |
| Codrops, GSAP Showcase, icon selection | [Case studies](references/case-study.en.md) |
| Breathing, weight, precision, transitions, and interruption | [From intent to parameters](references/motion-translation.en.md) |
| Scroll, pin, scrub, and React cleanup | [Scroll choreography](references/scroll.en.md) |
| GLSL, particles, glyph sampling, and quality tiers | [GPU and shaders](references/gpu.en.md) |
| Glass, frosted or liquid glass materials | [Liquid glass](references/liquid-glass.en.md) |
| Pick a rendering, game, motion, or physics library | [Choosing a library](references/libraries.en.md) |
| First frame, frame time, memory, compatibility, and acceptance | [Performance and usability](references/verification.en.md) |

## Reference sweep (do this first, every time)

The library is part of the skill, not an optional extra. A cheap sweep costs less than a redesign:

1. Name the style or interaction the user asked for in two or three words.
2. Pick the matching sources from the [case study library](references/case-study.en.md): [Codrops](https://tympanus.net/codrops/) for implementation breakdowns, [GSAP Showcase](https://gsap.com/showcase/) for pacing and finished sites, [UI Skills](https://www.ui-skills.com/skills) for how peers structure an effect skill, and [IconMCP](https://iconmcp.com/agents) when an icon concept is missing.
3. Extract one mechanism, not a whole layout. Check its license before reusing anything.
4. Continue to the parameter card. Cite the source and the mechanism you took.

If a sweep is impossible (no network, no access), say so and fall back to the mechanisms already recorded in the case study card. Never silently skip the library and improvise a generic look.

[Living Particles](examples/living-particles.html?lang=en) is an offline WebGL2 demo with vertex displacement, soft fragment edges, and a static fallback. Use it to prove the mechanism, then adjust the design and budget for the target project. Do not infer site-wide performance from this demo.
