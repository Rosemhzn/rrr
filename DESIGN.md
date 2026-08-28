---
name: Future-Inspirational Cinematic AI
colors:
  surface: '#101415'
  surface-dim: '#101415'
  surface-bright: '#363a3b'
  surface-container-lowest: '#0b0f10'
  surface-container-low: '#191c1e'
  surface-container: '#1d2022'
  surface-container-high: '#272a2c'
  surface-container-highest: '#323537'
  on-surface: '#e0e3e5'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#e0e3e5'
  inverse-on-surface: '#2d3133'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#bec6e0'
  on-tertiary: '#283044'
  tertiary-container: '#8990a8'
  on-tertiary-container: '#22293d'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#101415'
  on-background: '#e0e3e5'
  surface-variant: '#323537'
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 30px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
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
  container-max: 1440px
  gutter: 32px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style

The design system is engineered to evoke a sense of "Future-Inspirational" wonder. It targets creators, visionaries, and technologists who view AI not just as a tool, but as a medium for emotional storytelling. The visual language bridges the gap between high-end cinematic production and cutting-edge artificial intelligence.

The style is **Cinematic Modernism** with a heavy influence of **Glassmorphism**. It prioritizes deep, immersive backgrounds that allow vibrant "AI energy" accents to pop. The UI should feel like a premium editing suite or a high-end streaming platform—breathable, sophisticated, and deeply atmospheric. By leveraging semi-transparent layers and subtle glows, the design system creates a sense of depth and infinite possibility, reflecting the limitless nature of AI-driven creativity.

## Colors

The palette is anchored by the deep midnight of `#0F172A`, which provides a low-contrast, non-distracting canvas for high-impact content. 

- **Primary Glow (Electric Violet):** Used for primary actions and to represent the "soul" of the AI. It should be applied to buttons, active states, and as a soft radial blur behind key components.
- **Secondary Glow (Cyan):** Represents the "technical" precision of the AI. Used for data visualization, progress bars, and secondary interactive elements.
- **Surface Strategy:** Use varying opacities of the primary background for layering. Elements closer to the user should be lighter and more translucent, never purely opaque.
- **Typography:** Use Crisp White (`#F8FAFC`) for maximum legibility against dark backgrounds, with secondary text utilizing a 60-70% opacity to maintain hierarchy.

## Typography

This design system employs a dual-font strategy to balance impact with utility. 

- **Plus Jakarta Sans** is the voice of the brand. For Hero and Heading levels, use a wide, bold weight to create a "cinematic poster" feel. The tight letter spacing in large sizes adds a sense of precision and modern authority.
- **Inter** handles the heavy lifting of UI and body copy. It is selected for its exceptional legibility in dark mode and its neutral, technical character. 
- **Hierarchy:** Maintain large scale differences between headlines and body text to create a high-contrast, editorial layout. Labels should be small, all-caps, and tracked out to provide a technical, "HUD-like" (Heads-Up Display) aesthetic.

## Layout & Spacing

The layout philosophy is **Cinematic Fluidity**. It utilizes generous whitespace to allow video content and AI-generated imagery to breathe, preventing the UI from feeling cluttered or "SaaS-like."

- **Grid:** A 12-column grid for desktop with 32px gutters. On mobile, transition to a 4-column grid.
- **Sectioning:** Use large vertical gaps (120px+) between major sections to facilitate a storytelling scroll experience.
- **Safe Zones:** Content should be centered with wide horizontal margins (`64px` on desktop) to keep the focus on the heart of the screen, mimicking the aspect ratio of film.
- **Rhythm:** All spacing units are multiples of 8px to ensure a consistent, mathematical underlying structure.

## Elevation & Depth

In this dark, cinematic environment, depth is not created with shadows, but with **light and transparency**.

- **Glassmorphism:** Use `backdrop-filter: blur(20px)` on all primary containers. Combine this with a 1px border at 10% white opacity to define the edges of the "glass."
- **Luminance Stacking:** Higher elevation levels are represented by increasing the opacity of the glass surface (from 5% to 15% white) and adding a subtle, colored glow at the bottom of the element using the Primary or Secondary colors.
- **Atmospheric Depth:** Backgrounds should never be flat. Use large, soft radial gradients of Electric Violet and Cyan at 5-10% opacity in the corners of the viewport to create a sense of three-dimensional space.

## Shapes

The design system utilizes **Rounded (Level 2)** geometry to feel modern and accessible. 

- **Standard Containers:** Apply a 16px (`1rem`) radius to cards, input fields, and modals.
- **Large Components:** Hero sections or large video thumbnails should use the `rounded-xl` setting (24px / `1.5rem`) to soften the edges of the immersive content.
- **Buttons:** Primary buttons should be fully rounded (pill-shaped) to distinguish them as high-priority interactive elements.
- **Consistency:** Maintain a consistent corner radius within nested elements (e.g., a button inside a card should have a slightly smaller radius than the card itself for visual harmony).

## Components

### Buttons
- **Glowing Primary:** Filled with Electric Violet. Apply a `box-shadow` of the same color with a 20px blur at 30% opacity. Text is bold and white.
- **Glass Secondary:** Transparent background with a 1px white border (20% opacity) and heavy backdrop blur.

### Glass Cards
- Use for content blocks. These must have a subtle linear gradient border (top-left to bottom-right) going from White (20%) to Transparent to create a "light catch" effect on the edge.

### Input Fields
- Deep charcoal background (slightly lighter than the page) with a 1px border. On focus, the border glows Cyan and the backdrop blur increases.

### AI Progress/Chips
- Small, pill-shaped elements with a Cyan glow. Use for "AI Processing," "Generated," or "New" tags. These should have a slight animation—a "breathing" opacity effect.

### Immersive Backgrounds
- Every page should feature a background video or a high-quality, slow-moving grain texture to prevent the "static" feel of traditional web design. Components sit "above" this atmosphere.