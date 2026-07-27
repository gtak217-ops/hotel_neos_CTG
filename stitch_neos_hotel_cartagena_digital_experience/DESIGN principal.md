---
name: Neos Boutique
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#56423d'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#89726c'
  outline-variant: '#dcc1ba'
  surface-tint: '#9c4329'
  primary: '#994127'
  on-primary: '#ffffff'
  primary-container: '#b8583d'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a0'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#006195'
  on-tertiary: '#ffffff'
  tertiary-container: '#0d7ab9'
  on-tertiary-container: '#fdfcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a0'
  on-primary-fixed: '#3b0900'
  on-primary-fixed-variant: '#7d2c14'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#cde5ff'
  tertiary-fixed-dim: '#94ccff'
  on-tertiary-fixed: '#001d32'
  on-tertiary-fixed-variant: '#004b74'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  label-md:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style

The design system is crafted to evoke the sun-drenched elegance of Cartagena, blending colonial heritage with contemporary luxury. It targets high-end travelers seeking a balance between historical charm and modern comfort. 

The aesthetic is **Sophisticated Minimalism** with a **Tactile** edge. The interface prioritizes breathtaking hospitality imagery, using a generous layout to let the photography breathe. The emotional response is one of warmth, exclusivity, and tranquility. Key stylistic markers include refined high-contrast typography, soft architectural shadows that mimic the Colombian sun, and a color palette rooted in the earth and the sea.

## Colors

The palette is inspired by the Walled City of Cartagena. 

- **Primary (Terracotta):** Used for main actions, active states, and structural highlights. It represents the clay rooftops and sun-baked bricks of the city.
- **Secondary (Golden Gold):** Reserved for luxury signifiers, accents, and high-priority interactive states.
- **Tertiary (Caribbean Blue):** Used sparingly as a refreshing accent for alerts, specific highlights, or coastal-themed callouts.
- **Neutral (Deep Charcoal):** Provides grounded readability for all text and iconography.
- **Background (Off-white):** A warm, parchment-like canvas that prevents the clinical feel of pure white, enhancing the "warm" brand personality.

## Typography

This design system utilizes a high-contrast typographic pairing to signal luxury. **Playfair Display** provides an authoritative, editorial feel for headlines, reminiscent of classic travel journals. **Montserrat** offers a clean, geometric counterpoint for body copy, ensuring modern legibility across all digital touchpoints.

- Use **Display-lg** for hero sections with tight letter spacing.
- **Labels** should frequently use the uppercase 0.1em letter spacing treatment to denote categories or "micro-copy" above headlines.
- Maintain a vertical rhythm by adhering strictly to the defined line heights to preserve the spacious, airy feel of the brand.

## Layout & Spacing

The layout philosophy follows a **Fixed-Width Grid** on desktop (12 columns) and a **Fluid Fluid** on mobile (4 columns). 

- **Generous Margins:** Desktop layouts should maintain a 1280px container to ensure whitespace remains a core feature of the design.
- **Rhythm:** Spacing between sections should gravitate toward `xl` (80px) to prevent visual clutter. 
- **Imagery:** High-quality photography should often break the grid or span full-bleed to create a sense of immersion.
- **Mobile:** Margins shrink to 24px, but vertical spacing remains high to maintain the premium, "un-crowded" feel.

## Elevation & Depth

To mimic the architectural depth of Cartagena’s balconies and alcoves, the design system employs **Ambient Shadows**.

- **Shadow Character:** Use extremely soft, diffused shadows with a slight warm tint (#C05E42 at 5-8% opacity) rather than pure black. This maintains the "warm" aesthetic.
- **Surface Tiers:**
    - **Level 0 (Flat):** Main background surface.
    - **Level 1 (Subtle):** Cards and navigation bars, using a 1px border in #D4AF37 (20% opacity) or a very soft shadow (Y: 4px, Blur: 20px).
    - **Level 2 (Floating):** Modals and dropdowns, with a more pronounced elevation (Y: 12px, Blur: 40px).
- **Subtle Borders:** Instead of heavy dividers, use thin (1px) lines in a desaturated Terracotta or Gold at low opacity.

## Shapes

The shape language is **Soft and Precise**. It avoids the playfulness of highly rounded "pill" shapes in favor of a sophisticated, architectural feel.

- **Primary Radius:** A subtle 0.25rem (4px) corner radius is applied to buttons and input fields to take the edge off without losing the structured look.
- **Large Elements:** Cards and image containers use `rounded-lg` (0.5rem) to provide a gentle, inviting frame for photography.
- **Interactive States:** Hover states for buttons may transition from a 4px radius to a slightly sharper or more shadowed look to provide tactile feedback.

## Components

- **Buttons:** Primary buttons use a solid Terracotta fill with white text. Secondary buttons use a Golden Gold outline (1px) with Deep Charcoal text. On hover, buttons should subtly shift their background color or increase shadow depth.
- **Inputs:** Form fields feature a subtle Off-white background and a bottom-border only (minimalist style) or a very thin 1px border. Focus state uses a Golden Gold border.
- **Cards:** Imagery is the hero. Text is overlaid using a subtle gradient or placed in a clean area below the image with significant padding (`md`).
- **Chips/Badges:** Used for room features or status. They should be small, uppercase, using the `label-md` style with a light Terracotta or Blue background at 10% opacity.
- **Lists:** Use custom Golden Gold icons or simple thin lines as bullets to maintain the luxury feel.
- **Interactive Details:** Use smooth CSS transitions (300ms ease-out) for all hover effects to ensure the digital experience feels as fluid as a luxury concierge service.