---
name: NEXORA
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#ffb3ad'
  on-tertiary: '#68000a'
  tertiary-container: '#ff5451'
  on-tertiary-container: '#5c0008'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdad7'
  tertiary-fixed-dim: '#ffb3ad'
  on-tertiary-fixed: '#410004'
  on-tertiary-fixed-variant: '#930013'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  data-tabular:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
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
  unit: 4px
  container-padding: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is engineered for high-stakes financial environments, blending **Minimalism** with subtle **Glassmorphism** to create a "digital vault" aesthetic. The brand personality is authoritative yet innovative, evoking feelings of security, precision, and technological edge. 

The visual narrative relies on depth created through layered surfaces rather than flat colors. It utilizes a "Dark Mode First" philosophy, prioritizing high-contrast data visualization against a near-black substrate to minimize eye strain during long-form analysis.

## Colors
The palette is anchored in a deep charcoal/near-black space (`#020617`) to establish an elite, premium feel. 

- **Primary (Electric Violet):** Used for interactive states, progress indicators, and core brand moments.
- **Success (Emerald):** Strictly reserved for positive financial growth, profit indicators, and "Completed" statuses.
- **Danger (Rose):** Used for market losses, negative trends, and destructive actions.
- **Surface Strategy:** Use nested layers of grey. The background is darkest, with containers becoming progressively lighter (`#0F172A` to `#1E293B`) to indicate "elevation" toward the user.

## Typography
The typography system prioritizes clarity and high-density information architecture. 

- **Headlines:** Use **Hanken Grotesk** for its sharp, contemporary geometry. Tighten letter spacing on larger sizes to maintain a "high-end editorial" feel.
- **Body:** **Inter** provides maximum legibility for financial disclosures and interface labels.
- **Financial Data:** All numerical values, prices, and percentages must use **JetBrains Mono**. This ensures tabular alignment, allowing users to scan columns of numbers vertically without horizontal jitter.

## Layout & Spacing
This design system utilizes a **Fixed Grid** model for desktop (12 columns, 1200px max-width) and a **Fluid Grid** for mobile (4 columns). 

The spacing rhythm is built on a 4px baseline grid. Use generous margins (`24px`+) around major containers to emphasize the minimalist, "breathing" luxury aesthetic. Data-heavy tables should use condensed vertical padding (`8px`) to maximize information density while maintaining horizontal gutters of `16px` to prevent visual bleeding.

## Elevation & Depth
Depth is achieved through **Tonal Layers** supplemented by **Glassmorphism**. 

1. **Base Layer:** The darkest canvas (`#020617`).
2. **Surface Layer:** Cards and containers (`#0F172A`) with a subtle 1px border (`#334155`).
3. **Overlays/Modals:** Apply a backdrop blur (20px) with 60% opacity to create a frosted glass effect. This suggests a physical pane of glass hovering over the data.
4. **Shadows:** Use extremely soft, long-spread shadows (`0 20px 50px rgba(0,0,0,0.5)`) to lift primary action components. Avoid harsh, high-opacity shadows.

## Shapes
The shape language is "Soft-Modern." Use `16px` (rounded-lg) for main content cards and `8px` (rounded) for smaller interactive elements like input fields and buttons. 

Avoid 0px corners to prevent the UI from feeling too aggressive or "engineered." The generous rounding contrasts with the technical typography to create a more approachable, user-centric fintech experience.

## Components
- **Buttons:** Primary buttons use a solid Electric Violet fill with white text. Secondary buttons use a "Ghost" style with a 1px border and high-clarity labels.
- **Input Fields:** Use a dark, recessed background with a 1px border that glows (Primary Color) upon focus. Labels should be small and positioned above the field in `label-caps`.
- **Cards:** Content cards must feature a subtle top-down linear gradient (from `#1E293B` to `#0F172A`) to simulate light hitting the top edge.
- **Chips/Status:** Use low-opacity fills of the success/danger colors (e.g., 10% Emerald green) with high-opacity text for a sophisticated, non-vibrant "Indicator" look.
- **Data Visualizations:** Charts should use "Glowing" strokes—apply a 2px blur shadow in the same color as the trend line to simulate a neon-fiber optic display.