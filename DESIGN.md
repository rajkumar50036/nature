---
name: EcoSphere
colors:
  surface: '#f9faf2'
  surface-dim: '#d9dbd3'
  surface-bright: '#f9faf2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4ec'
  surface-container: '#edefe7'
  surface-container-high: '#e8e9e1'
  surface-container-highest: '#e2e3db'
  on-surface: '#1a1c18'
  on-surface-variant: '#434843'
  inverse-surface: '#2f312c'
  inverse-on-surface: '#f0f1e9'
  outline: '#737973'
  outline-variant: '#c3c8c1'
  surface-tint: '#4d6453'
  primary: '#061b0e'
  on-primary: '#ffffff'
  primary-container: '#1b3022'
  on-primary-container: '#819986'
  inverse-primary: '#b4cdb8'
  secondary: '#45636f'
  on-secondary: '#ffffff'
  secondary-container: '#c5e5f4'
  on-secondary-container: '#496774'
  tertiary: '#320902'
  on-tertiary: '#ffffff'
  tertiary-container: '#4d1d11'
  on-tertiary-container: '#c9816f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d0e9d4'
  primary-fixed-dim: '#b4cdb8'
  on-primary-fixed: '#0b2013'
  on-primary-fixed-variant: '#364c3c'
  secondary-fixed: '#c8e7f7'
  secondary-fixed-dim: '#accbda'
  on-secondary-fixed: '#001f29'
  on-secondary-fixed-variant: '#2d4b57'
  tertiary-fixed: '#ffdad2'
  tertiary-fixed-dim: '#ffb4a2'
  on-tertiary-fixed: '#380d04'
  on-tertiary-fixed-variant: '#6f3729'
  background: '#f9faf2'
  on-background: '#1a1c18'
  surface-variant: '#e2e3db'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1280px
---

## Brand & Style
The design system is rooted in the "Organic Modernism" movement—a synthesis of high-end editorial aesthetics and sustainable technology. It targets an audience that values environmental stewardship without sacrificing professional sophistication. The UI must evoke a sense of calm, reliability, and immersion, as if the user is stepping into a curated digital conservatory.

The style leverages **Minimalism** with a heavy emphasis on high-quality nature photography and white space, punctuated by **Glassmorphism** for navigation and **Tactile** elements that feel soft and organic. The visual narrative is driven by large-scale imagery, allowing the UI to act as a quiet, supportive frame for the natural world.

## Colors
This design system utilizes a palette inspired by the transition from forest floors to open coastlines.

- **Primary (Forest & Moss):** `#1B3022` (Deep Forest) serves as the primary text and high-action color. `#4E6148` (Moss) is used for active states and secondary branding.
- **Secondary (Earth & Water):** `#4F6D7A` (Slate Blue) provides a professional contrast for data and links, while `#7D6B5D` (Earthy Brown) adds warmth to structural dividers.
- **Accents:** `#F2E3D5` (Soft Sand) is used for highlight containers, and `#D68C7A` (Muted Terracotta) is reserved for notifications or specific call-to-action emphasis.
- **Backgrounds:** The interface avoids pure white to reduce glare, utilizing `#F8F9F1` (Light Sage) for the main canvas and `#FCFCFA` for secondary cards.

## Typography
The typographic hierarchy relies on a high-contrast serif for narrative elements and a neutral sans-serif for functional data.

- **Playfair Display** handles all headlines and large display quotes. It should be used with tighter letter-spacing in larger formats to maintain an editorial feel.
- **Inter** provides clarity for body copy and UI labels. Use medium and semi-bold weights for hierarchy within forms and navigational elements.
- **Scaling:** Large display headings should scale down aggressively on mobile to ensure readability and prevent excessive line breaks.

## Layout & Spacing
The design system employs a **Fixed Grid** model on desktop and a **Fluid Grid** on mobile devices.

- **Desktop:** 12-column layout with a 1280px max-width. Gutters are fixed at 24px to provide ample "breathing room" between content blocks.
- **Mobile:** 4-column layout with 16px margins.
- **Rhythm:** Spacing follows a strict 8px linear scale. Use larger gaps (64px+) between distinct thematic sections to emphasize the minimalist aesthetic. Content should be grouped logically using smaller increments (16px, 24px) to maintain proximity.

## Elevation & Depth
Depth is expressed through a combination of **Glassmorphism** and **Ambient Shadows**.

1.  **Frosted Glass:** Navigation bars and sticky headers use a 20px backdrop blur with a 60% transparent background of the `neutral_color`. A 1px subtle white stroke defines the edge.
2.  **Shadows:** Cards and modal containers utilize "Botanical Shadows"—very soft, diffused shadows (40px-60px blur) with a slight green-tinted hex (`#1B3022` at 5% opacity). This avoids the "dirty" look of pure black shadows.
3.  **Tonal Stacking:** For internal dashboards, depth is created by placing white cards on the Light Sage background, rather than using heavy shadows.

## Shapes
The shape language is "Organic Geometric." While the grid is structured, the elements themselves are softened to mimic the lack of harsh angles in nature.

- **Standard Elements:** Buttons and input fields use a 0.5rem (8px) corner radius.
- **Containers:** Large image cards and featured modules use 1.5rem (24px) to emphasize the soft, approachable feel.
- **Interactive States:** On hover, rounded corners may subtly increase or the element may slightly "swell" via a transform scale, suggesting life and responsiveness.

## Components
- **Buttons:** Primary buttons are solid Forest Green with white Inter text. Secondary buttons are Ghost-style with a 1px Slate Blue border. Interaction includes a "shimmer" effect—a subtle diagonal gradient light sweep—on hover.
- **Cards:** Use high-quality nature photography as the top half or full background. Content overlays on cards should use the frosted glass effect for legibility.
- **Navigation:** Minimalist icons with text labels only appearing on hover or active states. The main nav bar uses the `backdrop-filter: blur(20px)` property.
- **Input Fields:** Bottom-border only or very light sage-filled containers with rounded tops. Focus states should transition the border color to Moss Green.
- **Chips/Badges:** Pill-shaped (`rounded-xl`) with low-saturation background colors like Soft Sand or Light Moss.
- **Lists:** Separated by thin, Earthy Brown horizontal lines at 10% opacity, maintaining a clean, airy feel.