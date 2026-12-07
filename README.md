# Hollywood Cemetery — website

A static site for GitHub Pages. No build step: upload the folder as-is.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Find a Headstone | `find.html` (names weave, zoom view with photos and timeline ruler, map) |
| History | `history.html` |
| Testimonials | `testimonials.html` (layout ready; content to come) |
| Get Involved | `get-involved.html` |

Shared styles are in `assets/site.css`. `find.html` is self-contained, with its data, the lily print, Leaflet and the map built in.

## Publishing on GitHub Pages
1. Put every file and the `assets` folder at the top of the repository (or in `/docs`).
2. In the repository: Settings → Pages → Deploy from a branch → choose the branch and folder.
3. The site opens at `index.html`.

## Images
Page images currently load from the WordPress media library (`sites.gatech.edu/gtarchhollywood/files/2026/12/…`).
Headstone photos in the finder load from imgbb. If either is ever taken down, those images will disappear.
To make the site fully self-contained, save the images into `assets/images/` and change the addresses in the pages.

## Adding testimonials
Open `testimonials.html`. A comment there shows the two blocks to paste in, one for a photo and one for a classmate's note.
Replace the grey placeholder slots and the "In progress" box with them.

## History, 1900s
The 1900s section shows an "In progress" box. Replace it in `history.html` (look for `id="y1900"`) when the text is ready.
