---
name: creative-frontend-workshop
description: Translate creative frontend direction into measurable visual and motion specifications and implement accessible, performant effects. Use for creative web engineering, scroll choreography, GSAP, SVG motion, WebGL2 fragment shaders, particles, 3D, and animation performance or Safari compatibility. 创意前端工坊：从日常反馈找设计概念，将动效转成可调参数，并在目标浏览器验收。
---

# Creative Frontend Workshop

English | [简体中文](references/workflow.zh-CN.md)

Follow the user's requested language or the language of the conversation. For Chinese, use the [Chinese workflow and reference index](references/workflow.zh-CN.md). Otherwise, use the English references below. Load only the cards needed for the task, and open one language version per card.

1. Confirm the deliverable. For a still image, deliver the image. A prototype proves the core mechanism. A production implementation must also address real content, interaction, lifecycle, and regressions. Looking for inspiration does not authorize installing packages, uploading assets, or redesigning the entire page.
2. Identify the visual focal point, reading order, density, hierarchy, and brand constraints. For vague feedback, use the [glossary](references/glossary.en.md) to compare two or three possible meanings and choose the best fit for the user task. Do not ask users to name a technique. If you need references, extract one mechanism from a [case study](references/case-study.en.md) and identify its costs and where it would be a poor fit. Keep high-frequency work surfaces quiet.
3. Turn the direction into a [parameter card](references/motion-translation.en.md): intent, visible change, inputs, states, units, ranges, timing, implementation, fallback, and acceptance checks. Treat suggested values as starting points. When asked to build, deliver code or the requested visual artifact. A list of terms is not a result.
4. Use the simplest technique that expresses the effect: CSS/WAAPI for component feedback, SVG for icons or paths, Canvas 2D for many simple marks, GLSL for per-pixel effects, and Three.js for true 3D. Reuse existing dependencies; add GSAP or other tools only when coordination, reversibility, or scroll demands it.
5. Preserve semantic HTML, navigation, keyboard focus, touch access, and readable content without motion. Allow the effect to degrade gracefully. Check the first frame, slow frames, and fallbacks on target browsers when needed. Separate results from untested claims.

| Need | Reference |
| --- | --- |
| Translate everyday feedback into a design decision | [Glossary](references/glossary.en.md) |
| Codrops, GSAP Showcase, icon selection | [Case studies](references/case-study.en.md) |
| Breathing, weight, precision, transitions, and interruption | [From intent to parameters](references/motion-translation.en.md) |
| Scroll, pin, scrub, and React cleanup | [Scroll choreography](references/scroll.en.md) |
| GLSL, particles, glyph sampling, and quality tiers | [GPU and shaders](references/gpu.en.md) |
| First frame, frame time, memory, compatibility, and acceptance | [Performance and usability](references/verification.en.md) |

[Living Particles](examples/living-particles.html?lang=en) is an offline WebGL2 demo with vertex displacement, soft fragment edges, and a static fallback. Use it to prove the mechanism, then adjust the design and budget for the target project. Do not infer site-wide performance from this demo.
