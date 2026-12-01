# GPU and Shaders

English | [简体中文](gpu.md)

**Choose the stage.** Start with vertex work for positions, particle trajectories, and mesh deformation; use fragment work for masks, distortion, glyph atlases, and shading. A fullscreen triangle can cover a 2D effect without a 3D engine. For a true perspective scene, reuse Three.js or the project's renderer. Start with one pass. Add transparency, fullscreen blur, bloom, or feedback one at a time and measure. Use SVG for ordinary icons and static vector details.

**Define the inputs.** WebGL2 shaders use `#version 300 es` and inputs and outputs appropriate to the host. `uTime` is in seconds; `uResolution` is drawing-buffer pixels, not CSS pixels. `gl_FragCoord` starts at bottom left; DOM pointer coordinates usually start at top left. Normalize with `(2.0*gl_FragCoord.xy-uResolution)/uResolution.y` to account for aspect ratio. For a soft edge, use `1.0 - smoothstep(0.7,1.0,r)`; estimate stable antialiasing width with `fwidth` when needed. Verify the host's color space and premultiplied alpha; avoid applying gamma twice. Keep a static fallback if compilation fails.

**Offline textures and `file://`.** In Chromium, an `<img src>` from a local file loads, but uploading it to WebGL throws a SecurityError (canvas tainting). Data URIs are exempt, and `<script src>` tags are exempt from the same restriction. Ship both paths: small files for HTTP, and a `fallback-data.js` that assigns data-URI textures, loaded only when `location.protocol === 'file:'` — online visitors never fetch it. Verified in the Cosmic Atlas exhibit.

**Particles and atlases.** Build a seeded attribute buffer once. Update uniforms instead of rebuilding arrays and textures each frame. Try `POINTS` for simple sprites; use instanced quads if sprites exceed the supported point-size range or need rotation. For glyph sampling, derive cell-local UVs with `fract`, map cell-center luminance to a glyph, and pad or inset the UVs to avoid bleed. TouchDesigner `Text TOP` and `GLSL TOP` illustrate the approach; replace their built-in samplers, UVs, and output functions for the target host.

**Lifecycle and quality.** Keep CSS size separate from drawing-buffer size. Start with a DPR cap around 1.5 and tune for the device. Stop the loop when not visible. Under sustained load, reduce render scale, then particle count or passes, and finally use a still frame. Use hysteresis between tiers. Cancel animation frames and disconnect observers on teardown; release owned programs, textures, framebuffers, buffers, and VAOs. On `webglcontextlost`, stop rendering and show a fallback; recreate resources and retest if implementing restoration. Do not poll `readPixels`, `getError`, or blocking queries each frame for monitoring.

[MDN WebGL Best Practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) · [Derivative GLSL TOP](https://docs.derivative.ca/Write_a_GLSL_TOP) · [Living Particles demo](../examples/living-particles.html?lang=en)
