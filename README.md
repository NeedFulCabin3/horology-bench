# horology-bench

A single-file browser archive for indexing historical mechanical watch calibres, simulating escapement beat rates, and recording bench inspection notes—all without a build step, bundler, or backend server.

Built originally as Practical No. 10, this project skips generic dashboard templates in favor of a broadsheet layout modeled after printed archival ledgers: warm paper tones (`#EFECE4`), sharp `0px` corners, flat ink rules (`#1C1B18`), and tabular monospace figures.

---

## How it Works

Everything runs inside `index.html`. When the page loads, it hydrates eight hardcoded mechanical calibres (spanning 1942 to 1992) into the DOM, flashes a brief flat skeleton loader, and attaches event listeners for search, category filtering, and column sorting.

Clicking a row opens a specimen dossier modal where you can bookmark calibres to a reading list. Below the table, a `requestAnimationFrame` loop drives a vector balance wheel whose oscillation speed matches the selected frequency (`18,000` to `36,000` vph). Every bookmark and service log entry writes straight to browser `localStorage` under keys prefixed with `calibre_ledger_`.

---

## Key Features

* **Live Masthead Clock:** Displays a ticking UTC clock along the broadsheet header.
* **Search, Filter & Sort:** Filter specimens by Chronograph, Diver, Field, or Dress, search by reference or origin, and click any column header to toggle ascending or descending order.
* **Specimen Dossiers & Reading List:** Inspect jewel counts, diameters, power reserves, and archival notes in a sharp-edged modal. Bookmarking syncs live with the navigation counter and header metrics.
* **Balance-Wheel Beat Lab:** Toggle between four standard beat rates (`18,000`, `21,600`, `28,800`, `36,000` vph) and adjust daily rate deviation (`-30` to `+30` sec/day via slider or up to `±120` via number input) to see Hertz, beats per second, tick interval in milliseconds, weekly/monthly drift, and COSC tolerance status.
* **Bench Inspection Log:** Add service notes with inline field validation (reference length, classification selection, and minimum 10-character observation). Includes a one-click reset to default seed entries.
* **Colophon & Policy Modals:** Footer triggers open local Terms of Service and Privacy Policy sheets noting zero remote data collection.

---

## Tech Stack Breakdown

* **Markup:** HTML5 structure (`header`, `nav`, `section`, `aside`, `article`, `footer`, and ARIA attributes for modals and live form status).
* **Styling:** Custom properties (variables) for palette and typography, Grid and Flexbox layouts, and flat hairline borders.
* **Logic:** Browser JavaScript (IIFE-scoped, `'use strict'`) handling DOM rendering, array sorting/filtering, HTML escaping against XSS, `requestAnimationFrame` SVG rotation, and `localStorage` persistence.
* **Typography:** Google Fonts (`Playfair Display`, `Source Serif 4`, and `IBM Plex Mono`).

---

## Prerequisites & Quick Start

You don't need Node.js, npm, or a local server. Just a modern web browser.

### Option A: Run Straight from the Browser (GitHub Codespaces)
1. Click the green **Code** button on this repository page.
2. Switch to the **Codespaces** tab and click **Create codespace on main**.
3. Once the editor loads, install the **Live Server** extension or open `index.html` with the built-in preview to inspect and edit the file directly in the browser.

### Option B: Local Setup
1. Click **Code → Download ZIP** and extract the archive (or clone the repo if you use Git locally).
2. Double-click `index.html` to open it in Chrome, Firefox, Edge, or Safari.

---

## Repository Structure

```text
horology-bench/
├── .github/
│   └── workflows/
│       └── validate-html.yml   # Automated HTML syntax & structure check on push
├── .gitignore                  # Keeps OS junk and editor temp files out of commits
├── LICENSE                     # MIT open-source license
├── README.md                   # Project documentation (you're reading it)
└── index.html                  # Complete app: markup, styles, dataset, and logic
```

## Roadmap

**[ ] CSV / JSON Export:** Add a button in the Bench Inspection Log to download recorded entries as a local file.

**[ ] Custom Specimen Entry:** Allow users to add new calibres to the ledger table alongside the default eight[cite: 2].

**[ ] Beat Error Simulation:** Add a toggle in the Calibre Lab to visualize asymmetric lift angles on the balance wheel[cite: 2].

**[ ] Keyboard Shortcuts:** Wire / to focus the ledger search bar and arrow keys to step through table rows.