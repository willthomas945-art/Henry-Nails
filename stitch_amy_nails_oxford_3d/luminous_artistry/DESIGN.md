---
name: Luminous Artistry
colors:
  surface: '#faf9f6'
  surface-dim: '#dbdad7'
  surface-bright: '#faf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeeb'
  surface-container-high: '#e9e8e5'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1a'
  on-surface-variant: '#524345'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f2f1ee'
  outline: '#857374'
  outline-variant: '#d7c1c3'
  surface-tint: '#8c4b55'
  primary: '#8a4853'
  on-primary: '#ffffff'
  primary-container: '#a6606b'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb2bc'
  secondary: '#5e5e5d'
  on-secondary: '#ffffff'
  secondary-container: '#e0dfdd'
  on-secondary-container: '#626361'
  tertiary: '#4f5e68'
  on-tertiary: '#ffffff'
  tertiary-container: '#677782'
  on-tertiary-container: '#fcfcff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9dd'
  primary-fixed-dim: '#ffb2bc'
  on-primary-fixed: '#3a0915'
  on-primary-fixed-variant: '#70343e'
  secondary-fixed: '#e3e2e0'
  secondary-fixed-dim: '#c7c6c4'
  on-secondary-fixed: '#1b1c1b'
  on-secondary-fixed-variant: '#464746'
  tertiary-fixed: '#d5e5f1'
  tertiary-fixed-dim: '#b9c9d5'
  on-tertiary-fixed: '#0e1d26'
  on-tertiary-fixed-variant: '#3a4953'
  background: '#faf9f6'
  on-background: '#1a1c1a'
  surface-variant: '#e3e2e0'
  rose-gold-lustre: '#D4AF37'
  pearl-finish: '#FBFCF8'
  charcoal-ink: '#1C1E21'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0.01em
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  button-text:
    fontFamily: Montserrat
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
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style

This design system establishes a high-end, tactile visual identity for a premium nail salon. The brand personality is artistic, trend-setting, and meticulously polished, reflecting the precision of professional nail art. 

The aesthetic is a sophisticated blend of **Glassmorphism** and **Soft 3D Neomorphism**. It utilizes translucent layers, frosted glass textures, and high-gloss finishes to mimic the materiality of gel polishes and top coats. The goal is to evoke an emotional response of luxury and pampering, positioning the service as an essential ritual of self-care. Use depth to create a sense of "physicality" in the digital space, where elements feel touchable and precious.

## Colors

The palette is anchored in **Rose Gold** and **Pearlescent White**, creating a warm, inviting glow. Rose Gold acts as the primary brand identifier, used for calls to action and key accents. Pearlescent whites and soft grays provide a clean, modern canvas that mimics the environment of a high-end studio.

**Deep Charcoal** is used sparingly but intentionally to provide grounding contrast, ensuring the interface feels editorial rather than overly ethereal. Backgrounds should primarily utilize the neutral off-white to maintain an "airy" feel, while "Glass" containers use semi-transparent white with a high saturation blur.

## Typography

The typography strategy pairs the elegance of a classic serif with the clarity of a modern geometric sans-serif. **Playfair Display** is reserved for headlines and "hero" moments, conveying authority and a fashion-forward sensibility.

**Montserrat** provides the functional backbone for body text and navigation. To enhance the "premium" feel, use generous letter spacing (tracking) on uppercase labels and buttons. Ensure a clear hierarchy where large, editorial headlines lead the eye, followed by airy, well-leaded body text that feels effortless to read.

## Layout & Spacing

This design system utilizes a **Fluid Grid** with fixed maximum widths to preserve the editorial integrity of the layouts. The layout philosophy emphasizes "negative space as a luxury." Avoid crowding elements; instead, use large margins and expansive gutters to let the high-quality photography breathe.

On mobile, the grid collapses to a single column with 16px side margins. On desktop, a 12-column system allows for asymmetrical layouts—where imagery and text often overlap—to create a sense of dynamic, artistic motion. All spacing should follow a base-8 increment to maintain mathematical rhythm.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layers and Glassmorphism**. Surfaces are treated as physical materials:
1.  **Base Layer:** Solid, neutral off-white.
2.  **Elevated Surface (Cards):** Frosted glass effect using `backdrop-filter: blur(20px)` and a semi-transparent white stroke (0.5px) to define the edge.
3.  **Floating Elements:** Soft, multi-layered shadows. Shadows should be tinted with a hint of the primary Rose Gold hue rather than pure gray, creating a "warm" glow.

Use "high-gloss" finishes on interactive elements like buttons, achieved via subtle linear gradients that simulate light hitting a polished surface.

## Shapes

The shape language is consistently **Rounded**, reflecting the soft curves of manicured nails. Avoid sharp corners entirely. Interactive components like buttons and tags should lean toward a "soft" profile, while cards and containers utilize a standard 0.5rem (8px) radius to maintain a structural but friendly presence. 

Images should follow these rules strictly, often utilizing "organic" masks or soft-rounded corners to blend into the frosted glass environment.

## Components

### Buttons
Primary buttons use a metallic Rose Gold gradient with a soft shadow. The text is high-contrast charcoal or white, depending on the gradient depth. Secondary buttons should be "ghost" style with a frosted glass background and a thin rose gold border.

### Cards
Cards are the centerpiece of the design system. They must use the frosted glass effect with a subtle internal glow (inner shadow) to simulate depth. Content inside cards should be centered with generous padding (32px+).

### Inputs & Fields
Form fields should be minimalist, using a bottom-border only or a very light "sunken" Neomorphic effect to indicate interactivity without cluttering the UI.

### Chips & Badges
Used for service categories (e.g., "Acrylics," "Gel," "Art"). These should be pill-shaped with a low-opacity Rose Gold fill and high-contrast text.

### Image Galleries
Since nail art is highly visual, galleries should use a "Masonry" or "Staggered" layout to feel like a mood board. Each image should have a soft hover state that increases the "gloss" or scale slightly.