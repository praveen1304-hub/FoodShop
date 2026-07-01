---
name: Artisanal Bistro
colors:
  surface: '#fff8f4'
  surface-dim: '#e2d8d1'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf2ea'
  surface-container: '#f6ece5'
  surface-container-high: '#f1e6df'
  surface-container-highest: '#ebe1da'
  on-surface: '#1f1b17'
  on-surface-variant: '#54433c'
  inverse-surface: '#352f2b'
  inverse-on-surface: '#f9efe8'
  outline: '#87736b'
  outline-variant: '#dac1b8'
  surface-tint: '#944925'
  primary: '#823b18'
  on-primary: '#ffffff'
  primary-container: '#a0522d'
  on-primary-container: '#ffe1d6'
  inverse-primary: '#ffb596'
  secondary: '#4d6453'
  on-secondary: '#ffffff'
  secondary-container: '#cde6d1'
  on-secondary-container: '#516857'
  tertiary: '#50504d'
  on-tertiary: '#ffffff'
  tertiary-container: '#686865'
  on-tertiary-container: '#e9e8e4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcd'
  primary-fixed-dim: '#ffb596'
  on-primary-fixed: '#360f00'
  on-primary-fixed-variant: '#76320f'
  secondary-fixed: '#d0e9d4'
  secondary-fixed-dim: '#b4cdb8'
  on-secondary-fixed: '#0b2013'
  on-secondary-fixed-variant: '#364c3c'
  tertiary-fixed: '#e4e2de'
  tertiary-fixed-dim: '#c8c6c3'
  on-tertiary-fixed: '#1b1c1a'
  on-tertiary-fixed-variant: '#474744'
  background: '#fff8f4'
  on-background: '#1f1b17'
  surface-variant: '#ebe1da'
typography:
  display-lg:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Libre Caslon Text
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Work Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The design system is centered on a "Modern Bistro" aesthetic—a fusion of heritage craftsmanship and contemporary dining. It targets food enthusiasts who value quality, provenance, and a cozy, inviting atmosphere. The emotional response should be one of warmth, reliability, and appetite.

The style leverages **Minimalism** with a **Tactile** edge. We avoid sterile interfaces in favor of rich, earthy textures and organic layering. Whitespace is used generously to let high-quality food photography breathe, while the color palette and typography provide a grounding, "brick-and-mortar" feel.

## Colors
The palette is inspired by natural ingredients and traditional kitchen environments. 

- **Primary (Terracotta):** Used for calls to action, highlights, and active states. It evokes heat, spices, and baked goods.
- **Secondary (Forest Green):** Used for secondary buttons, success states, and branding accents. It represents freshness and organic produce.
- **Background (Off-White/Cream):** The primary canvas. It is softer than pure white, reducing eye strain and feeling more "paper-like."
- **Neutral (Warm Charcoal):** Used for body text and iconography to maintain high legibility without the harshness of pure black.

## Typography
The typography strategy employs a classic serif-sans pairing. **Libre Caslon Text** provides an editorial, authoritative feel for headings, suggesting a curated menu. **Work Sans** is used for all functional and data-heavy text, ensuring high legibility on mobile devices and menus.

For hierarchy, use the Serif for storytelling and dish names, and the Sans-Serif for descriptions, prices, and nutritional information. Labels should use the uppercase Sans-Serif style to create a clear visual distinction for categories (e.g., VEGAN, GLUTEN-FREE).

## Layout & Spacing
This design system uses a **Fixed Grid** for desktop and a **Fluid Grid** for mobile. 

- **Desktop:** A 12-column grid with a max-width of 1280px. Gutters are set to 24px to provide a spacious, airy feel.
- **Mobile:** A 4-column fluid grid with 16px side margins. 
- **Rhythm:** Spacing follows an 8px base unit. Use `lg` (48px) spacing between major sections to emphasize the minimalist, "less is more" bistro philosophy. Menu items should be grouped with `sm` (12px) spacing to maintain a clear relationship between title and price.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Ambient Shadows**. We avoid heavy dropshadows to keep the interface looking modern.

- **Level 0 (Base):** The Cream background (`#FDFBF7`).
- **Level 1 (Cards/Containers):** Uses a slightly lighter tint or a very thin 1px border in a muted terracotta (`rgba(160, 82, 45, 0.1)`).
- **Interactive Depth:** When a user hovers over a menu item or card, apply an ambient, extra-diffused shadow: `0px 10px 30px rgba(27, 48, 34, 0.08)`. This "lifts" the item toward the user like a plate being served.

## Shapes
The shape language is **Rounded**. This mirrors the organic shapes of food and ceramics. 

Standard components like buttons and input fields use a `0.5rem` radius. Large containers and product cards use the `rounded-xl` (1.5rem) setting to create a friendly, approachable frame for food imagery. Avoid sharp corners entirely to maintain the "cozy" brand promise.

## Components
- **Buttons:** Primary buttons are solid Terracotta with white text. Secondary buttons are Forest Green outlines. All buttons feature a subtle 2px vertical offset on hover to simulate a tactile "press."
- **Cards:** Food cards must feature a full-bleed image at the top. The bottom section uses the Cream background with the dish name in Libre Caslon Text.
- **Inputs:** Text fields use a subtle bottom-border only (2px, Secondary Green) to mimic a handwritten chalkboard menu, or a fully enclosed field with a `0.5rem` radius for more formal forms.
- **Chips:** Used for dietary filters. These are pill-shaped with Forest Green borders and small, 12px icons.
- **Lists:** Menu lists use "Dot Leaders" (....) to connect the item name on the left to the price on the right, reinforcing the traditional bistro aesthetic.
- **Specialty Component (The Specials Board):** A high-contrast container using the Forest Green as a background with Cream text, used to highlight limited-time offers or chef's recommendations.