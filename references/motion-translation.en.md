# From Intent to Parameters

English | [简体中文](motion-translation.md)

Specify the user task, trigger and end conditions, visible change, units and tuning range, interruption behavior, fallback, and observation method. Keep content and composition fixed while changing one variable at a time. Compare a still frame, normal playback, and repeated interactions. The values below are starting points.

| Intent | Implementation | What to check |
| --- | --- | --- |
| Particles feel alive | Use `y = y0 + A*sin(2π*t/T + phase)`, with `t` in seconds. Try `A = 0.05` scene units and `T = 4.5 s`; tune within `0.02–0.08` units and `3–7 s`. Keep a fixed phase per particle, with small spatial differences. Calibrate against on-screen displacement; try 2–6 CSS px for a subtle UI accent. | No flashing, jitter, or interference with text. Still frame preserves the composition. |
| Popover grows from its trigger | Match `transform-origin` to the trigger; start 8–12 px away, scale `0.96 → 1`, opacity `0 → 1`. Try 200–240 ms in, 120–160 ms out, with a reversible CSS transition. | First open has visible feedback; rapid toggles do not jump; closing restores focus. |
| Drawer has weight | Use little bounce, settle near the end, and resume from the current position. For damping, try `alpha = 1 - exp(-dt/tau)` with `tau = 80–140 ms`; use the same units for `dt` and `tau`. | Release settles without resetting. Touch and keyboard both complete the task. |
| Scroll feels layered | Try 5–15% of the section's scroll travel as background movement. Keep body text in document flow and masks clear of controls. | Rapid reversals, anchor jumps, and zoom do not leave content stuck at partial opacity. |
| UI feels quiet and precise | Establish one focal contrast using size, placement, or brightness. Reduce the weight of secondary boundaries. Try 100–150 ms for press feedback; use continuous motion only when justified. | The main action is obvious in a static screenshot and with motion disabled. |

Label displacement in screen pixels, CSS pixels, UV, or world units. Normalized device coordinates (NDC) span `[-1, +1]`, so `A = 0.05 NDC` corresponds to 2.5% of the canvas height. A world-space value under perspective does not have that same screen-space meaning. Use stable seeds instead of calling `Math.random()` each frame. Drive timelines by elapsed time or event progress, not by frame count.
