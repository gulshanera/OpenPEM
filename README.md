# OpenPEM website

Source for **[openpem.com](https://openpem.com)**, the product site for the open-source Personal Exposure Monitor (PEM) by Dr. Gulshan Kumar, IIT Delhi.

Static site served by GitHub Pages (no build step). Edit `index.html` and push to `main`.

- `index.html`: the whole site (HTML, CSS and JS in one file)
- `assets/img/`: Blender Cycles (GPU) renders of the PEM enclosure CAD (`CAD/SEN66_2500mah`) with SEN6x, SPS30 and SCD30 face plates, plus field photos (EXIF/GPS stripped)
- Render pipeline (scene builder, face-plate CAD script, screen textures) lives outside this repo in `Documents/OpenPEM_renders` on the design machine
- `assets/fonts/`: DSEG7 seven-segment font (SIL OFL 1.1) used for the e-paper screen preview
- `CNAME`: custom domain

Sensor variants and their parameters are defined in the `SENSORS` array near the bottom of `index.html`.
