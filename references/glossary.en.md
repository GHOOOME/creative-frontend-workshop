# Design Glossary

English | [简体中文](glossary.md)

## When the request is vague

Identify two or three candidate concepts from the feedback and the actual interface. Pick the one that best serves the user task, then put it into practice with [parameters](motion-translation.en.md), [scroll choreography](scroll.en.md), or [shader techniques](gpu.en.md). Do not hand users a list of terms to choose from. Use the vocabulary to decide what to change.

| What a user might say | Consider first | Smallest useful experiment |
| --- | --- | --- |
| This feels generic | Hierarchy, visual weight, negative space, optical alignment | Adjust grouping, spacing, type weight, and alignment before adding effects. |
| Make it feel premium | Controlled contrast, type scale, precise feedback, easing | Refine the grid and spacing, limit color roles, and try short press feedback. |
| I can't tell what's happening in the workflow | Node-link diagram, fan-out/fan-in, scan path, progressive disclosure | Map the main sequence and branches, then highlight the active path. |
| Make it feel alive, like breathing | Phased motion, easing, a controlled loop | Use a sine displacement with a stable phase per element. Check for flashing, jitter, and overlap with content. |
| Too busy or loud | Visual weight, information density, overdraw | Remove decorative motion and overlapping translucent layers before tuning the rest. |
| It stutters | Frame budget, long tasks, draw calls, pixel ratio | Measure frame intervals and locate the bottleneck first. For a pixel-bound effect, try a lower render scale or fewer passes. Stop offscreen motion. |
| I can't find it | Discoverability, affordance, touch target | Move the action earlier in the scan path and give it a clear label and sufficient contrast. |
| These icons look off | Optical alignment, stroke weight, view box | Normalize the icon set and align visible forms, not just SVG bounds. |
| This animation feels stiff | Easing, transform origin, timing | Try a shorter decelerating entrance anchored to its trigger. |
| It doesn't work on my phone | Responsive layout, touch targets, reduced motion | Test on a narrow screen first; simplify pinning or parallax where needed. |

Choose one priority per iteration. If two changes could work, start with the smallest test that distinguishes them.

## Visual Design and Typography

| Term | Meaning | Example instruction |
| --- | --- | --- |
| Visual hierarchy | The order in which elements attract attention | Put the judgment first, evidence second, and timestamps third. |
| Visual weight | Attention drawn by size, color, brightness, or area | Keep connections quieter than the text inside nodes. |
| Optical alignment | Alignment by perceived center rather than bounding box | Check the arrow against the optical center of the text. |
| Type scale | A deliberate set of font sizes for different roles | Use three sizes for titles, body, and metadata. |
| Measure | The length of a line of text | Shorten long body-text lines; tune for the script and font. |
| Tracking / leading | Letter spacing / line height | Give paragraph text enough line height to scan comfortably. |
| Semantic color | A stable mapping between color and meaning | Use amber for unverified items and retain a text label. |
| Contrast ratio | The ratio computed from foreground and background relative luminance | Increase secondary text contrast without losing hierarchy. |
| Affordance | A cue that an element can be acted on | Make this clickable row look interactive. |
| Negative space | Empty space that separates or relates elements | Increase spacing between groups rather than adding a divider to each row. |

## Interaction and Information Architecture

| Term | Meaning | Example instruction |
| --- | --- | --- |
| Discoverability | How easily users find a feature without prior knowledge | Show Download in the account row rather than hiding it in settings. |
| Progressive disclosure | Show essentials first; reveal secondary detail on demand | Show price and change by default; reveal the calculation basis on demand. |
| Interaction states | Default, hover, focus, pressed, disabled, and loading appearances | Add keyboard focus and pressed feedback, not just hover. |
| Focus ring | The visible keyboard-focus indicator | Keep a visible focus ring with adequate contrast. |
| Focus return | Restoring focus to the trigger when an overlay closes | After Escape, return focus to the button that opened it. |
| Information density | The amount of useful information per view | Keep the evidence but remove duplicate labels; do not shrink the body text. |
| Scan path | The route the eye takes while looking for information | Align dates and labels so users can scan vertically. |
| Responsive layout | Reflow based on available space instead of scaling down a fixed design | Change the column count according to panel width. |
| Touch target | The area that responds to touch | Try a 44 CSS px touch area where space permits; check the applicable standard. |

## Motion and Scroll

| Term | Meaning | Example instruction |
| --- | --- | --- |
| Easing | Change of speed over the course of motion | Use an immediate start and a gentle settle. |
| Transform origin | The pivot of a scale or rotation | Expand the popover from the trigger, not the center of the panel. |
| Choreography | Coordination and sequencing of multiple motions | Emphasize the active node, then its connection, then its result. |
| Interruptibility | The ability to reverse or retarget without a jump | If Escape is pressed during entry, close from the current position. |
| Stagger | A small time offset between similar elements | Reveal the list items slightly apart; test with many items. |
| Scrubbing | Directly tying animation progress to scroll position | Scrolling back should reverse the reveal. |
| Pinning | Keeping an element stationary over a scroll range | Hold the illustration only as long as the narrative needs it. |
| Parallax | Relative movement between layers that suggests depth | Move the background more slowly and keep the text in normal flow. |
| Reduced motion | A presentation that respects the user's motion preference | Replace nonessential travel with a static state or a brief fade. |
| Frame budget | Available time per display refresh, about 16.7 ms at 60 Hz | Check slow frames under fast scroll, not just average FPS. |

## GPU and Performance

| Term | Meaning | Example instruction |
| --- | --- | --- |
| Vertex shader | GPU program that computes vertex positions and outputs per-vertex data | Use a 4.5 s period and an amplitude of 0.05 NDC for breathing displacement. |
| Fragment shader | GPU program that computes outputs such as color for rasterized fragments | Use a soft fragment mask at the edge of each particle. |
| Uniform / attribute | Shared shader input / data associated with vertices or instances | Pass time as a uniform and particle phase as an attribute. |
| Instancing | Drawing multiple copies of shared geometry with per-instance data | Draw repeated quads in one instanced batch. |
| Draw call | A command that submits geometry to the graphics API | Batch repeated elements where feasible. |
| Overdraw | Shading the same area multiple times | Reduce overlapping translucent layers. |
| Device pixel ratio | Ratio of device pixels to CSS pixels | Start with a drawing buffer capped at 1.5 times CSS resolution. |
| Graceful degradation | Keeping the core experience usable without an enhancement | Use a still graphic when WebGL is unavailable. |
| Long task | A main-thread task lasting 50 ms or more | Profile the long task and split or reschedule work that blocks input. |

## Worked Prompt

> Keep thinking steps on the left as the main sequence. Connect evidence to the action that produced it, route supported findings back to the current judgment, and keep unverified hypotheses on a separate branch. Emphasize the current path; reduce the visual weight of past connections.

The topology and visual hierarchy are more useful here than a request to add 3D or motion.
