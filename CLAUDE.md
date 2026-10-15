# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-page CV/landing page for Andreas Lang, an IT support specialist (IT-tukiasiantuntija) seeking a Service Desk / Helpdesk role in Helsinki. Built as a static HTML file, no build step required.

## Architecture

- **Single file**: `index.html` — all markup, styles, and structure
- **No build process**: Pure HTML/CSS, open directly in browser (`file://`)
- **Assets**: `Kuvat/Andy_Pikku.jpg` — circular profile photo in the hero section
- **External dependency**: Font Awesome 6.4.0 CDN for icons

## Page Structure

```
.container (max-width: 920px, centered)
├── section.hero          — profile photo + name + tagline + CTA buttons
├── main
│   ├── div.intro         — "Kuka olen" bio block (left-bordered card)
│   ├── section.section   — "Mitä osaan" skills (.skills-grid > .skill-card ×4)
│   ├── section.section   — "Työkokemus" (.experience-item ×3)
│   ├── section.section   — "Koulutus" (.education-list > .education-item ×3)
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

- **Personal info**: Update `.hero` section and `footer` contact links (email, phone, LinkedIn, GitHub)
- **Skills**: Edit `ul` lists inside `.skill-card` divs; badges use `.badge` span
- **Experience**: Each job is an `.experience-item`; the italic hint line uses `.learning`
- **Education**: Each entry is an `.education-item` with `i` icon + `.edu-content`
- **Why-me cards**: `.why-card` inside `.why-grid` (2-column on desktop, 1 on mobile)
- **Profile photo**: replace `Kuvat/Andy_Pikku.jpg`; displayed at 150px circle in hero
- **Colors**: search hex codes to maintain consistency; primary is always `#0078D4`

## Testing

Open `index.html` directly in a browser. Test at 1200px+ (desktop), 768px (tablet), 480px (phone) using DevTools device emulation. No server required.
