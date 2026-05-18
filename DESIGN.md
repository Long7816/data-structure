---
name: Earth & Ethereal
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
  on-surface-variant: '#55423d'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#88726c'
  outline-variant: '#dcc1ba'
  surface-tint: '#9a442a'
  primary: '#87361d'
  on-primary: '#ffffff'
  primary-container: '#a64d32'
  on-primary-container: '#ffe0d8'
  inverse-primary: '#ffb59f'
  secondary: '#6b5c4c'
  on-secondary: '#ffffff'
  secondary-container: '#f4dfcb'
  on-secondary-container: '#716252'
  tertiary: '#50504d'
  on-tertiary: '#ffffff'
  tertiary-container: '#686864'
  on-tertiary-container: '#e9e7e3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb59f'
  on-primary-fixed: '#3a0a00'
  on-primary-fixed-variant: '#7c2e15'
  secondary-fixed: '#f4dfcb'
  secondary-fixed-dim: '#d7c3b0'
  on-secondary-fixed: '#241a0e'
  on-secondary-fixed-variant: '#524436'
  tertiary-fixed: '#e4e2dd'
  tertiary-fixed-dim: '#c8c6c2'
  on-tertiary-fixed: '#1b1c19'
  on-tertiary-fixed-variant: '#474744'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  headline-xl:
    fontFamily: Noto Serif TC
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Noto Serif TC
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-lg:
    fontFamily: Noto Serif TC
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.4'
  headline-md:
    fontFamily: Noto Serif TC
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.8'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  caption:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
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
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 80px
---

## Brand & Style
The design system embodies a "Refined Naturalist" aesthetic—a fusion of minimalist professional discipline and organic warmth. It is designed for high-end portfolios where the work needs breathing room and the interface acts as a sophisticated gallery frame.

The style leverages **Minimalism** through generous whitespace and a restricted palette, layered with **Glassmorphism** to provide a sense of depth and modernity. The emotional response is one of calm authority, tectonic stability, and artistic intentionality. Every interaction should feel intentional, utilizing smooth transitions to guide the user's eye across Traditional Chinese (zh-TW) typography.

## Colors
The palette is rooted in muted earth tones to evoke a sense of grounded professionalism. 

- **Primary (Deep Terracotta):** Used sparingly for call-to-actions, active states, and critical emphasis. It provides a striking contrast against the neutral base.
- **Secondary (Sand):** Serves as the primary surface color for subtle UI elements, dividers, and secondary buttons.
- **Tertiary (Creamy White):** The foundational background color. It is warm, reducing eye strain compared to pure white, and creates a "paper-like" quality.
- **Neutral (Warm Charcoal):** Used for primary text and iconography. It maintains high legibility while appearing softer and more sophisticated than pure black.

## Typography
The typography system prioritizes the structural beauty of Traditional Chinese characters. 

**Noto Serif** is utilized for headlines to convey an editorial, authoritative tone. For zh-TW, ensure the font-weight is sufficient to maintain stroke clarity on high-resolution displays. 

**Manrope** is used for body text and labels. Its modern, geometric construction provides a clean counterpoint to the serif headings. Body text uses a generous line height (1.6 - 1.8) to accommodate the visual density of Chinese characters, ensuring a pleasant reading experience. Labels and captions should utilize slightly increased letter spacing for a "designed" feel.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop to ensure portfolio content remains focused and balanced, transitioning to a fluid model for mobile devices.

- **Desktop:** A 12-column grid with a max-width of 1200px. Use large vertical margins (`stack-lg`) between major sections to emphasize the "Minimalist" aesthetic.
- **Mobile:** A 4-column fluid grid.
- **Rhythm:** Spacing follows an 8px base unit. Always lean towards "more space" rather than "less" to maintain the gallery-like atmosphere. Negative space is treated as a functional element that directs the user's focus.

## Elevation & Depth
Depth is achieved through a combination of **Glassmorphism** and **Ambient Shadows**.

1.  **Glassmorphism:** Navigation bars and modal overlays use a backdrop blur (12px - 20px) with a semi-transparent `Tertiary` fill (opacity 70-80%). A 1px subtle stroke in `Secondary` color reinforces the edges of these glass layers.
2.  **Ambient Shadows:** For floating elements like cards or buttons, use "long" shadows with very low opacity (5-8%). The shadow color should be tinted with the `Primary` terracotta hue to maintain warmth, avoiding sterile grey shadows.
3.  **Tonal Tiers:** Use subtle shifts between `Tertiary` (Creamy White) and `Secondary` (Sand) to define distinct content areas without needing heavy borders.

## Shapes
The shape language is "Softly Geometric." Elements use a 0.5rem base radius (`roundedness: 2`) to strike a balance between professional structure and organic approachability. 

- **Cards:** 1rem (`rounded-lg`) to accommodate the glassmorphic background blurs.
- **Interactive Elements:** Buttons and input fields use the base 0.5rem radius.
- **Imagery:** Portfolio images should either be perfectly sharp (0px) for a brutalist edge or follow the `rounded-lg` token for a softer, integrated look.

## Components
### Buttons
- **Primary:** Solid `Primary` (Terracotta) fill with white text. No shadow on idle, slight "lift" shadow on hover.
- **Ghost:** `Neutral` border (1px) with `Neutral` text. On hover, a subtle `Secondary` (Sand) background fade.

### Input Fields
- Transparent background with a bottom-only border (1px) in `Secondary`. On focus, the border transitions to `Primary` with a very soft, tinted outer glow.

### Cards
- Utilizes the glassmorphism effect. A subtle `Secondary` border, 16px backdrop blur, and a soft ambient shadow. Content inside should have generous padding (min 24px).

### Chips / Tags
- Small, uppercase `Label-md` text. Light `Secondary` background with 100px (pill) radius to distinguish them from structural blocks.

### Progress Bars / Transitions
- Use "Ease-in-out" curves for all hover states and page transitions (duration: 300ms). Movement should feel fluid and expensive, mimicking the motion of physical silk or paper.