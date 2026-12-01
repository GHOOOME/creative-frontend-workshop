# Performance and Usability Checks

English | [简体中文](verification.md)

Measure a readable static baseline, then repeat with the effect enabled. Record the device, browser version, viewport and DPR, quality settings, scenario, and sampling duration. Use realistic content and exercise both ordinary and high-load interactions. Empty pages and desktop runs do not stand in for mobile hardware.

| Check | How to measure | How to interpret |
| --- | --- | --- |
| Cold start and first interaction | Measure loading and shader compilation, first useful frame, and the opening/closing transition separately. Capture an intermediate frame and the end state. | A warm second run does not count as a first run. Decorative motion should not block the first view. |
| Steady state and scroll jank | Repeat the same interaction for about 10 s. Collect p50/p95 frame intervals and the share of slow or missed frames. Use a performance trace to inspect layout, paint, compositing, and GPU work. Use timer queries where available and discard disjoint results. | Each refresh allows about 16.67 ms at 60 Hz and 8.33 ms at 120 Hz. JS does not own that entire budget; animation-frame timestamps are not GPU timings. Compare with the baseline before setting thresholds. |
| Resources and leaks | Report compressed transfer size, JS heap, and estimated buffer/texture memory separately. Reopen panels or navigate repeatedly and check that frame loops, listeners, and owned resources are released. | One RGBA8 buffer costs roughly `w*h*4` bytes in drawing-buffer pixels. Depth, MSAA, mipmaps, buffering, and compositing are extra. An estimate is not total GPU memory. |
| Compatibility | Exercise the actual paths in Chromium, Firefox, and Safari/WebKit. For risky effects, run on target iPhone and Android devices. Check DPR, rotation, background/resume, context loss, and WebGL disabled. | Label Playwright WebKit and real iOS Safari results separately. Prefer capability detection over user-agent guesses. |
| Usability | Check reduced motion, keyboard, touch, rapid interruption, and focus return. Confirm content and controls still work without the rendering enhancement. | Provide pause/stop/hide for sustained automatic motion as applicable. Keep decorative canvas out of focus order. Do not make controls hover-only. |

Prove that a useful, nonblank frame was rendered. Verify pause and resume do not advance by time spent sleeping. Report browser observations, lab measurements, and assumptions separately.

## Lessons from real builds (measured, not assumed)

1. **A frame-rate cap does not reduce rAF callbacks.** The correct idle-cap keeps the loop at 60 Hz so input resumes instantly and skips only the draw work. Counting `requestAnimationFrame` callbacks therefore proves nothing about the cap. Measure drawing work instead: wrap `CanvasRenderingContext2D.fillRect` (or count `renderer.render` calls) and compare active vs idle. Verified on the Pixel World exhibit: fills per 2 s went 26,880 → 13,664 while rAF stayed at 60 Hz.
2. **Headless Chromium software-renders WebGL.** With no GPU, SwiftShader throttles real frame rates (e.g. ~15 rAF/2 s on a heavy scene), so fps numbers from headless runs say nothing about real GPU load. Use headless fps only to assert pause/resume (0 when hidden), and state that device measurements are still required.
3. **When reviewing delegated work, check whether the test probed the right quantity.** A report claiming "idle 60→30 fps" can be measuring rAF callbacks; a report claiming "textures verified" can have run with `--allow-file-access-from-files`, hiding a real offline breakage. Re-derive the probe from what the change is supposed to reduce.

[MDN prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) · [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/) · [WCAG 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)
