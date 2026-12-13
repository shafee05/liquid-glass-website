# Liquid Glass

**Glass that bends light.** An interactive liquid-glass website concept: grab the glass lens and drag it across a tropical scene — the backdrop bends and magnifies inside the lens as it moves, with a soft liquid squash while it travels.

![Liquid Glass screenshot](screenshot.png)

## Features

- **Draggable glass lens** — pointer/touch drag with live refraction: the scene inside the lens is magnified and offset so it appears to bend at the rim, plus specular highlights and inner shadow for depth.
- **Liquid motion** — the lens squashes slightly with drag velocity, like a droplet.
- **Working glass controls** — Clear / Tinted / Frosted segmented control changes the lens material, the Depth slider controls refraction strength, and the Refraction toggle turns the bending on and off.
- **Glass UI throughout** — pill navigation, control card and dock built with `backdrop-filter` blur, saturation and inset highlights over a photographic backdrop.
- **Mobile fit** — fluid responsive layout down to 360px phones: nav wraps, hero scales, control card and dock stack cleanly, no horizontal scroll, 44px+ tap targets, safe-area padding, and the lens drags by touch without scrolling the page.
- **Every button works** — Overview/Controls/Materials scroll and highlight, Get started demos the lens, Clear/Tinted/Frosted switch the finish, material chips apply presets, Search materials filters the chips live (Enter applies the first match), the Depth slider and Refraction toggle change the lens in real time.
- **Zero dependencies** — one HTML file, one backdrop image, no build step, no external requests.

## Run it

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

This is a static site — it deploys as-is on GitHub Pages (Settings → Pages → deploy from branch), Vercel, Netlify, or any static host. No build command needed; publish the repository root.

## How it works

The lens is a circular clipped element containing a second copy of the backdrop image. On every drag frame that inner copy is scaled up (magnification from the Depth slider) and translated opposite the lens position, so the scene inside stays registered with the scene outside while appearing bent and enlarged — a lightweight refraction simulation with pure CSS transforms, no WebGL required.

## Project structure

```
.
├── index.html          # the whole site (markup, styles, drag logic)
├── assets/
│   └── backdrop.jpg    # tropical backdrop photograph
├── screenshot.png      # preview image used above
├── LICENSE
└── README.md
```

## License

Copyright © 2026 Mohammad Shafee. All rights reserved. Personal viewing and learning use permitted; redistribution or commercial use requires permission. See [LICENSE](LICENSE).
