# Ayush Prasad: Personal Portfolio

This is my personal portfolio built with plain HTML, CSS and JavaScript. It mixes a neo-brutalist layout (bold ink borders, hard drop shadows) with anime and manga touches, and includes a couple of small canvas games. No frameworks, no build step.

## What's on the page

### Intro animation
The site opens with a pixel-art clip of the seven dragon balls summoning Shenron (`assets/intro.png`, an animated PNG of about 6 seconds). It fills the whole screen (on phones the sides are cropped), and an anime-style subtitle, "Welcome!", fades in under Shenron. Click, tap or press any key to skip. It plays once per browser session and is skipped for visitors who prefer reduced motion.

### Header
A canvas night sky with a big orange moon, scrolling mountain ridges and kid Goku flying across on the Nimbus cloud.

### Home
- **Headline and intro:** "Data Analyst, with a psychology background" in tilted, comic-style 3D lettering, and a short description, on a navy night sky with stippled clouds along the bottom (`assets/hero-clouds-tile.jpg`).
- **Buttons:** *View my work* (jumps to the projects) and *Download resume* (downloads `assets/AyushCV.pdf`).
- **Connect with me:** GitHub, LinkedIn and email. LinkedIn and email use pop-art pictures (`assets/linkedin-pop.svg`, `assets/email-mailbox.jpg`). Clicking the mailbox copies the email address.
- **Photo:** `assets/ayush.jpg` in a frame with a lime offset backdrop. A purple code-style card over the photo lists the skills (Python, R, SQL, Power BI, Excel). Both lift and animate gently on hover.
- **Painting:** a painted street under a swirling spiral cloud (`assets/buildings-clouds.jpg`) with wavy, hand-drawn edges. On hover, the clouds in the swirl turn and follow the cursor while the rest of the painting stays still.

### Projects
- **Background:** a Planet Namek landscape (`assets/namek.jpg`).
- **Heading:** a manga panel of Goku charging a ball of energy (`assets/goku.webp`), with "MY PROJECTS" in pixel lettering inside the ball. The ball glows and pulses on hover.
- **Featured projects carousel:** one project at a time inside a panel with a wavy outline. Use the arrows, the dots, the arrow keys, or swipe on a phone. Each project is styled like a manga chapter page: chapter header, comic title, the illustration on speed lines with a sound effect, the description in a speech bubble, and the tech stack in a caption panel.
  - E-commerce SQL Analysis (`assets/sql-illustration.svg`)
  - Bike Sharing Demand Analysis (`assets/bike-illustration.svg`)
  - NBA Injury Analysis (`assets/excel-illustration.svg`)
  - Transaction Monitoring Pipeline, in progress (`assets/tsql-illustration.svg`)

### Games ("Games if you're bored")
- **Dino runner:** an endless runner. Press Space, Up Arrow or tap to jump.
- **Rock skipping:** a pen-and-ink wasteland scene where a small robot throws stones across a lake. Click or press Space to throw. It skips 1–10 times and remembers your best score.

### Throughout
- Custom follow cursor, scroll progress bar and scroll-triggered reveals.
- Wavy edges between sections so it reads like a collage.
- Layouts adapt from wide desktop screens down to phones.
- Reduced-motion preferences and touch devices are respected: animations are toned down or switched off.

## Folder structure

```text
personal_website/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    ├── AyushCV.pdf            resume (Download resume button)
    ├── ayush.jpg              photo
    ├── bike-illustration.svg  project artwork
    ├── buildings-clouds.jpg   swirling-cloud painting
    ├── email-mailbox.jpg      email link picture
    ├── excel-illustration.svg project artwork
    ├── goku.webp              projects heading panel
    ├── hero-clouds-tile.jpg   home background clouds
    ├── intro.png              dragon ball intro animation
    ├── linkedin-pop.svg       LinkedIn link picture
    ├── namek.jpg              projects background
    ├── og-image.jpg           link preview picture (1200×630 crop of the photo)
    ├── sql-illustration.svg   project artwork
    └── tsql-illustration.svg  project artwork
```

## Running it locally

You only need a web browser. Optionally, use VS Code with the **Live Server** extension for a preview that refreshes as you save.

1. Open the project folder in VS Code.
2. Open `index.html` in your browser, or right-click it and choose **Open with Live Server**.

No install command or build step is required. The fonts load from Google Fonts (DM Sans, Anton, Ubuntu, Syne, Space Mono, Archivo Black, Bangers, Press Start 2P, Comic Neue, Patrick Hand and Fraunces), so an internet connection is needed for them. Fallback fonts are used otherwise.

## Where to change things

| What | Where |
| --- | --- |
| Headline and description | `index.html`, inside `<div class="intro">` |
| Intro subtitle | Text: `index.html`, `intro-caption`. Timing: `script.js`, the "Dragon ball intro" block |
| Link preview (title, description, picture) | `index.html`, the `og:` and `twitter:` tags. The picture is `assets/og-image.jpg`, a separate file, so update it too if you change your photo |
| GitHub, LinkedIn and email links | `index.html`, inside `<ul class="intro-connect">` |
| Skills card | `index.html`, inside `<div class="intro-code">` |
| Photo | Replace `assets/ayush.jpg` (keep the filename) |
| Resume | Replace `assets/AyushCV.pdf` (keep the filename) |
| Projects | `index.html`, the `<article class="fp-card manga">` blocks. Each has a chapter number, title, sound effect (`mg-sfx`), description, tags and GitHub links. The accent colour is the `--frame` value on the article. The dots are created automatically, but update the "1 of 4" text in each `aria-label` if you add or remove a project. |
| "View all projects" link | `index.html`, the `fp-all` link |
| Position of "MY PROJECTS" in the energy ball | `styles.css`, the `.goku-title` rule (`left` and `top`) |
| Colours | CSS variables at the top of `styles.css` |
| Wavy outline on the projects panel | `script.js`, the "Featured projects panel" block (`A` sets the wave height, `P0` the wave length) |
| Games | `script.js`, the "Dino runner" and "Rock skipping" blocks |

Project links currently point to:

- `https://github.com/Ayush134vbt/ecommerce_sql_analysis`
- `https://github.com/Ayush134vbt/bike_sharing_demand_analysis`
- `https://github.com/Ayush134vbt/nba_injuries_2010-2020`
- `https://github.com/Ayush134vbt/fiu_transaction_monitoring-`

## Publishing

The site is hosted on Cloudflare at https://itsme.ayushprasad.workers.dev/. It's static, so it needs no framework or build step.

The link preview tags in `index.html` use that full address, so update `og:url` and `og:image` if it changes.
