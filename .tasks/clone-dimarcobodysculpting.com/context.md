# Website Clone Task — DiMarco Body Sculpting & Aesthetics

**Target URL:** https://dimarcobodysculpting.com/
**Project Type:** Astro SSG + Tailwind CSS
**Output:** src/pages/index.astro (single file, NOT React)
**Created:** 2026-04-18
**Status:** Ready for Implementation

---

## Design Identity

**Dark luxury aesthetic.** Black backgrounds, gold/bronze accents, white serif typography. Upscale medical spa vibe. Body photography is tasteful but bold.

---

## Colors (Exact)

| Role | Hex | RGB |
|---|---|---|
| Background (dark) | `#141414` | rgb(20, 20, 20) |
| Background (body) | `#2a2a2a` | rgb(42, 42, 42) |
| Background (light) | `#f2f2f2` | rgb(242, 242, 242) |
| Background (white) | `#ffffff` | rgb(255, 255, 255) |
| Gold accent | `#796732` | rgb(121, 103, 50) |
| Text primary (dark bg) | `#ffffff` | white |
| Text primary (light bg) | `#262626` | rgb(38, 38, 38) |
| Text secondary | `#cacaca` | rgb(202, 202, 202) |
| Dark section | `#1f2124` | rgb(31, 33, 36) |

---

## Typography

**Google Fonts used:**
- `Raleway` — nav links, labels, body text, buttons (primary body font)
- `Montserrat` — subheadings, descriptor text
- `Playfair Display` — italic accent text (testimonials, pullquotes)

**Custom fonts (hosted on site):**
- `Glacial Indifference` — large display headings (h1, h2 decorative). Use `Josefin Sans` weight 100 as free substitute.
- `Berton` — script/italic hero tagline. Use `Playfair Display` italic as substitute.

**Key type treatments:**
- Hero h1: Josefin Sans / Raleway weight 100, ~80–100px, white, uppercase, wide letter-spacing
- Hero italic tagline: Playfair Display italic, ~60px, white
- Section eyebrows: Raleway, ~11px, ALL CAPS, letter-spacing 0.2em, gold `#796732`
- Section H2: Josefin Sans weight 100, ~50–70px, dark on white sections
- Body text: Raleway, 15–16px, line-height 1.7
- Buttons: Raleway, ~11px, ALL CAPS, letter-spacing 0.15em

---

## Google Fonts Import

```
Raleway:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;1,400
Montserrat:wght@300;400;500;600;700
Playfair+Display:ital,wght@0,400;0,700;1,400;1,700
Josefin+Sans:wght@100;200;300;400
```

---

## Page Structure (Top to Bottom)

### 1. Sticky Navigation
- Background: `#141414` (black)
- Logo left: `/images/logo.png`, ~180px wide
- Nav center: ABOUT ▾, SERVICES ▾, GALLERY, FINANCING, RESOURCES ▾, CONTACT US
- Nav font: Raleway 13px, white, letter-spacing 0.1em, uppercase
- Phone button right: "716-699-1210" — bg `#796732` gold, white text, no border-radius, padding 12px 20px
- Sticky on scroll (position: sticky; top: 0; z-index: 50)

### 2. Hero Section
- Full viewport height (min-h-screen)
- Background: single static image (use hero-bg-1.jpg) with dark overlay (~50% black)
  - For slideshow effect: CSS animation cycling through 3 bg images every 5s
- Content positioned bottom-left, padding-bottom ~120px
- Eyebrow: "UPSCALE | INNOVATIVE | BESPOKE" — Raleway 11px, gold `#796732`, tracking-[0.25em]
- H1 lines 1-3: "NO SURGERY," / "NO EXERCISE," / "NO PROBLEM..." — Josefin Sans weight 100, ~80px, white, uppercase
- H1 line 4 italic: "JUST EPIC RESULTS" — Playfair Display italic, ~65px, white
- Body: Raleway 15px white, max-width 560px, line-height 1.7
- Body text: "With two conveniently located treatment centers across Western New York, we are proud to offer a full suite of innovative body sculpting and aesthetic services designed to help you look and feel your very best."

### 3. "Your Best Body Revealed" Section
- Background: white `#ffffff`
- 2-column grid (50/50 at desktop):
  - Left col: image `/images/best-body-woman.jpg` full height of section
  - Right col (with wavy SVG watermark bg, very faint):
    - Eyebrow: "A DEEP DEDICATION TO SAFETY, EFFECTIVENESS, AND PERSONALIZED ATTENTION" — gold, Raleway 11px uppercase, tracking-widest
    - H2: "YOUR BEST BODY REVEALED..." — Josefin Sans weight 100, ~65px, `#262626`
    - Subheading: "Zero Exercise - Epic Results" — Playfair Display italic 22px, gold `#796732`
    - Body: Raleway 15px `#262626`, line-height 1.8
    - CTA button: "CALL OUR OFFICE" — dark bg `#262626`, white text, no border-radius

### 4. "A Boutique Experience" Section
- Background: white with subtle wavy SVG watermark (right aligned, very faint gray)
- Centered eyebrow: "ALSO SERVING AMHERST, WILLIAMSVILLE, CLARENCE, ORCHARD PARK, AND HAMBURG"
- H2 centered: "A BOUTIQUE EXPERIENCE" — Josefin Sans weight 100, ~70px, `#262626`
- 2 large overlapping image panels side by side:
  - Left panel: `/images/boutique-results.jpg` (body robe image) — label "EPIC RESULTS" in white caption box at center-bottom
  - Right panel: `/images/boutique-cta-2.jpg` (couple image) — label "DRAMATIC TRANSFORMATIONS" in white caption box
  - Caption style: white background, Raleway 11px uppercase, tracking-widest, padding 8px 20px

### 5. Technology Brand Logos (Carousel)
- White background section
- Swiper.js carousel, autoplay, loop
- Brand logos (grayscale/muted): brand-trusculpt-flex.png, brand-trusculpt-id.png, brand-emsculpt.png, brand-secret-rf.png, brand-empower-rf.png, brand-bhrt.png, brand-botox.png, brand-radiesse.png, brand-juvederm.png
- Each logo: ~150px wide, grayscale filter, displayed at original aspect ratio

### 6. Anna DiMarco Bio Section
- Background: white
- 2-column (60/40):
  - Left col:
    - Eyebrow: "MEET THE CEO & FOUNDER" — gold small caps
    - H2: "ANNA DIMARCO" — Josefin Sans weight 100, ~70px, dark
    - Para 1 (Raleway 15px): "Anna DiMarco, CEO of DiMarco Body Sculpting & Aesthetics, LLC, found her way to body contouring and medical aesthetics after two herniated discs in her neck prevented her from exercising in traditional ways. Through research and investigation, she discovered the best fat-melting and muscle-building devices available to increase muscle mass and lose fat without exercise. After extensive training and experience, she continues to use them today, and her consistent results have earned her a spot in the nationwide registry Women of Distinction 2022 Honors Edition in the area of body contouring."
    - Para 2 (Playfair Display italic 15px): "Working with Anna DiMarco at DiMarco Body Sculpting & Aesthetics, LLC is an experience filled with compassion, professionalism, and exceptional results. Anna is not only knowledgeable but also deeply caring, taking the time to listen to your concerns and goals. Her expertise and dedication, combined with a non-invasive approach, ensure that you receive treatments tailored to your needs, leaving you feeling comfortable, confident, and thrilled with results that often exceed expectations."
    - CTA: "FULL BIOGRAPHY" button — dark bg
  - Right col: `/images/anna-dimarco.jpg`

### 7. "Enhance, Rejuvenate & Transform" Section
- Background: white
- 2-column (40/60):
  - Left: `/images/enhance-rejuvenate.jpg` (B&W woman)
  - Right:
    - H3: "Enhance, Rejuvenate & Transform..." — Playfair Display italic, ~30px, gold `#796732`
    - Body: "At DiMarco Body Sculpting & Aesthetics, we are one of the leading medical treatment centers providing body sculpting and aesthetic treatment to the Western New York area. We offer truSculpt® ID, cellulite removal, vaginal rejuvenation, muscle building, and much more."
    - CTA: "GET IN TOUCH" — gold button `bg-[#796732]`

### 8. "Your Local Source" Dark Section
- Full-bleed section, bg image `/images/local-source-bg.jpg` with ~60% dark overlay
- Centered content:
  - Eyebrow: "SERVING AMHERST, CLARENCE, HAMBURG, WESTERN NY & BEYOND" — Raleway small gold
  - H2: "YOUR LOCAL SOURCE" — Josefin Sans weight 100, ~80px, white
  - H2 line 2: "FOR BODY SCULPTING." — same
  - Body (white Raleway): service list text
  - CTA: "GET STARTED" — gold button

### 9. "Premier Aesthetics" Services Grid
- Background: `#f2f2f2` (light gray)
- Section header (2-col):
  - Left: H2 "PREMIER" / "AESTHETICS" — Josefin Sans weight 100, ~65px, `#262626`, two lines
  - Right: Eyebrow "UTILIZING THE MOST EFFECTIVE AESTHETIC TREATMENTS AVAILABLE" + body text + "SCHEDULE A CONSULTATION" dark button
- Service cards grid: 5 columns × 2 rows
  - Each card: image (object-cover, ~200px height) + dark overlay + white label text at bottom
  - Cards and images:
    1. `/images/service-trusculpt-flex.jpg` — "TruSculpt® Flex"
    2. `/images/service-trusculpt-id.jpg` — "TruSculpt® ID"
    3. `/images/service-emsculpt.jpg` — "EMSCULPT NEO®"
    4. `/images/service-secret-rf.jpg` — "Secret Pro RF™"
    5. `/images/service-bhrt.jpg` — "Bioidentical Hormone Replacement Therapy (BHRT)"
    6. `/images/service-aesthetics.jpg` — "Aesthetics"
    7. `/images/service-empower-rf.jpg` — "Empower RF"
    8. `/images/service-botox.jpg` — "Botox & Facial Fillers"
    9. `/images/service-body-contouring.jpg` — "Body Contouring"
    10. `/images/service-vaginal.jpg` — "Vaginal Rejuvenation"

### 10. "Celebrating Remarkable Results" Section
- Background: white
- H2 centered: "CELEBRATING REMARKABLE RESULTS" — Josefin Sans weight 100, ~55px
- 2-column grid of image panels:
  - Row 1: `/images/boutique-cta-1.jpg` (shower/water) — caption "EMBRACE YOUR AUTHENTIC SELF" | `/images/boost-confidence.jpg` — caption "BOOST YOUR SELF-CONFIDENCE"
  - Row 2 left: stat text block — "#1 in the Utilization of TruBody (Cutera®) in the North East!" (Playfair italic ~28px gold) + body text + CTA button
  - Row 2 right: `/images/embrace-self.jpg` — caption "LONG-LASTING CARE"
- Caption style: white outlined box `border border-white`, text inside, centered, small Raleway uppercase

### 11. Testimonials Section
- Very dark background with warm bokeh particle texture
  - Use: `background: #1a1407; background-image: radial-gradient(circle, rgba(180,140,30,0.15) 1px, transparent 1px); background-size: 40px 40px;` for bokeh feel
- H2: "TESTIMONIALS" — Josefin Sans weight 100, white, centered, large
- Swiper carousel:
  - Quote text: Raleway 16px white, italic, centered, max-width 700px
  - Attribution: Raleway bold, small, white center
  - Nav arrows: `<` `>` positioned outside card
- Social review logos row (Google, Facebook, Instagram, Yelp, LinkedIn) — grayscale, ~120px wide each, centered row

### 12. Request a Consultation Section
- Full-bleed, dark buffalo skyline bg (use `/images/local-source-bg.jpg` as fallback, or any dark city image)
- Dark overlay ~70%
- 2-column (40/60):
  - Left:
    - H2: "REQUEST A" / "CONSULTATION" — Josefin Sans weight 100, ~65px, white
    - Subheading: "Concierge Body Sculpting and Medical Aesthetics in Western New York" — Playfair italic ~18px, gold
    - Body: white Raleway text
    - CTA: "GET IN TOUCH" — gold button
  - Right: contact form
    - Inputs: white bg, sharp corners, Raleway 14px, border `#cacaca`, padding 14px
    - Fields: Name, Phone, Email, Office (select: Buffalo/Ellicottville), Message (textarea)
    - Submit: "REQUEST CONSULTATION" — full-width gold button

### 13. Footer
- Background: `#141414`
- Centered layout, white text:
  - Logo: `/images/logo.png`, ~200px wide, centered
  - Phone icon + "716-699-1210" — Raleway
  - Address 1: "4154 MCKINLEY PKWY, BUFFALO, NY 14219"
  - Address 2: "6120 ROUTE 219 SOUTH ELLICOTTVILLE, NY 14731"
  - "Book Online" — Playfair italic, gold
  - Two outlined buttons: "WESTERN NEW YORK (BUFFALO)" | "ELLICOTTVILLE"
  - Instagram circle icon (gold)
  - Cherry + CareCredit logos (use text placeholder if images unavailable)
  - Copyright line: small gray text

---

## Button Styles

```css
/* Gold filled */
background: #796732; color: white; padding: 14px 28px;
letter-spacing: 0.15em; text-transform: uppercase;
font-family: Raleway; font-size: 11px; border: none; border-radius: 0;

/* Dark filled */
background: #262626; color: white; /* same padding */

/* Outlined (footer) */
border: 1px solid white; color: white; background: transparent;
```

All buttons: NO border-radius (square corners).

---

## Tailwind Config Notes

Add to tailwind.config (or use arbitrary values):
- `font-josefin` → Josefin Sans
- `font-raleway` → Raleway
- `font-playfair` → Playfair Display
- Colors: `gold: '#796732'`, `dark: '#141414'`

---

## Assets in `/public/images/`

Core: logo.png, hero-bg-1/2/3.jpg, best-body-woman.jpg, boutique-results.jpg, boutique-cta-1/2.jpg, local-source-bg.jpg, anna-dimarco.jpg, enhance-rejuvenate.jpg, embrace-authentic.jpg, embrace-self.jpg, boost-confidence.jpg

Services: service-trusculpt-flex/id.jpg, service-emsculpt.jpg, service-secret-rf.jpg, service-empower-rf.jpg, service-botox.jpg, service-body-contouring.jpg, service-bhrt.jpg, service-aesthetics.jpg, service-vaginal.jpg

Brands: brand-trusculpt-flex/id.png, brand-emsculpt.png, brand-secret-rf.png, brand-empower-rf.png, brand-bhrt/botox/radiesse/juvederm.png

---

## Screenshots
- `screenshots/desktop-hero.jpg` — Nav + hero detail
- `screenshots/section-best-body.jpg` — Section 3
- `screenshots/section-boutique.jpg` — Section 4
- `screenshots/section-anna.jpg` — Sections 5+6
- `screenshots/section-local-source.jpg` — Sections 7+8
- `screenshots/section-services.jpg` — Section 9
- `screenshots/section-results.jpg` — Section 10
- `screenshots/section-testimonials.jpg` — Sections 11+12
- `screenshots/section-footer.jpg` — Footer
- `screenshots/mobile-full.jpg` — Mobile overview
