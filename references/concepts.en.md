# Concepts and Forms: Pick the Page's Metaphor Before Its Style

English | [简体中文](concepts.md)

The page's *form* is a design decision that comes before color, type, and motion. The same content can live in different spatial metaphors. Before styling, choose what the page *is*, then make the interface obey that world. A style without a metaphor is how "AI-slop" pages are born; a metaphor without content is an empty gimmick.

## Theme → spatial metaphor

| Theme the user names | Strong metaphor (what the page IS) | Navigation becomes | Do not do |
| --- | --- | --- | --- |
| Pixel game, play, toy | **World-as-page**: the entire viewport is the game world; content is part of the level | A controllable character; the camera follows it | A small canvas "game" pinned above a normal scrolling page |
| Space, exploration, cosmos | Fly-through with **docking**: travel between bodies, settle to read | Drag to steer, wheel to fly, dock to read | Card menus of planets with a starfield wallpaper |
| Wuxia, literature, journey | **Cinematic scroll**: first-person walk along a path; panels appear as beats | Scroll progress drives the camera; text fades in per chapter | A slideshow with parallax decoration |
| Archive, editorial, research | **Quiet index**: no metaphor, or a light one (folders, shelves, records) | Direct list; hierarchy does the work | Fake editorial chrome, giant wordmarks, numbered volumes |
| Brand, product, mission control | **Monitor / console**: the site is the instrument panel of the product | Zones light up; one dominant signal | Neon everywhere; decoration that hides the data |

Pick the metaphor from the theme and the user task, then keep the whole page consistent with it. A pixel character must not share the page with a generic marketing hero; a docked planet must not reveal a card-menu.

## The world-as-page pattern (game theme)

When the theme is playful and the content is navigable prose, the strongest form is: **the site IS the game**.

1. **Actor-driven camera.** The mouse wheel does not scroll the document. It feeds intent to the character; the camera follows the character. Use a target-follow camera with damping (`τ ≈ 90–150 ms`, exponential), a **speed cap** so text stays readable while moving (try `≤ 220 px/s` of on-screen travel), and no easing under `prefers-reduced-motion`.
2. **Verticality replaces the scrollbar.** The character runs, jumps, and flies. Down-jump moves the view down; flying up moves it up. Gravity `g` in world px/s² (try `1600–2200`), jump velocity so the apex feels readable, and a **parachute**: once fall speed passes a threshold (try `> 420 px/s`), raise drag until the descent settles at a readable rate (tune so a text line stays on screen ~1.5–2 s).
3. **Content as collision geometry (diegetic UI).** Text blocks are real platforms in the world. Map each content element's bounding box into world coordinates; landing on a paragraph activates/highlights it. The character can stand on a heading, slide off a code block, open a panel by landing on it. Copy and headings stay semantic HTML (visible to screen readers) with the canvas world as the presentation layer.
4. **The page is one world, one canvas.** Background terrain, sky, parallax layers, and the character share one renderer. DOM sits on top for the actual text. One canvas, DPR capped at 2, paused when hidden.
5. **Escape hatches are part of the level design.** A visible "直接阅读 / skip" control; `Esc` at any time; keyboard fly/walk; all content reachable without playing; `prefers-reduced-motion` keeps movement but drops springs, parallax drift, and bobbing. The game must never trap scroll, focus, or the reading path.

## Before building, answer three questions in one sentence each

1. First frame: what does the visitor see and what is the first thing they can do?
2. Motion rule: what does the wheel/keys move — the page, the camera, or the character?
3. What is NOT in this world (card menus? marketing hero? normal scrolling)?

Write the answers into the README or the parameter card. If the three answers do not describe one coherent world, the metaphor is wrong, not the styling.

## Verified references

- World-as-page with a walkable character: the deliverable under `/Users/mac/Documents/pixel-guide/` started as a boxed-canvas attempt and was rejected for it — the anti-pattern is "a sprite pinned above a normal scrolling page". Use it as a caution.
- Cinematic scroll: the workshop's own exhibit `examples/playground/wulin-3d/` (scroll drives a first-person camera along a curve).
- Docking metaphor: `examples/playground/cosmic-drift/` (drag to steer, wheel to fly, dock to read).
