# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-page CV/landing page (andynserveri.fi) for Andreas Lang, an ICT engineer seeking a junior software tester (ohjelmistotestaaja) or IT support (IT-tukihenkilö) role in the Helsinki area or remotely. Page content is in Finnish. Built as a static HTML file, no build step required.

## Architecture

- **Single file**: `index.html` — all markup, styles, and structure
- **No build process**: Pure HTML/CSS, open directly in browser (`file://`)
- **Assets**: `Kuvat/Andy_Pikku.jpg` — circular profile photo in the hero section
- **External dependency**: Font Awesome 6.4.0 CDN for icons
- **Separate page**: `portfolio/manual-testing-login.html` (and `.md`) — manual testing sample, not linked from `index.html`

## Page Structure

```
.container (max-width: 920px, centered)
├── section.hero          — profile photo + name + tagline + CTA buttons
├── main
│   ├── div.intro         — "Kuka olen" bio block (left-bordered card)
│   ├── section.section   — "Mitä osaan" skills (.skills-grid > .skill-card ×3, testing card is .wide)
│   ├── section.section   — "Työkokemus" (.experience-item ×3)
│   ├── section.section   — "Testausprojektit" (.project-grid > .project-card ×3)
│   ├── section.section   — "Koulutus" (.education-list > .education-item ×2)
│   └── section.section   — "Miksi juuri minut?" (.why-grid > .why-card ×4)
└── footer                — CTA + contact links + footer buttons
```

## Styling

- **Brand color**: `#0078D4` (Microsoft blue) — hero gradient `#0078D4` → `#005a9e`
- **Background**: `#f8fafc` for cards; `#f0f4f8` for page body
- **Text**: `#1a202c` (dark), `#4a5568` (secondary), `#718096` (muted)
- **Footer**: dark gradient `#1a202c` → `#2d3748`
- **Breakpoints**: 768px (tablet, single-column grids) and 480px (phone, stacked buttons)

## Making Changes

- **Personal info**: Update `.hero` section and `footer` contact links (email, LinkedIn, GitHub; no phone number is shown)
- **Skills**: Edit `ul` lists inside `.skill-card` divs
- **Experience**: Each job is an `.experience-item`; the italic hint line uses `.learning`
- **Test projects**: Each project is a `.project-card` with an icon heading, a short `p` and a GitHub link
- **Education**: Each entry is an `.education-item` with `i` icon + `.edu-content`
- **Why-me cards**: `.why-card` inside `.why-grid` (2-column on desktop, 1 on mobile)
- **Profile photo**: replace `Kuvat/Andy_Pikku.jpg`; displayed at 150px circle in hero
- **Colors**: search hex codes to maintain consistency; primary is always `#0078D4`

## Content Rules

- Do not invent skills, numbers or experience
- CGI Suomi Oy may be named as the employer, but never name the client or project
- Spell the tool name `Xray`, not `X-ray`

## Testing

Open `index.html` directly in a browser. Test at 1200px+ (desktop), 768px (tablet), 480px (phone) using DevTools device emulation. No server required.
