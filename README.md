# Aldovia flag and map

Print-ready recreations of the map and the flag of Aldovia, the fictional kingdom in Netflix's *A Christmas Prince* films.

![The recreated map](map-preview.jpg)

## The map

The map on the palace wall in *A Christmas Prince: The Royal Baby* is an antique map: Abraham Ortelius, *Europam sive Celticam veterem* (Antwerp, 1595), a map of ancient Europe from his *Parergon*. Two details identify that plate. The strapwork cartouche at lower right reads "Cum privilegio decennali ... 1595", and the word "Oriens" runs down the right border. The subsequent Hondius/Jansson re-engraving, which most modern prints copy, does not have these two details.

The set dressers erased some of the plate's lettering (SCYTHIA, DACIA, GEPIDIA and other names) and painted Aldovia, Belgravia and Penglia over eastern Europe. Each country got a watercolor wash with a darker border line. Nobody sells that version, so this repo rebuilds it:

- The base is the Bibliothèque nationale de France scan of the 1595 plate (8687 x 6505 px, public domain, from Wikimedia Commons).
- The film frames were registered to the scan (SIFT features, a homography, then optical flow). The country borders were traced from the registered frames.
- The wash and line colors were fitted to the film. The fit removes the film's color grade. It also corrects for the film's blur and its higher contrast near paper white.
- The names are set in Cinzel. Their size, letter spacing, weight and position were fitted to the film. ALDOVIA sits 52 px right of the fitted position, because at the fitted position a river line runs through its first A.
- Lettering that the film does not show (for example "Tibiscus flu." and "Zarmygetusa") was removed from the plate.

| File | Use |
| --- | --- |
| `christmas-prince-map-colored.svg` | Master file: the painted raster with the names as vector outlines (15 MB) |
| `christmas-prince-map-colored-print-24x18.jpg` | 24 x 18 in print, 5933 x 4450 px, 247 dpi |
| `christmas-prince-map-colored-print-48x36.jpg` | 48 x 36 in poster, 7200 x 5400 px, 150 dpi (Lanczos upscale, names rendered at full size) |
| `film-frames/` | The screen grabs of the map from the film, for comparison |

The SVG is larger than the 10 MB limit of librsvg and libxml2. To change it to a raster with those tools, use their unlimited option (`rsvg-convert --unlimited`). For a print service, upload the JPG.

The vertical tone step near the center of the map is the fold of the 1595 atlas page. It is in the source scan for the full height of the map.

## The flag

A vertical triband of pine green (`#1A4D2E`), white and pine green, with the royal arms in the white band.

| File | Use |
| --- | --- |
| `aldovia-flag-5x3.svg`, `.png` | Standard 5:3 flag |
| `aldovia-flag-3x2.svg`, `.png` | 3:2 flag, arms at 90% of the width of the white band |
| `aldovia-flag-3x2-print-3600px.png` | 3:2 flag at 3600 px wide, for print |
| `aldovia-coat-of-arms.svg`, `.png` | The arms alone |

No public vector file of the flag existed. The arms were traced from the product mockup of a commercial reproduction, then the outer bands were changed to a deeper pine green.

## Sources and credits

- Base map: Abraham Ortelius, *Europam sive Celticam veterem*, 1595. Scan by the Bibliothèque nationale de France (`btv1b53211470t`), public domain.
- Lettering: [Cinzel](https://github.com/NDISCOVER/Cinzel), SIL Open Font License.
- *A Christmas Prince* and its frames belong to Netflix. The frames are here for comparison only. This is a fan project with no connection to Netflix.
