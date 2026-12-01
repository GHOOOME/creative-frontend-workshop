# Liquid Glass

[简体中文](liquid-glass.md) | English

A "thick glass" material for cards, players, search bars, toolbars, and floating panels that sit over images, video, or busy backgrounds. Plain frosted glass (a single `backdrop-filter: blur()`) blurs text into busy scenes, goes gray in dark mode, and reads as a sticker. Liquid glass fixes all three with a six-layer composite and background-adaptive tinting.

Source: [Liquid Glass UI material](https://mp.weixin.qq.com/s/1R6safQ4BjcZ1fvNlOFICA) (Lumno's practice and debug baselines). The numbers are starting points and have not been reproduced locally — run the acceptance checks at the bottom before shipping.

## Six layers, bottom to top

1. **Shadow**: a restrained lift that separates glass from background.
2. **Light blur and lift**: `blur(2px)` with raised saturation and brightness, so color comes from behind instead of turning milky.
3. **Rim lens (the core)**: an SVG displacement map bends the background inward at the rim, keeps the center flat, and adds ±15% dispersion for prismatic thickness.
4. **Adaptive tint mask**: opacity rises with background busyness to protect readability.
5. **Edge highlight**: top-left and bottom-right highlights plus an inner contour light for a solid rim.
6. **Ink blending**: no hard black or white; light glass uses `multiply`, dark glass uses `plus-lighter`.

## Baseline values

| | Light glass | Dark glass |
| --- | --- | --- |
| Tint | white 6–22% | rgb(20 20 24) 16–38% |
| Filter | blur(2px) saturate(180%) brightness(1.06) | blur(2px) saturate(160%) brightness(0.8) |
| Edge | inset white lines 1.5px 95%/55% + 0.5px outline + shadow | same shape at ~1/3 strength, darker outline |
| Ink | black 86% primary, rgb(60 60 67) 70% secondary, `multiply` | white 94%, rgb(235 235 245) 64%, `plus-lighter` |

Lens: rim width 44px (`min(44px, short side / 3.5)`, never under 4px); a point at distance d from the edge looks inward by `1.1 × rim × (1 − d/rim)^2.6`; dispersion splits three channels (red +15%, blue −15%).

## Adaptation

- Sample the background on a 5×3 grid, drop the two darkest and two brightest points, average the rest. Luminance `(0.299R+0.587G+0.114B)/255`; texture = brightest − darkest.
- In light mode, switch to light text when luminance < 0.5; keep ink within ±0.05 to avoid flicker; sibling surfaces in one row share one decision. Dark mode always uses light text.
- Density = `0.55 × proximity to the ink's brightness + 0.7 × texture + 0.3 × chroma`; kept saturation = `1 − 0.75 × chroma`, at least 0.45.
- Resample when the background, theme, or position changes; remember the last ink for the next load.

## Browser and performance edges

- **Only Chromium renders `backdrop-filter: url(#filter)`.** Do not trust `CSS.supports('backdrop-filter','url(#a)')` alone: Firefox and WebKit also return true, but Firefox parses without drawing and Safari does not support `url()` glass at all. Combine it with an engine check (Gecko or WebKit without Chrome/Edge/Opera → CSS-only fallback). Verified in the MĒRIDIAN liquid glass build.
- Wait for the map image to decode before pointing a surface at the filter; give every filter a unique id and `<svg>`; build maps once per radius/rim width, and move (not rebuild) them on resize.
- **Skip** surfaces under 32px and surfaces with `will-change` or their own compositing layer (menus, animated panels), where Chrome draws the map instead of the bent backdrop.
- If the background is unreadable (live video, cross-origin), use the theme ink and the dense tint.

## Accessibility and delivery

- Verify contrast on the busiest and darkest allowed backgrounds; raise density, never the ink's opacity.
- Under `prefers-reduced-transparency` and forced colors, fall back to a solid surface in the same tint at full opacity. Keep focus rings, disabled states, and error colors as they are.
- Deliver as: first the list of surfaces to convert, which get the lens and dispersion, which stay solid and why; then the tokens, the lens helper and the two tint settings; the change touches only `background / backdrop-filter / box-shadow / color` and the color tokens — no layout, radii, fonts, or copy changes.

## Acceptance checklist (before shipping)

- [ ] Chromium renders all six layers; Firefox/Safari show CSS-only glass with readable text
- [ ] One frame each over the busiest and darkest allowed backgrounds: contrast passes, no flicker (ink within ±0.05)
- [ ] Surfaces under 32px and composited layers confirmed to skip the lens
- [ ] Reduced transparency and forced colors fall back to solid
- [ ] Performance: scroll resampling is throttled; displacement maps are reused per radius, never rebuilt on resize
