---
name: Chlorophyll Intelligence
colors:
  surface: '#f9faf8'
  surface-dim: '#d9dad8'
  surface-bright: '#f9faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f2'
  surface-container: '#edeeec'
  surface-container-high: '#e7e8e6'
  surface-container-highest: '#e1e3e1'
  on-surface: '#191c1b'
  on-surface-variant: '#404943'
  inverse-surface: '#2e3130'
  inverse-on-surface: '#f0f1ef'
  outline: '#707973'
  outline-variant: '#bfc9c1'
  surface-tint: '#2c694e'
  primary: '#0f5238'
  on-primary: '#ffffff'
  primary-container: '#2d6a4f'
  on-primary-container: '#a8e7c5'
  inverse-primary: '#95d4b3'
  secondary: '#2b694d'
  on-secondary: '#ffffff'
  secondary-container: '#b0f1cc'
  on-secondary-container: '#327053'
  tertiary: '#404945'
  on-tertiary: '#ffffff'
  tertiary-container: '#58615d'
  on-tertiary-container: '#d2dcd6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b1f0ce'
  primary-fixed-dim: '#95d4b3'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#0e5138'
  secondary-fixed: '#b0f1cc'
  secondary-fixed-dim: '#94d4b1'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#0c5136'
  tertiary-fixed: '#dbe5df'
  tertiary-fixed-dim: '#bfc9c3'
  on-tertiary-fixed: '#151d1a'
  on-tertiary-fixed-variant: '#3f4945'
  background: '#f9faf8'
  on-background: '#191c1b'
  surface-variant: '#e1e3e1'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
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
  container-padding-mobile: 1.25rem
  container-padding-desktop: 2.5rem
  gutter: 1.5rem
  stack-gap: 1rem
  section-gap: 3rem
---

## Brand & Style
The design system is centered on the intersection of biological growth and technological precision. It targets urban farmers and indoor gardening enthusiasts who value both the "soul" of plants and the efficiency of automation. The brand personality is calm, nurturing, and transparent.

The aesthetic follows a **Modern Organic** direction. It blends the clean, systematic efficiency of **Minimalism** with **Tactile** influences from nature. This is achieved through wide-open spaces (representing fresh air), high-quality sans-serif typography (representing data precision), and soft, rounded UI elements (representing organic life). The UI should evoke a sense of quiet reliability, similar to a well-maintained greenhouse.

## Colors
This design system utilizes a palette derived from photosynthesis and natural geology.

- **Primary (Leaf Green):** Used for primary actions, success states, and healthy plant indicators. It is deep enough to provide high contrast against light backgrounds.
- **Secondary (Mint/Emerald):** Used for highlighting active states, progress bars, and soft accents.
- **Tertiary (Stone/Mist):** A soft, earthy neutral used for container backgrounds and subtle borders.
- **Neutral (Pristine White):** The primary canvas color, ensuring the interface feels airy and sterile in a high-tech sense.

The color mode is strictly **light**, prioritizing clarity and the "sunlight" feel necessary for a plant-focused dashboard.

## Typography
The typographic hierarchy balances bold, geometric confidence with functional legibility. 

**Montserrat** is reserved for high-level headings and data summaries (like pH levels or temperature readings) to provide a modern, tech-forward impact. **Inter** is used for all functional text, descriptions, and labels to ensure maximum readability in data-heavy environments. 

Large headings should use tighter letter spacing to appear more "designed," while labels utilize increased tracking for clarity at small sizes.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a "breathable" philosophy. 

- **Desktop:** A 12-column grid with generous 24px gutters. Content should be centered with a max-width of 1440px to prevent excessive scanning.
- **Mobile:** A single-column vertical stack with 20px side margins. 
- **Rhythm:** All spacing is based on a base unit of 8px. Cards and dashboard modules should use 24px internal padding to maintain the "airy" feel. 

Whitespace is treated as a functional element, used to separate different plant zones or sensor categories without the need for heavy lines.

## Elevation & Depth
Depth is created using **Ambient Shadows** and **Tonal Layers**. 

The background is a soft `neutral_color_hex` (#F8F9F7). Dashboard "tiles" or "cards" sit on top of this background with a pure white surface. To define these surfaces, use extremely soft, large-radius shadows (20-40px blur) with a very low opacity (3-5%) tinted with the `primary_color_hex` to give a "natural light" feel.

Avoid hard black shadows. Interaction depth (e.g., hovering over a plant card) should be signaled by a slight increase in shadow spread and a subtle upward translation (2-4px).

## Shapes
The shape language is **Rounded** to mirror the organic curves of leaves and water droplets. 

A standard corner radius of 8px (`0.5rem`) applies to buttons and small input fields. Larger containers, such as plant profile cards and sensor charts, use 16px (`1rem`) to feel more approachable. Circular elements are used exclusively for status indicators (connectivity, water level alerts) and profile avatars.

## Components
- **Buttons:** Primary buttons use a solid `primary_color_hex` with white text. Secondary buttons use a `tertiary_color_hex` background with primary-colored text. All buttons have 8px rounding.
- **Sensor Cards:** These are the heart of the dashboard. They should feature a large `display-lg` value (e.g., "72°") accompanied by a minimal line graph and a "Leaf Green" icon indicating health.
- **Status Chips:** Small, pill-shaped indicators (32px radius) used for "Connected," "Filtering," or "Harvest Ready." They use 10% opacity fills of the state color (green for success, amber for warning).
- **Inputs:** Text fields use a soft `stone grey` border that turns `leaf green` on focus. Backgrounds should be pure white.
- **Connectivity Icons:** Use thin-stroke (2px) iconography. Icons for water (droplets), light (sun/bulb), and nutrients (leaf) should be simplified and geometric.
- **Progress Rings:** For water levels or nutrient depletion, use circular progress indicators with rounded caps to maintain the organic aesthetic.