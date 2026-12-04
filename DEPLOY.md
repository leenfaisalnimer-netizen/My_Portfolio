# Deploying the portfolio

## How it works

| Branch | Role |
|---|---|
| `claude/busy-mayer-dyvdb3` | Working branch. Changes land here first for review. Nothing here is public. |
| `main` | Live branch. Every push to `main` publishes the site automatically. |

`.github/workflows/deploy-pages.yml` publishes only the public site files:
`index.html`, `style.css`, `script.js` and `assets/` (plus `CNAME` if present).
`BUILD-PLAN.md`, `DEPLOY.md` and `Media/` are not published.

**Temporary URL:** https://leenfaisalnimer-netizen.github.io/My_Portfolio/

## Update workflow

1. Changes are made on the working branch.
2. Leen reviews and approves.
3. The working branch is merged into `main`, which deploys automatically.
4. The live URL is tested and confirmed.

## One-time setup (GitHub)

Repository → **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Connecting a custom domain later (no rebuild)

All asset paths are relative, so the site works on any domain or subpath.

1. Buy the domain.
2. Repository → **Settings → Pages → Custom domain** → enter it (e.g. `leennimer.com`) and save.
3. At the domain's DNS provider add:
   - Apex domain: four `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: a `CNAME` record to `leenfaisalnimer-netizen.github.io`
4. Tick **Enforce HTTPS** once the certificate is issued.
5. In `index.html`, replace `https://leenfaisalnimer-netizen.github.io/My_Portfolio/` in the three social-preview tags (`og:url`, `og:image`, `twitter:image`) with the new domain.

If the domain is later hosted on Hostinger instead, upload the same four items
(`index.html`, `style.css`, `script.js`, `assets/`) to `public_html`; nothing else changes.

## Adding the generated videos later

Put the encoded clips and posters in `assets/video/` (names and ffmpeg steps in
`BUILD-PLAN.md` §5.5), then set `data-ready="true"` on the three `data-scene`
blocks in `index.html`. Until then the designed placeholders stay in place.

## Project pages and media

Each project has its own page in `work/<project>.html` and a media folder in
`assets/work/<project>/`.

- **Card preview and page cover:** replace `assets/work/<project>/cover.jpg`
  (1600 × 1000) with your own image. Keep the file name and nothing else changes.
- **Videos and pictures:** put the files in the same folder, then open the
  project page and replace a dashed placeholder in the Gallery section. Ready-to-copy
  snippets for a video and an image are in a comment just above the gallery.
  Images open full screen when clicked.
- **Details for the smaller projects:** replace the `[PROJECT DETAILS: …]`
  placeholder with The need / What I did / Result / Limit rows, copying the
  layout used on the six featured project pages.

## Certificates & credentials

The section reuses the old "How I work" scroll mechanics (pinned, horizontal on
desktop; a swipe row on tablet and mobile). Each card in `index.html` carries
`data-cert="C1"` … `data-cert="C16"`, matching the originals in `Media/`
(C15 is the file named `CamScanner 09-11-2026 11.45_4.jpg.jpeg`).

Web copies live in `assets/certs/`: `c<N>-900.jpg` for the card and
`c<N>-2000.jpg` for the full-screen view. To add a certificate, copy one `<li class="stage cert">`
block, point it at the new images and update its name; the scroll distance adapts automatically.

## Activities

Each activity has a page in `activities/<activity>.html` and photos in
`assets/activities/<activity>/`: `N.webp` (full size, opens in the viewer),
`N-900.webp` (gallery) and `cover.webp` (home-page card and page cover).

- **Add details:** replace the `[ACTIVITY DETAILS: …]` placeholder on the page
  (and `[YEAR]` / `[YOUR ROLE]` where shown).
- **Add photos:** put the files in the activity's folder and copy one
  `<figure class="media">` line in the Gallery section.

## References

The References section in `index.html` lists LinkedIn recommendations, quoted
verbatim, as beige cards (two per view on desktop, one on mobile). To add one,
copy an `<li class="rcard">` block and change the initials, quote, name, LinkedIn
URL, role and relationship. The arrows adapt to the number of cards.

## Skill icons

Each skill row shows a small icon from `assets/icons/skills/`. Technology logos
come from Devicon (MIT licence, `LICENSE-devicon.txt`); the logos remain the
trademarks of their owners. Skills without a logo (for example Requirements,
UML, Scrum, Power BI, DAX, PyGAD and the AWS service areas) use simple drawn
icons in the site's palette. To change an icon, replace the SVG file or point the
row's `<img>` at another file.

## Skill rings

Skills show as progress rings grouped in category cards. Levels map to
percentages: Familiar 40, Working 60, Proficient 80, Advanced 90 (Arabic is
Native, 100). To change one, edit the ring's `data-pct`, its `--o` value
(251.33 x (1 - pct/100)), the number in `data-count-to` and the level text.
