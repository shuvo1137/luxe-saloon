---
name: Heritage Noir
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c2c6d8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8c90a1'
  outline-variant: '#424656'
  surface-tint: '#b3c5ff'
  primary: '#b3c5ff'
  on-primary: '#002b75'
  primary-container: '#0066ff'
  on-primary-container: '#f8f7ff'
  inverse-primary: '#0054d6'
  secondary: '#c8c6c7'
  on-secondary: '#303031'
  secondary-container: '#49494a'
  on-secondary-container: '#bab8b9'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#707272'
  on-tertiary-container: '#f8f8f8'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#001849'
  on-primary-fixed-variant: '#003fa4'
  secondary-fixed: '#e5e2e3'
  secondary-fixed-dim: '#c8c6c7'
  on-secondary-fixed: '#1b1b1c'
  on-secondary-fixed-variant: '#474647'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
  cobalt: '#0066ff'
  midnight: '#131313'
  midnight-light: '#1b1b1c'
  midnight-bright: '#393939'
  service-divider: '#393939'
typography:
  display-xl:
    fontFamily: Libre Caslon Text
    fontSize: 96px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-xl-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 60px
    fontWeight: '400'
    lineHeight: '1.1'
  headline-lg:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 30px
    fontWeight: '400'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.2em
  nav-link:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  section-padding-y: 6rem
  gutter: 2rem
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 3rem
---

## Brand & Style

The brand identity for "Luxe & Lather" is rooted in **Modern Heritage**. It balances the timeless, literary elegance of a classic barbershop with the sharp, technical precision of high-end modern grooming. The UI evokes a sense of "Crafted Confidence"—an environment that feels like a private member's club: exclusive, masculine, and detail-oriented.

The design style is a blend of **Minimalism** and **Tactile Editorial**. It utilizes generous whitespace (or "darkspace" in this context) and high-contrast typography to create a premium, rhythmic experience. A signature "Polaroid" effect for imagery adds a physical, nostalgic touch to an otherwise sharp digital interface, grounding the brand in tangible craftsmanship.

## Colors

The palette is dominated by **Midnight (#131313)**, creating a sophisticated, low-light atmosphere. The primary accent is **Cobalt (#0066ff)**, a vibrant, modern blue that suggests precision and energy.

- **Primary (Cobalt):** Used for critical actions, highlights, and as an italicized typographic accent to draw the eye.
- **Secondary (Midnight Light):** Employed for container surfaces to provide subtle separation from the background.
- **Neutral (Midnight):** The core background color, ensuring high legibility for white and gray text.
- **Accents:** Pure white is used for primary headings, while varying shades of gray (from `393939` to `9ca3af`) manage the hierarchy of secondary information.

## Typography

The typographic system relies on the tension between the classic **Libre Caslon Text** (Serif) and the utilitarian **Inter** (Sans-serif). 

- **Display & Headlines:** Libre Caslon Text is the voice of the brand. Use it for all major headings. Italic variants of the serif font should be used sparingly for "artistic" emphasis within large display type.
- **Body & Functional Text:** Inter provides a clean, modern contrast. It is used for descriptions, UI labels, and navigation.
- **Micro-copy:** Small, uppercase labels with wide letter spacing are used for tags, stats, and metadata to give a technical, "blueprinted" feel.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy with a maximum width of 1280px. It emphasizes verticality and rhythmic sectioning.

- **Grid:** A standard 12-column grid for desktop, collapsing to a single column on mobile.
- **Sectioning:** Heavy vertical padding (96px/6rem) separates thematic blocks, ensuring the "luxury" feel of the brand through generous negative space.
- **Asymmetry:** Intentional overlapping of images (Polaroid style) and staggered grid placements break the rigidity of the layout, adding a dynamic, editorial quality.
- **Mobile Adaptivity:** Font sizes for display type scale down significantly, and overlapping elements should stack vertically or reduce their offset to maintain touch-target integrity.

## Elevation & Depth

In this dark-mode system, depth is achieved through **Tonal Layering** rather than traditional shadows.

- **The Base:** Midnight (#131313) is the lowest level.
- **Containers:** Cards and sections use Midnight Light (#1b1b1c) with very thin, low-opacity borders (white/5% or white/10%) to define edges without adding bulk.
- **Polaroid Frames:** A unique elevation exception where physical white frames (#ffffff) are used for photos, creating a "stacked" effect with a distinctive drop shadow (`0 10px 25px -5px rgba(0, 0, 0, 0.3)`) and a slight rotation (+/- 2-3 degrees).
- **Interactive States:** Hovering over elements should trigger a border color shift to Cobalt or a slight scale increase (105%) for images.

## Shapes

The shape language is primarily **Soft Square**. 

- **Standard Radius:** A consistent 4px radius is applied to buttons, input fields, and container cards, echoing the precision of a barber's blade.
- **Polaroid Elements:** Photos within frames use a smaller 2px radius or are sharp, while the white frame itself maintains sharp corners for a more realistic paper effect.
- **Buttons:** Rectangular with 4px corners, avoiding pills to maintain the more serious, masculine tone of the brand.

## Components

### Buttons
- **Primary:** Background Cobalt, White text, 4px radius. Large horizontal padding, uppercase tracking.
- **Secondary:** Transparent background, 1px border (white/20%), White text.
- **Ghost:** Border-bottom only, Cobalt color, used for "View All" or "Read More" links.

### Cards
- **Service Item:** A minimalist row with a heading, a dashed "Service Divider" that grows to fill space, and a price. Subtext is italicized Inter in gray-500.
- **Profile/Hero Card:** Midnight Light background, 1px border, includes a large image with a fixed aspect ratio (4:5).

### Inputs & Fields
- **Newsletter:** Midnight Light background, subtle white border, with a nested button inside the field for a compact, integrated look.

### Functional Details
- **Service Divider:** 1px dashed border (#393939) used to connect service names to prices, reinforcing the technical, catalog-like aesthetic.
- **Iconography:** Thin-stroke (2px) linear icons in Cobalt, usually contained within a small tinted background box (Cobalt at 10% opacity).