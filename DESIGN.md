---
name: Tread Lightly Garage
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c0cab1'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8b947d'
  outline-variant: '#414a37'
  surface-tint: '#8adc35'
  primary: '#90e33c'
  on-primary: '#1c3700'
  primary-container: '#76c61d'
  on-primary-container: '#294d00'
  inverse-primary: '#3a6a00'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b4b4'
  tertiary: '#cccecb'
  on-tertiary: '#2e312f'
  tertiary-container: '#b1b2b0'
  on-tertiary-container: '#424543'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#a4f951'
  primary-fixed-dim: '#8adc35'
  on-primary-fixed: '#0e2000'
  on-primary-fixed-variant: '#2b5000'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e3e0'
  tertiary-fixed-dim: '#c5c7c4'
  on-tertiary-fixed: '#191c1b'
  on-tertiary-fixed-variant: '#454745'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Barlow Condensed
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: 0.02em
  display-lg-mobile:
    fontFamily: Barlow Condensed
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Barlow Condensed
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 42px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Barlow Condensed
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: 0.02em
  headline-md:
    fontFamily: Barlow Condensed
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: 0.02em
  headline-sm:
    fontFamily: Barlow Condensed
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 26px
    letterSpacing: 0.03em
  title-md:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: Barlow Condensed
    fontSize: 16px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.06em
  label-sm:
    fontFamily: Barlow Condensed
    fontSize: 13px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.08em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
This design system embodies a rugged, industrial, and clean aesthetic tailored for a full-service mechanical shop and mobile repair operation. The target audience—commercial fleet managers, heavy equipment operators, off-road enthusiasts, and everyday truck owners in Shreveport/Bossier—needs immediate clarity, reliability, and no-nonsense professionalism.

The UI evokes trust, capability, and mechanical precision. It pairs high-contrast dark surfaces with electric lime accents to command attention, while alternating off-white sections provide breathing room for dense service lists and contact details. Diagonal slash geometry and subtle dotted industrial patterns reinforce motion, heavy-duty machinery, and shop-floor grit without cluttering the interface.

## Colors
The palette is anchored in deep industrial darks and high-visibility lime green, alternating with crisp off-white sections for scannability.

- **Primary (`#76C61D`)**: Neon lime green used for primary CTAs, active states, key badges, and diagonal accent bars. Hover states shift to `#8EE02A` for immediate interactive feedback.
- **Neutral Canvas (`#0B0B0B`)**: Near-black primary background for hero sections, footers, and high-impact dark bands.
- **Secondary Surfaces (`#161616`, `#1F1F1F`)**: Charcoal surface tiers for cards, service grids, and elevated containers.
- **Text on Dark**: Pure white (`#FFFFFF`) for primary headings and critical contact info; soft grey (`#B9B9B9`) for supporting copy and metadata.
- **Light Sections (`#F4F5F2`)**: Off-white background for alternating content bands, paired with near-black (`#0B0B0B`) text and `#76C61D` lime accents to maintain high contrast.

## Typography
Headings use **Barlow Condensed** in bold uppercase to deliver an assertive, industrial poster feel. Key emphasis words within headlines or banners are styled in *italic* to convey speed and forward motion.

Body copy, service descriptions, and form inputs use **Inter** for clean legibility across desktop and mobile screens. Labels and button text return to **Barlow Condensed** with slightly wider tracking (`0.06em`–`0.08em`) to keep interactive elements crisp and scannable.

## Layout & Spacing
The layout uses a 12-column fluid grid with `1.5rem` gutters and `1.5rem` outer margins on mobile, expanding to `3rem` outer margins on desktop viewports.

- **Mobile (`< 768px`)**: Single-column stack with full-width service cards and prominent click-to-call CTAs.
- **Tablet (`768px – 1023px`)**: 2-column grid for service categories and equipment lists.
- **Desktop (`>= 1024px`)**: 12-column grid supporting asymmetric hero splits, 3-to-4 column service grids, and generous vertical section padding (`space-xl` and multiples) to separate dark and light bands cleanly.

## Elevation & Depth
Depth is achieved through **tonal layers** and **low-contrast outlines** rather than heavy drop shadows.

- **Surface Stacking**: The `#0B0B0B` base canvas steps up to `#161616` for primary cards and `#1F1F1F` for interactive or highlighted containers.
- **Borders**: Subtle `1px` borders in `#2A2A2A` (on dark) or `#D8DBD5` (on light) define card boundaries without visual clutter.
- **Decorative Depth**: Diagonal slash dividers (`-12deg` skew) and subtle dotted industrial patterns sit behind content layers at low opacity (`0.06`–`0.12`) to add texture without competing with foreground text.

## Shapes
The shape language is **softly industrial** (`0.25rem` base radius), balancing sharp mechanical precision with modern usability. Buttons, cards, and inputs use `0.25rem` corners, while larger feature panels may use `0.5rem`. Diagonal slash accents (`clip-path` or skewed pseudo-elements) are used on section transitions, banners, and badge containers to echo the angled geometry of the brand mark.

## Components
- **Buttons**: Primary buttons use `#76C61D` fill with `#0B0B0B` bold uppercase Barlow Condensed text, transitioning to `#8EE02A` on hover. Secondary buttons use a `1px` `#76C61D` outline on dark surfaces or `#0B0B0B` outline on light surfaces.
- **Chips & Badges**: Compact, uppercase Barlow Condensed labels. Certification and status badges (e.g., "Holman Dealer", "Certified in High Rail") use `#76C61D` backgrounds with `#0B0B0B` text or subtle `#1F1F1F` fills with lime borders.
- **Lists**: Service and equipment lists (Tractors, Side by Sides, 4 Wheelers, Trucks, Trailers, Big Rigs, Heavy Equipment) pair crisp monochrome or lime-accented icons with `Inter` labels and generous vertical spacing (`space-sm`).
- **Checkboxes & Radio Buttons**: `0.25rem` rounded squares or circles with `#2A2A2A` borders, filling with `#76C61D` and a `#0B0B0B` checkmark when selected.
- **Input Fields**: `#161616` background on dark sections (or `#FFFFFF` on light sections) with `1px` `#2A2A2A` borders, focusing to `#76C61D`.
- **Cards**: `#161616` surface with `1px` `#2A2A2A` border, `space-lg` internal padding, and optional `#76C61D` top or left accent bar.