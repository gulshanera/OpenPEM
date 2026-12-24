# OpenPEM website

Source for **[openpem.com](https://openpem.com)**, the product site for the open-source Personal Exposure Monitor (PEM) family by Dr. Gulshan Kumar, IIT Delhi.

Static site served by GitHub Pages (no build step). Edit `index.html` and push to `main`.

The site presents the three versions shown on [gulshanera.in/design.html](https://gulshanera.in/design.html):

| Section | Version | Image prefix |
|---|---|---|
| `#clip` | Clip · Vyoman V1.4 (SEN6x, clip-on / wall-mount) | `assets/img/v/clip_*` |
| `#handheld` | Handheld · SEN6x e-paper (DS3231) | `assets/img/v/eink_*` |
| `#co2` | CO₂ · SCD30 edition | `assets/img/v/scd30_*` |

- `index.html`: the whole site (HTML, CSS and JS in one file). Colourways and viewer tabs are defined in the `CW` and `VIEWS` arrays at the bottom.
- `assets/img/hero-trio*.webp`: three-version hero, rendered in Blender Cycles from the family .blend files (script `hero_trio.py` in `Documents/Hardware_Design_Library/00_Family_and_Portfolio/OpenPEM_hero_work` on the design machine; full-res PNG in `00_Family_and_Portfolio/Renders/OpenPEM_hero`).
- `assets/img/v/`: product renders, same set as the portfolio site.
- `assets/img/field-*.webp`, `exposure-map.webp`: field photos of earlier units (EXIF/GPS stripped).
- Older renders from the 2026 single-shell redesign (`render-*`, `front-*`) are kept in the repo but no longer used.
- `CNAME`: custom domain.
