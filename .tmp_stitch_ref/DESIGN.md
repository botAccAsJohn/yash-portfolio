---
name: The Design System
colors:
  surface: '#faf8ff'
  surface-dim: '#d4d9ee'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#e9edff'
  surface-container-high: '#e2e7fc'
  surface-container-highest: '#dde2f6'
  on-surface: '#151b2a'
  on-surface-variant: '#474741'
  inverse-surface: '#2a303f'
  inverse-on-surface: '#edf0ff'
  outline: '#787770'
  outline-variant: '#c8c7be'
  surface-tint: '#5f5e5a'
  primary: '#5f5e5a'
  on-primary: '#ffffff'
  primary-container: '#f5f2ec'
  on-primary-container: '#6f6e69'
  inverse-primary: '#c9c6c1'
  secondary: '#585e6f'
  on-secondary: '#ffffff'
  secondary-container: '#dadff3'
  on-secondary-container: '#5d6273'
  tertiary: '#7e5700'
  on-tertiary: '#ffffff'
  tertiary-container: '#fff0de'
  on-tertiary-container: '#926600'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2dc'
  primary-fixed-dim: '#c9c6c1'
  on-primary-fixed: '#1c1c18'
  on-primary-fixed-variant: '#474743'
  secondary-fixed: '#dde2f6'
  secondary-fixed-dim: '#c1c6da'
  on-secondary-fixed: '#151b2a'
  on-secondary-fixed-variant: '#414657'
  tertiary-fixed: '#ffdeac'
  tertiary-fixed-dim: '#fdbb41'
  on-tertiary-fixed: '#281900'
  on-tertiary-fixed-variant: '#5f4100'
  background: '#faf8ff'
  on-background: '#151b2a'
  surface-variant: '#dde2f6'
typography:
  display-2xl:
    fontFamily: Playfair Display
    fontSize: 120px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-xl:
    fontFamily: Playfair Display
    fontSize: 96px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-xl-mobile:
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
  body-lg:
    fontFamily: Syne
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Syne
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  ui-label:
    fontFamily: Syne
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
  code-snippet:
    fontFamily: Syne
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
spacing:
  container-max: 1440px
  gutter: 32px
  margin-desktop: 64px
  margin-mobile: 24px
  section-gap: 160px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is built upon the concept of **Editorial Tension**—the deliberate juxtaposition of classical elegance and modern technical precision. It targets a high-end developer audience where code is viewed as craft. 

The aesthetic is rooted in **Refined Minimalism**. It avoids the softness of standard SaaS interfaces in favor of the sharp, high-contrast layouts found in premium print journals. The emotional response should be one of quiet confidence, authority, and meticulous attention to detail. Key visual drivers include:
*   **Intentional Negative Space:** Large "breathing rooms" that force focus onto singular elements.
*   **Asymmetrical Balance:** Using the "broken grid" technique to create dynamic energy without sacrificing legibility.
*   **Tactile Digitalism:** Interfaces that feel like physical paper spreads, utilizing high-contrast typography and subtle structural lines.

## Colors

The palette is restricted to three functional pillars to maintain a high-tension, premium feel. Gradients are strictly prohibited.

*   **Primary Surface (#F5F2EC):** A warm, parchment-like off-white used for the majority of background surfaces to reduce eye strain and provide a sophisticated backdrop for dark text.
*   **The Anchor (#0C1220):** A deep, ink-like navy used for primary typography, borders, and high-contrast "hero" sections. This replaces standard blacks for a richer, more expensive feel.
*   **The Electric Accent (#E8A930):** A sharp amber-gold reserved exclusively for interactive triggers, progress indicators, and critical highlights. Use sparingly to maintain its impact.
*   **Structural Monochrome:** Dividers and borders utilize the Anchor navy at low opacities (10–20%) or solid thin lines to define space without cluttering the visual field.

## Typography

Typography is the primary vehicle for the editorial aesthetic. The system relies on a high-contrast pairing:

1.  **The Display (Playfair Display):** Used for large-scale headlines. It should be set with tight line-heights and slight negative letter-spacing to create a dense, "ink-on-paper" look.
2.  **The Grotesque (Syne):** Used for body copy, navigation, and UI labels. Syne provides a modern, slightly avant-garde feel that balances the traditional serif.
3.  **Hierarchy Rule:** Headlines should be unapologetically large. For display sizes (96px+), the text may intentionally overlap grid boundaries or background containers to create "high-tension" layouts.

## Layout & Spacing

This design system employs a **12-column fixed-width grid** (1440px max) for desktop, centered within the viewport. However, the system encourages "Breaking the Grid":

*   **Grid Breaks:** Images or secondary text blocks should occasionally shift 1-2 columns outside of the primary content container to create an editorial spread feel.
*   **Vertical Rhythm:** Use aggressive vertical spacing (`section-gap`) between major modules to emphasize the "minimalist" aspect.
*   **Overlaps:** Floating elements (like tech pills or small captions) can overlap the borders of project cards or images, mimicking the layout of a modern design magazine.
*   **Mobile Adaptivity:** On mobile, the grid collapses to a 4-column system with generous top/bottom padding to maintain the sense of luxury and space.

## Elevation & Depth

To maintain the "premium editorial" look, this design system avoids traditional drop shadows and blurs. Depth is achieved through **Structural Layering** and **Bold Borders**:

*   **Z-Axis Layering:** Depth is conveyed by overlapping flat elements. For example, a project title in Ink Navy might overlap an image container.
*   **Hard Borders:** Instead of shadows, use 1px or 2px solid lines (#0C1220) to define boundaries. 
*   **High-Contrast Backgrounds:** Using full-bleed sections of Ink Navy against the Off-White primary surface creates a natural "depth" effect without needing CSS effects.
*   **Flat Stacking:** Interactive elements like cards do not lift on hover; instead, they might reveal a subtle border change or a solid color fill shift.

## Shapes

The shape language is **Strictly Geometric and Sharp**. 

All buttons, cards, input fields, and image containers must have a **0px border radius**. This reinforces the "architectural" and "editorial" precision of the design system. Roundness is perceived as "soft" or "friendly," which contradicts the intended "sharp" and "technical" persona of this portfolio.

The only exception to the sharp rule is for specialized UI elements like "pills" used for tech stacks, which may use a full pill radius to create a distinct visual contrast against the otherwise rigid grid.

## Components

### Navigation
The navigation is a **Sticky Minimal Bar**. It should be ultra-thin, using a transparent background that blurs slightly or a solid Off-White background with a 1px Navy bottom border. Links are in Syne, uppercase, with a hover state that triggers a strikethrough or an Amber-Gold color shift.

### Buttons
Buttons are high-contrast rectangles.
*   **Primary:** Solid Ink Navy background with Off-White text. No radius.
*   **Secondary:** 1px Ink Navy border with transparent background.
*   **Action:** On hover, the Primary button shifts to Amber-Gold.

### Project Cards
Project cards should feel like a **Magazine Spread**. This means the image should occupy roughly 60-70% of the card area, with the headline (Playfair Display) overlapping the image edge. Meta-data (Year, Role) should be set in small UI labels.

### Monochrome Tech Pills
Tech stack indicators are small, monochrome capsules. They use a 1px Navy border and Navy text. They are the only rounded elements in the system, providing a visual break from the sharp corners of the cards they sit on.

### Subtle Borders
Use a `1px` stroke for all structural divisions. Where the layout feels too heavy, reduce the border opacity to 15% rather than changing the color.