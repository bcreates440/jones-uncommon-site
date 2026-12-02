---
name: Jones Uncommon
description: "The Painted Window: a hand-lettered shop window in enamel blue, pale glass, white frame paint and one yellow."
colors:
  brand: "#14307a"
  brand-2: "#1f4096"
  brand-deep: "#0b1c4d"
  highlight: "#ffc400"
  highlight-hover: "#ffd23a"
  glass: "#dfeaf0"
  paper: "#ffffff"
  ink: "#152447"
  ink-soft: "#3b4a6e"
  line: "#b4c8d6"
  stripe: "#eef4f7"
  on-dark: "#ffffff"
  on-brand: "#dfeaf0"
  on-brand-soft: "#c2cfee"
  focus: "#ffffff"
  focus-halo: "#0b1c4d"
typography:
  display:
    fontFamily: "'Passion One', 'Arial Narrow', Impact, sans-serif"
    fontSize: "clamp(4rem, 9.86vw, 8.875rem)"
    fontWeight: 700
    lineHeight: 1
  script:
    fontFamily: "'Yellowtail', 'Brush Script MT', cursive"
    fontSize: "clamp(2.6rem, 5.3vw, 4.75rem)"
    fontWeight: 400
    lineHeight: 1
  h1:
    fontFamily: "'Passion One', 'Arial Narrow', Impact, sans-serif"
    fontSize: "clamp(3rem, 8vw, 5.5rem)"
    fontWeight: 700
    lineHeight: 1
  headline:
    fontFamily: "'Passion One', 'Arial Narrow', Impact, sans-serif"
    fontSize: "clamp(2.5rem, 5.2vw, 4.25rem)"
    fontWeight: 700
    lineHeight: 1
  title:
    fontFamily: "'Passion One', 'Arial Narrow', Impact, sans-serif"
    fontSize: "1.9rem"
    fontWeight: 700
    lineHeight: 1.05
  lede:
    fontFamily: "'Figtree', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif"
    fontSize: "1.3rem"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "'Figtree', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  nav:
    fontFamily: "'Figtree', system-ui, -apple-system, 'Segoe UI', Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
  label:
    fontFamily: "'Passion One', 'Arial Narrow', Impact, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.1
rounded:
  sm: "4px"
spacing:
  frame: "clamp(10px, 1.6vw, 22px)"
  gutter: "clamp(20px, 4.5vw, 64px)"
  section: "clamp(3.2rem, 7vw, 6rem)"
  grid: "2rem"
  card: "1.5rem"
  button-gap: "1.1rem"
components:
  button-primary:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.brand}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.5rem 0.6rem"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.highlight-hover}"
    textColor: "{colors.brand}"
  button-navy:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.5rem 0.6rem"
  button-navy-hover:
    backgroundColor: "{colors.brand-2}"
  button-outline:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.brand}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.5rem 0.6rem"
  button-outline-hover:
    backgroundColor: "{colors.glass}"
  price:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.brand}"
    rounded: "{rounded.sm}"
    padding: "0.3rem 0.6rem 0.2rem"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "{spacing.card}"
  card-accent:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.on-brand}"
    rounded: "{rounded.sm}"
    padding: "1.8rem"
  note:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "1.2rem 1.4rem"
  window:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.brand}"
  table-header:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.on-dark}"
    padding: "0.85rem 1rem"
---

# Design System: Jones Uncommon

## Overview

**Creative North Star: "The Painted Window"**

The site is a hand-lettered shop window. An enamel blue wall surrounds pale window glass held in white frame paint. Headings are painted capitals, the home headline carries a script line and a hard drop-shade, and one yellow is held back for the thing to press and the thing it costs.

It is bold and plain at once. Surfaces are flat paint, edges are thick and visible, and depth is a solid offset shade, the way a sign painter does it. Reading text stays large and quiet so an older owner on a phone can get through it. The work is shown as large framed screenshots before it is described.

This look belongs to Jones Uncommon's own site and the demo pages that share its stylesheet. Each client gets a look designed for that business, so these values are not a house style to copy onto client sites.

**Key Characteristics:**
- Enamel blue wall, pale glass, white frame paint, one yellow.
- Passion One capitals, a Yellowtail script line, Figtree reading text.
- Thick painted borders and rules, one small corner radius.
- Solid offset shades that plates press into.
- Full-width bands alternating white, glass and blue.

## Colors

A sign painter's palette: one deep blue doing most of the work, two pale grounds, white, and a single warm yellow.

### Primary
- **Enamel Blue** (`brand`): the page wall, footer, blue bands, headings, links, every border on a light surface, and the offset shade.
- **Fresh Enamel** (`brand-2`): hover on blue buttons and hairline rules on blue.
- **Shade Blue** (`brand-deep`): the shade under anything that sits on the blue wall.

### Secondary
- **Sign Yellow** (`highlight`): the primary action plate and price plates.
- **Lit Yellow** (`highlight-hover`): hover on the primary plate.

### Neutral
- **Window Glass** (`glass`): the header and hero window, the glass band, hover on white buttons.
- **Frame White** (`paper`): window frame, white bands, cards, notes.
- **Lettering Ink** (`ink`): body text on light surfaces.
- **Soft Ink** (`ink-soft`): lede, captions, button notes.
- **Putty Line** (`line`): 2px dividers in fact lists, hours, tables and the mobile menu.
- **Pale Stripe** (`stripe`): alternate table rows.
- **Text on Blue** (`on-dark`, `on-brand`, `on-brand-soft`): headings, body and quiet notes on the blue wall.
- **Focus pair** (`focus`, `focus-halo`): a white 3px outline with a dark 6px halo.

### Named Rules
**The One Yellow Rule.** Yellow marks the primary action (on the business's own pages, calling) and prices. It is never a section background, border, icon or decoration.

**The Root Only Rule.** Every colour in the stylesheet is a `:root` token; templates and content carry none. A rebrand edits `:root`, plus the browser theme colour in the site data, which cannot read the token and must match `brand`.

**The Light Block Rule.** A white block placed on a blue band keeps blue headings, ink text and blue links. Any new light block must be added to that list in the stylesheet.

## Typography

**Display Font:** Passion One 700 (with Arial Narrow, Impact)
**Script Font:** Yellowtail (with Brush Script MT)
**Body Font:** Figtree 400 to 700 (with the system sans stack)

All three are self-hosted from `fonts/`; no third-party font request.

**Character:** Heavy condensed capitals and a brush script read as hand-lettering; Figtree is the plain voice that explains.

### Hierarchy
- **Display** (700, `display` size, line-height 1, uppercase): the home headline only. White fill, 4px blue stroke, 9px solid blue drop-shade; 3px and 6px under 640px. A long heading with no script line drops to `clamp(3rem, 7vw, 6.5rem)`.
- **Script** (400, sentence or lower case): the lead-in line of the headline, inside the same `h1`. Also the footer name at 2.4rem.
- **H1** (700, uppercase): interior page heads.
- **Headline** (700, uppercase): section headings. On blue bands they take a 5px shade in Shade Blue.
- **Title** (700, uppercase): card headings. Footer column headings are 1.5rem.
- **Lede** (400, 1.3rem): opening lines. The first paragraph of a feature block is 1.4rem.
- **Body** (400, 1.125rem, 1.6; 1.0625rem under 640px): paragraphs and lists, capped at 68ch.
- **Label** (700, 1.5rem, uppercase): button plates. The hero call plate is 2.75rem (2.25rem under 640px).

### Named Rules
**The Painted Capitals Rule.** Passion One is for headings, button plates, prices, big figures and the how-it-works terms. Paragraphs, navigation and answers are Figtree.

**The One Script Line Rule.** Yellowtail appears as part of the headline sentence and as the footer signature. It is not a label stacked above section headings.

Prices, phone numbers, figures, hours and tables use tabular numerals, and the phone number never breaks across lines.

## Layout

Content sits in a centred wrap up to 1252px plus a fluid `gutter`; a narrow wrap of 780px holds reading sections, FAQ and the closing call. Sections run edge to edge as bands (white, glass, blue) with `section` block padding; the stats band is tighter (2.4rem).

The header and the first block are one window: glass inside an 8px white frame, inset from the blue wall by `frame`. The home hero centres the headline, then splits into a 430px action column beside a framed screenshot with a 48px gap.

Grids are two, three or four columns with a `grid` gap.

- **1080px and below:** three-column grids become one column, cards capped at 36rem.
- **980px and below:** hero and split layouts stack, four-up lists become two-up, the hero screenshot becomes 4:3.
- **820px and below:** the nav collapses behind a menu control and a Call plate appears in the header.
- **640px and below:** everything is one column and button rows stack full width.

Interactive targets in the header, buttons and FAQ are at least 44px tall.

## Elevation & Depth

Depth is paint, not light. There are no blurred shadows and no gradients used as surface; layering comes from band colour, thick borders and a solid offset shade. The shade is the world's own device.

### Shadow Vocabulary
- **Plate shade** (`box-shadow: 6px 6px 0 var(--brand)`): buttons and cards on light surfaces. The hero call plate uses 7px.
- **Wall shade** (`box-shadow: 6px 6px 0 var(--brand-deep)`): buttons, cards and the stats frame on blue. The accent card uses 10px.
- **Letter shade** (`text-shadow: 9px 9px 0 var(--brand)`): the home headline; 5px in Shade Blue on blue-band headings.

### Named Rules
**The Press Rule.** A pressable plate moves into its shade: 2px on hover with the shade shortening to match, all the way on press with the shade gone. Cards do not move.

Motion is CSS only: plates transition over 140ms ease-out, and the headline shade slides out once on load (280ms after a 120ms delay). `prefers-reduced-motion` turns off all animation, transition and smooth scrolling.

## Shapes

Square-shouldered signwork. One radius (`rounded.sm`) on plates, cards, notes, tables, prices and images; the window and the hero screenshot frame are fully square. Border weight carries hierarchy: 2px quiet dividers; 3px notes, people, prices, FAQ rules; 4px buttons, cards, tables; 8px window frame, process rules, stats frame, footer top, before and after images; 10px screenshot frames (6px on the hero under 640px).

Marks are drawn in CSS or inline SVG: the FAQ plus that loses its upright bar when open, the rotated-border check, and a stroked 24px-grid icon set in `brand` or `on-dark`.

## Components

### Buttons
Painted plates: uppercase Passion One, 4px blue border, solid shade, at least 52px tall.
- **Primary:** yellow with blue lettering.
- **Navy:** blue with white lettering, for the second action on light surfaces.
- **Outline / Ghost:** white with blue lettering, glass on hover.
- **States:** The Press Rule. Focus is the white outline and dark halo.
- **Hero variant:** the call plate is oversized and fills its column; the text-message action beside it drops to an underlined Figtree link with no plate.

### Price plate
Yellow block with a 3px blue border and 2.1rem Passion One figures. On an accent card the border turns white.

### Cards / Containers
- **Card:** white, 4px blue border, plate shade, `card` padding, buttons pinned to the bottom. On a blue band the border turns white.
- **Accent card:** blue panel with a 4px white line inset 10px and a 10px wall shade. Used to pick one plan out of a row.
- **Image card:** image flush at 12:5 over a 4px blue rule.
- **Note:** white box with a 3px blue border, no shade, centred up to 48rem.

### Navigation
Name and area on the left, bold Figtree links on the right, inside the glass window. Hover and current page get a 4px underline. At 820px and below: a white Call plate, a 48px bordered menu button, and a stacked list divided by 2px lines. The toggle is a checkbox with no script.

### Footer
Back on the blue wall under an 8px white rule: script name, link columns, contact by call or text, a thin divider and the legal line.

### The Window (signature)
Header and hero (or page head) share one white-framed glass pane. A page that opens on a notice is framed the same way.

### Framed work
Screenshots are hung in thick blue frames (hero 10px, before and after 8px), turning white on blue.

### Painted lists
How it works is a ruled list between 8px blue lines with Passion One terms, not cards. FAQ is native disclosure rows between 3px rules.

### Stats, tables
Stats are large tabular figures in a row; on blue they sit inside one 8px white frame with a wall shade. Tables have a 4px blue border, blue header row and striped body, and scroll sideways on small screens.

## Do's and Don'ts

### Do:
- **Do** keep yellow for the primary action and prices (The One Yellow Rule).
- **Do** add colours only as `:root` tokens and reference them by name.
- **Do** use solid offset shades, in `brand` on light surfaces and `brand-deep` on blue.
- **Do** keep the 4px radius and choose border weight from the existing steps.
- **Do** offer call or text as the next step, with the number written out and unbroken.
- **Do** keep focus visible on every surface with the white outline and dark halo.
- **Do** keep motion CSS only, under 300ms, ease-out, and off under reduced motion.
- **Do** show real work large and framed.

### Don't:
- **Don't** blur a shadow or add a gradient surface; depth here is flat paint.
- **Don't** introduce a second accent colour.
- **Don't** set paragraphs or navigation in the display or script face.
- **Don't** put a small label or script line above section headings.
- **Don't** add a contact form.
- **Don't** show testimonials, quotes or claims that cannot be shown to be real.
- **Don't** reuse this look as the default for a client's site.
