---
name: Forge Fitness Elite
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#ebbbb4'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#b18780'
  outline-variant: '#603e39'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#690100'
  primary-container: '#ff5540'
  on-primary-container: '#5c0000'
  inverse-primary: '#c00100'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#c6c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#919191'
  on-tertiary-container: '#2a2a2a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930100'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Archivo Narrow
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 84px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Archivo Narrow
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Archivo Narrow
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
---

## Brand & Style
The design system embodies a premium, disciplined, and high-performance atmosphere tailored for an exclusive fitness clientele in Argentina. The brand personality is powerful yet restrained, favoring an "Elite Performance" aesthetic that avoids typical fitness clutter.

The visual style is a fusion of **High-Contrast Minimalism** and **Glassmorphism**. It utilizes a deep dark-mode foundation to evoke luxury and focus, punctuated by aggressive hits of Intense Red to signify energy and action. The interface should feel like a high-end physical gym space: dark, polished, and meticulously organized. Heavy whitespace is used strategically to create an editorial feel, ensuring that every element on the screen feels intentional and high-value.

## Colors
The palette is strictly monochromatic with a singular, high-intensity accent. 

- **Primary (Intense Red):** Used exclusively for primary calls to action, active states, and critical performance metrics. It represents the "Forge" fire.
- **Secondary (Dark Gray):** Used for surface levels, card backgrounds, and input fields to provide subtle separation from the abyss of the background.
- **Tertiary (Deep Black):** The canvas. Used for the primary background to create a "void" effect that allows content to pop.
- **Neutral (Pure White):** Reserved for high-readability text and primary icons. 

Avoid using mid-tone grays; maintain a stark contrast between elements to preserve the aggressive, premium feel.

## Typography
The typography system uses **Archivo Narrow** for headlines to achieve a tall, technical, and impactful look reminiscent of premium sports editorial. **Inter** provides a highly legible, neutral counterpoint for body copy and data.

Headlines should be set with tight letter spacing to maximize visual tension. Use the `display-lg` scale for hero sections and major section headers to command attention. `label-bold` should always be used in uppercase for metadata, categories, and small headers to maintain a disciplined, "archival" aesthetic.

## Layout & Spacing
The layout follows a **Fixed Grid** model on desktop to preserve the editorial, high-end feel, while transitioning to a fluid model on mobile. 

- **Desktop:** 12-column grid with a 1280px max-width. Use generous 64px outer margins to create a "frame" around the content.
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 20px margins.

Spacing rhythm is strictly based on an 8px base unit. For high-impact layouts, use "negative space as a feature"—leaving entire grid columns empty to drive focus toward specific imagery or typography.

## Elevation & Depth
Depth is created through **Glassmorphism** and **Tonal Layering** rather than traditional shadows.

1.  **Base Layer:** Pure Black (#000000).
2.  **Surface Layer:** Dark Gray (#1A1A1A) with 1px subtle borders (#ffffff at 10% opacity).
3.  **Glass Layer:** Backdrop-filter (blur: 20px) with a semi-transparent background (#1A1A1A at 60% opacity).

Avoid drop shadows unless necessary for floating action buttons. When used, shadows must be "Ambient Shadows": black, highly diffused (40px+ blur), and low opacity (50%). This keeps the interface feeling grounded and architectural.

## Shapes
This design system utilizes **Sharp (0px)** roundedness. Every element—from buttons and input fields to cards and images—must have 90-degree corners. 

This decision reinforces the "Forge" brand: steel, precision, and architectural strength. Sharp corners create a more aggressive, professional, and uncompromising visual language suitable for a high-end gym environment.

## Components
- **Buttons:** Primary buttons are Intense Red with White text, using a bold uppercase label. No border. Secondary buttons are transparent with a 1px White border.
- **Cards:** Use a Dark Gray (#1A1A1A) background with a 1px solid border (#FFFFFF at 10%). On hover, the border color shifts to Intense Red.
- **Glass Navbar:** Fixed top position. Uses the Glass Layer specification (20px blur). Border-bottom 1px (#FFFFFF at 10%).
- **Input Fields:** Bottom-border only (2px, White). When focused, the border transforms to Intense Red. Labels should be `label-bold` style above the field.
- **Chips/Status:** Small rectangular tags with 1px borders. For "Live" or "Active" states, use a solid Intense Red background.
- **Progress Bars:** Background is Dark Gray. The fill is Intense Red. Use thin (4px) height for a technical, precise look.
- **Interactive Transitions:** All hover states and page transitions should use a `cubic-bezier(0.16, 1, 0.3, 1)` easing function (Expo-out) for a snappy, high-performance feel.