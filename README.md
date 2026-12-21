# Blogr Landing Page

A marketing landing page for a fictional publishing platform, built for the
[Frontend Mentor](https://www.frontendmentor.io?ref=challenge)
"Blogr landing page" challenge. It is the one repo in this set that uses a
CSS framework: Bootstrap 5.3.3 from the jsDelivr CDN, mainly for the navbar.

## Page sections

- **Header** — Bootstrap navbar (Product / Company / Connect dropdowns,
  Login, Sign Up, collapsible on mobile) over a red gradient with a pattern
  background, headline "A modern publishing platform", and
  "Start for Free" / "Learn More" buttons.
- **Designed for the future** — editor illustration beside
  "Introducing an extensible editor" and "Robust content management".
- **State of the Art Infrastructure** — phones illustration on a dark
  blue band.
- **Services** — laptop illustration beside "Free, open, simple" and
  "Powerful tooling".
- **Footer** — Product / Company / Connect link columns.

Links are placeholders (`href="#"`), the dropdown items are Bootstrap's
default sample text ("Action", "Another action", …), and the only
JavaScript is Bootstrap's bundle for the navbar/dropdown behaviour.

## Layout flow

```mermaid
flowchart TD
    A[Header: Bootstrap navbar + hero] --> B[Designed for the future]
    B --> C[Infrastructure band]
    C --> D[Services: laptop illustration + features]
    D --> E[Footer link columns]
```

## Tech stack

- HTML5
- Bootstrap 5.3.3 CSS + JS bundle via CDN (navbar, dropdowns, collapse)
- Custom CSS3 on top: custom properties for the red/blue palette,
  gradient header/footer bands, flexbox feature rows, pill buttons
  (`--border-radius: 50px`)
- SVG illustrations and background patterns in `images/`, with separate
  mobile/desktop illustration files

## Responsive behaviour

- Mobile-first stacked sections with mobile illustrations.
- At `min-width: 768px` feature sections become side-by-side flex rows;
  the navbar expands at Bootstrap's `lg` breakpoint (`992px`).

## Project structure

```text
.
├── index.html            # navbar, sections, footer
├── style.css             # palette, gradients, section layout
├── style-guide.md        # challenge colours and typography
├── images/               # illustrations, patterns, icons, logo
├── README-template.md    # original Frontend Mentor template
└── README.md
```

## How to run

No build step or dependencies (an internet connection is needed for the Bootstrap CDN).

```bash
# Option 1: open the file directly
open index.html        # macOS; use xdg-open on Linux / start on Windows

# Option 2: serve it locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What I practised

- Combining a framework navbar with fully custom section styling.
- Layering SVG pattern backgrounds over CSS gradients.
- Alternating illustration/text rows and a dark feature band.
- Overriding Bootstrap defaults with a custom-property palette.

## Attribution

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge). Coded by Lupo Oluwatobi.
The Blogr landing page design, copy, and starter assets come from that challenge; the HTML/CSS in this repo is my solution.
