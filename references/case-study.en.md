# Case Studies: Extract a Reusable Mechanism

English | [简体中文](case-study.md)

Browse the [GSAP Showcase](https://gsap.com/showcase/) for comparable user goals and visual pacing. Use [Codrops](https://tympanus.net/codrops/) for implementation breakdowns. An observed effect does not prove which API produced it. Review normal speed, slow playback, reverse scroll, fast jumps, narrow layouts, and a still frame. Separate visual observations, techniques confirmed by the author, and results measured in your own project. Check licenses for code, typefaces, images, and brand assets separately.

**Reuse card:** Source and license; purpose; first, key, and resting frames; direction, rhythm, and layer relationships; inputs and mappings; implementation and resource cost; when not to use it; fallback and acceptance checks. Extract one mechanism you can test on its own and preserve the host page's hierarchy. Slow reveal may suit a product story, but not a frequently opened menu.

## Two Worked Examples

- [Bruno Simon: Scroll-Based Three.js Animation](https://tympanus.net/codrops/2022/01/05/crafting-scroll-based-animations-in-three-js/): HTML keeps native scrolling. Scroll moves the camera; pointer parallax is a small offset on a separate camera group; section changes trigger separate motion. Begin with a static text and image layout. Try CSS for a comparable difference in layer speeds before adopting 3D. Check current library APIs rather than copying the old setup.
- [ToyFight: INK Games](https://tympanus.net/codrops/2025/11/21/one-canvas-to-rule-them-all-how-ink-games-new-site-handles-complex-3d/): CSS supplies shallow perspective; true 3D views use a shared canvas and scissor regions, rendering as needed. Confirm the need for multiple 3D views first. Measure canvas coverage and check scroll synchronization and clipping. Static cards need no canvas.

## Icons

Reuse the project's icon library first. For a concept it cannot express, [IconMCP](https://iconmcp.com/agents) can search by meaning and return SVG. Use only configured read tools, such as `search_icons` and `get_icon`; no write access is needed. Check the asset [license](https://iconmcp.com/licence) and retain the required notices. Store reviewed assets locally and never inject unreviewed remote SVG as HTML. Check `viewBox`, optical alignment, stroke width, contrast in dark mode, and the button's accessible name. Treat the icon service as a design-time tool.
