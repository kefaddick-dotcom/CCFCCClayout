# Coast to Coast to Coast: online exhibition

A bilingual (EN/FR) virtual gallery for the **Canadian Crafts Federation / Fédération canadienne des métiers d'art (CCF/FCMA)**, bringing its pan-Canadian craft exhibition online after its run in Montréal, Ottawa and Vancouver.

**[View the live exhibition →](https://kefaddick-dotcom.github.io/CCFCCClayout/)**

![Exhibition landing page](.github/preview.jpg)

## What it does

- **Six gallery rooms** (North, West, Prairies, Central, Atlantic, Awards), each a perspective-correct room with artwork placed on the walls
- **Randomized artwork order** on each visit
- **Full English/French toggle** across every page
- About, Thank You and In-Person Gallery pages alongside the main exhibition

## How it's built

- One self-contained `index.html`: HTML, CSS and vanilla JavaScript with images and fonts embedded, so it deploys anywhere with zero dependencies
- Hosted on **GitHub Pages**
- Gallery room images generated with a reusable **Python/PIL** compositing workflow that maps flat artwork photos onto room walls in perspective

## Credits

Built by Kae Faddick as Admin and Data Intern at the CCF/FCMA (2026). Artwork and exhibition content belong to the participating artists and the CCF/FCMA.
