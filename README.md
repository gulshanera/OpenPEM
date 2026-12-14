# OpenPEM website

Source for **[openpem.com](https://openpem.com)**, the product site for the open-source Personal Exposure Monitor (PEM) by Dr. Gulshan Kumar, IIT Delhi.

Static site served by GitHub Pages (no build step). Edit `index.html` and push to `main`.

- `index.html`: the whole site (HTML, CSS and JS in one file)
- `assets/img/`: Blender Cycles renders made from the PEM enclosure CAD (`CAD/SEN66_2500mah`), plus field photos
- `assets/fonts/`: DSEG7 seven-segment font (SIL OFL 1.1) used for the e-paper screen preview
- `CNAME`: custom domain

Sensor variants and their parameters are defined in the `SENSORS` array near the bottom of `index.html`.
