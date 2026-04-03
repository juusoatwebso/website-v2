# Webso Website v2 — Project Context

## What this is
New website for **Webso**, a Finnish AI-native software engineering company. Bilingual (FI primary, EN secondary). Currently building the home page and sub-pages.

## Project location
- **Source**: `/webso-sivut-v2/webso-site/` — Next.js 16 app
- **Design docs**: `/webso-sivut-v2/manifest.md`, `site-structure.md`, `tone.md`
- **Style inspiration**: `/webso-sivut-v2/style_inspiration/` (5 screenshots)
- **Icon inspiration**: `/webso-sivut-v2/animated-icon-inspirations/` (isometric cube style references)
- **Assets**: `/webso-sivut-v2/assets/` — `hero.mp4`, `hero.png`, `BeVietnamPro-Variable.ttf`
- **Logo**: `/webso-sivut-v2/webso-logo.svg`

## Tech stack
- **Next.js 16.2.2** (App Router, Turbopack)
- **TypeScript** (strict)
- **Tailwind CSS v4** with custom `@theme inline` tokens
- **GSAP + ScrollTrigger** for scroll animations
- **Framer Motion** for component-level animations
- **next-intl** for FI/EN i18n (middleware-based, `[locale]` route segment)
- **Fonts**: Instrument Sans (primary), Geist Mono (secondary/mono)

## Design system

### Colors (3-color system)
- `#030407` — background (near-black with faint blue tint)
- `#FFFFFF` — text (at various opacities: 90/70/50/30/15/8/4)
- `#1560D4` — accent (used sparingly, ONE element per illustration; vivid electric blue)

### Typography
- **Instrument Sans**: all headings and body text. Bold weight, tight negative tracking (`-0.035em` to `-0.02em`) for headings.
- **Geist Mono**: tags, buttons, labels, timestamps. Always uppercase with `0.04-0.06em` tracking.
- Font sizes are bigger than typical — hero h1 is `clamp(2.25rem, 6vw, 4.5rem)`.

### Design language (Isidor.ai-inspired)
- **Hard corners everywhere** — no border-radius
- **Dashed wireframe** aesthetic on non-accent elements
- **Corner tick marks** (small lines extending from box corners)
- **Horizontal line dividers** between sections (animated scaleX on scroll)
- **Tags**: monospace uppercase pills with subtle border
- **Buttons**: split design with label + arrow box separated by dashed border
- **Restrained** — no glow, no glassmorphism, no blur. Premium comes from restraint.

### Animated illustrations
- Custom SVG React components in `/src/components/illustrations/`
- Each conceptually unique to what it represents (NOT all cubes)
- Wireframe elements at white 0.06–0.12 opacity
- ONE blue accent element (`#0844A1`) per illustration
- Framer Motion: fade-in on scroll, breathing pulse on accent, dashed lines draw themselves
- Skill file: `~/.claude/skills/webso-icon.md` — run `/webso-icon` to generate new ones

### Key UI patterns
- `.tag` / `.tag-accent` — monospace uppercase pill badges
- `.btn-primary` — white bg, black text, split arrow box
- `.btn-outline` — border only, white text, split arrow box
- `.corner-brackets` — CSS pseudo-element corner decorations
- `WaveCanvas` — Perlin noise wave animation with mouse interaction (hero + pre-footer)

## Content rules (from tone.md)
- Direct. Confident. Ambitious. Modern but not trendy.
- Short sentences. Active voice. First person plural ("Rakennamme").
- No buzzwords, no "digitaalinen transformaatio", no emojis, no exclamation marks.
- Use "AI-natiivi" not "AI-pohjainen". Use "tietojärjestelmä" not "digitaalinen ratkaisu".
- Finnish primary, English (American) secondary.

## Routes
| Route | Page |
|---|---|
| `/{locale}` | Home (hero + teaser sections) |
| `/{locale}/palvelut` | Services (full detail) |
| `/{locale}/yhteistyot` | Cases (full grid) |
| `/{locale}/meista` | About (story, values, team) |
| `/{locale}/ura` | Careers |
| `/{locale}/ota-yhteytta` | Contact (form + Pekka's info) |

## Images in `/public/images/`
- `hero.mp4` + `hero-poster.png` — hero video (cyan light trails on dark navy)
- `webso-logo.svg` — brand logo
- `cases/dieta-hero.webp`, `cases/bongariliitto-hero.webp`, `cases/dieta-detail.webp` — case photos from webso.fi
- `team/pekka.webp` — Pekka (CEO) photo from webso.fi
- `ura-team.jpg` — team/collaboration image

## Running
```bash
cd webso-site
npm run dev  # http://localhost:3000
```

## What's done
- Full home page with all sections: Nav, Hero (wave canvas + video poster), Lupaus (3 value props with unique illustrations), Palvelut (2 service pillars with illustrations), Yhteistyöt (case rows), Luvut (count-up numbers), Ura-nosto (career teaser), Yhteydenotto (contact form), Footer (wave canvas)
- 5 sub-pages: Palvelut, Yhteistyöt, Meistä, Ura, Ota yhteyttä
- FI/EN bilingual with next-intl
- Perlin noise wave canvas with mouse interaction
- 5 animated SVG illustrations

## What's NOT done yet
- Real case study detail pages (individual case routes)
- More team member photos (only Pekka currently)
- Real form submission (currently simulated)
- SEO meta tags per page
- Mobile polish (basic responsive done, needs fine-tuning)
- Preloader animation
- Text scramble/decode effects on hover
- Privacy policy page
