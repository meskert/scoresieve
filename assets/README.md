# ScoreSieve — starter brand kit

This kit uses the selected note/lens concept: an eighth-note silhouette, staff lines, optical scan bar, six data tiles and blue capture corners. It does not use the double-S monogram.

## Assets
- `logos/*-light.png`: transparent assets for light surfaces, extracted from the supplied artwork.
- `logos/*-dark.png`: flat, recolored transparent versions for dark surfaces.
- `logos/*-flat.svg`: editable path-based reconstructions of the original artwork. The SVGs flatten the scan glow and fine image texture. The PNGs retain more of the original appearance.
- `icons/`: transparent square PNGs, light/dark app tiles and a multi-resolution Windows/browser ICO.
- `tokens/`: CSS custom properties, JSON color tokens and standalone Go constants (`package brand`).
- `reference/selected-logo.webp`: exact uploaded reference.
- `brand-board.png`: visual overview.

## Core colors
| Color | HEX | Usage |
|---|---|---|
| Ink | #2B2F33 | Logo and primary text |
| Optical blue | #246FAA | Primary action, focus and capture corners |
| Data blue | #95C6E7 | Extracted-data tiles and subtle accents |
| Scan blue | #8ACBF1 | Scan overlays and processing state |
| Paper | #F2F2F2 | Default light background |

Core colors use median RGB samples from solid areas of the supplied raster. They are normalized reference values, not a claim that every original pixel matches. Dark mode and semantic state colors are proposed additions. Use dark text on pale blues; do not use pale blues for small text on white.

## Integration
Copy `tokens/colors.css` into the UI and set `data-theme="dark"` on the document root for dark mode. Copy `tokens/colors.json` into a design-token workflow. Copy `tokens/colors.go` into a Go package directory named `brand` if native code needs the colors. Keep the CSS and Go constants synchronized with JSON.

Use `logo-horizontal-light.png` in the README or website header, `logo-stacked-light.png` for presentations, and `logo-mark-light.png` for profile images. Prefer the SVGs for scale-independent flat graphics. Use the appropriate dark variant on dark surfaces. Preserve the aspect ratio, allow clear space, and avoid arbitrary recoloring. At 16–32 px, the detailed source mark loses some detail; consider a dedicated simplified small-size mark later.

## Typography and licensing
The source wordmark is extracted/traced artwork; no font identity is assumed. Suggested UI font stack: system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif. No font files are included. Project code is intended for MIT licensing. Confirm the project owner's chosen policy for brand assets and trademarks before public distribution; this kit does not grant third-party trademark rights.
