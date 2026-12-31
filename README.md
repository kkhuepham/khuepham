# Khue Pham

A static portfolio built with HTML and CSS. The four pages share a stylesheet and use relative URLs, so the site can be served at a domain root or in a project directory.

## Local preview

From the repository root, run `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000/). No package installation or build step is required.

## Editing

- Edit `index.html`, `about/index.html`, `work/index.html`, or `creative/index.html` to update page content.
- The base rules in `styles.css` define the desktop composition. The tablet rules apply below 1200px, and the phone rules below 810px. The original canvas widths are 1200, 810 and 390px.
- The original photographs, textures, artwork and screenshots live in `assets/`. The fixed backgrounds use a masked screen blend. The About page layers the tray and paper separately from its selectable text.
- The site serves Instrument Serif, Monsieur La Doulaise and Inter locally. Their Open Font Licenses are in `assets/licenses/`. The navigation uses system Arial with a sans-serif fallback.
