---
name: Mint Glacé Home
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#3d4943'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#6d7a72'
  outline-variant: '#bccac1'
  surface-tint: '#006c4d'
  primary: '#006c4d'
  on-primary: '#ffffff'
  primary-container: '#3eb489'
  on-primary-container: '#00402d'
  inverse-primary: '#69dbad'
  secondary: '#555f6f'
  on-secondary: '#ffffff'
  secondary-container: '#d6e0f3'
  on-secondary-container: '#596373'
  tertiary: '#516161'
  on-tertiary: '#ffffff'
  tertiary-container: '#93a4a3'
  on-tertiary-container: '#2a3a3a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#86f8c8'
  primary-fixed-dim: '#69dbad'
  on-primary-fixed: '#002115'
  on-primary-fixed-variant: '#005139'
  secondary-fixed: '#d9e3f6'
  secondary-fixed-dim: '#bdc7d9'
  on-secondary-fixed: '#121c2a'
  on-secondary-fixed-variant: '#3d4756'
  tertiary-fixed: '#d4e6e5'
  tertiary-fixed-dim: '#b8cac9'
  on-tertiary-fixed: '#0e1e1e'
  on-tertiary-fixed-variant: '#3a4a49'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
  glass-bg: rgba(255, 255, 255, 0.7)
  glass-border: rgba(255, 255, 255, 0.4)
  status-online: '#10B981'
  status-warning: '#F59E0B'
typography:
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: 24px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  sensor-display:
    fontFamily: JetBrains Mono
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.05em
  sensor-label:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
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
  container-padding: 1.25rem
  stack-gap: 1rem
  grid-gutter: 0.75rem
  safe-area-bottom: 5rem
---

## Brand & Style

The design system embodies a **Modern Glacé** aesthetic—a sophisticated hybrid of high-fidelity glassmorphism and modern flat design. It targets tech-savvy homeowners and hobbyists who value a professional, app-like interface that feels both cutting-edge and approachable. 

The mood is defined by "High-Tech Serenity." By utilizing a refreshing Mint (#3EB489) as the single source of chromatic energy against a clinical, high-contrast background, the UI evokes a sense of cleanliness, precision, and intuitive control. The style moves away from the heavy, plastic feel of traditional neumorphism in favor of translucent layers, ultra-soft depth, and crisp typography.

Key visual pillars include:
- **Translucency:** Use of backdrop filters to create depth without clutter.
- **Micro-interactions:** Soft transitions that mimic physical light changes.
- **App-Centricity:** A mobile-first, contained layout that feels native to high-end smartphones.

## Colors

The palette is anchored by **Refreshing Mint**, used exclusively for primary actions, active states, and critical sensor highlights. 

- **Primary (Mint):** The heartbeat of the system. Used for toggles when "On," active navigation icons, and primary buttons.
- **Secondary (Slate):** Used for high-contrast text and grounding elements to ensure professionalism.
- **Neutral (Ghost White):** The primary background color to maintain a "clean room" laboratory feel.
- **Glass System:** Backgrounds for cards should utilize the `glass-bg` variable with a `backdrop-filter: blur(16px)` to create the signature glassmorphic effect. Surface borders should be thin and subtle using `glass-border`.

## Typography

The typographic hierarchy distinguishes between **Functional UI** (Plus Jakarta Sans) and **Data/Telemetrics** (JetBrains Mono).

- **Plus Jakarta Sans** provides a friendly, modern voice for titles, navigation, and descriptions. Use tighter letter-spacing for headlines to maintain a premium "editorial" look.
- **JetBrains Mono** is reserved strictly for sensor readings (temperature, humidity, light levels) and terminal logs. This monospaced font reinforces the "High-Tech" requirement and ensures data readability at a glance.
- **Mobile scaling:** For the mobile-first dashboard, keep `headline-lg` at 24px to ensure content remains the focus without overwhelming the small viewport.

## Layout & Spacing

This design system utilizes a **Mobile-First Fixed-Fluid hybrid**. The container is capped at **480px** to simulate a native app environment. 

- **Grid Model:** A simple 2-column grid for sensor cards and a 1-column stack for control panels.
- **Rhythm:** A base-8 spacing system is preferred, but 20px (`1.25rem`) is used for the primary outer container margins to give the "glass" elements breathing room.
- **Bottom Navigation:** A fixed bottom tab bar is essential. Content must include a `safe-area-bottom` of 80px (`5rem`) to prevent overlapping with the navigation bar.
- **Vertical Flow:** Prioritize a vertical scroll with sticky headers for the device connection status.

## Elevation & Depth

Depth is achieved through **Tonal Stacking** and **Subtle Shadows**, avoiding the heavy extrusions of neumorphism.

1.  **Level 0 (Base):** The neutral `#F8FAFC` background.
2.  **Level 1 (Cards):** Translucent glass surfaces (`glass-bg`) with a 1px white border at 40% opacity. Use a "Soft Glow" shadow: `0 10px 25px -5px rgba(62, 180, 137, 0.05)`.
3.  **Level 2 (Active Elements):** Primary Mint elements should have a soft drop shadow of the same hue: `0 4px 14px 0 rgba(62, 180, 137, 0.39)`.
4.  **Insets:** For terminal logs or "sunken" states (like a depressed button), use a soft inner shadow: `inset 2px 2px 5px rgba(0,0,0,0.05)`.

Always apply `backdrop-filter: blur(12px)` to any element with a Level 1 or higher elevation to maintain the glassmorphic theme.

## Shapes

The shape language is defined by **High-Radius Geometry**. Per the user request, the primary corner radius for cards and major containers is **24px**. 

- **Cards & Overlays:** Use 24px (`rounded-xl` in this system's scale).
- **Buttons & Inputs:** Use 12px or 16px to maintain a cohesive but distinct look from the larger cards.
- **Status Indicators:** Use full pill-shapes (999px) for connectivity badges and small chips.

The interaction of 24px corners with glass textures creates a "smooth pebble" feel that is characteristic of modern mobile OS design.

## Components

### Buttons
- **Primary:** Mint background, white text, 16px roundedness. Bold shadow on hover.
- **Glass/Secondary:** Translucent white background with a thin Mint border.
- **Icon Buttons:** Circular glass backgrounds with Mint-colored icons for actions like "Refresh" or "Settings."

### Cards (Sensor Monitor)
- **Structure:** 24px corner radius, glass effect.
- **Content:** The top-left features the `label-caps` category; the center features the `sensor-display` value; the bottom features a small sparkline or status text.

### Control Toggles
- Use "Switch" style components. When "On," the track is Mint (#3EB489). When "Off," the track is a soft grey-translucent.

### Terminal/Log
- Background: `#1F2937` (Secondary) with 80% opacity. 
- Font: `JetBrains Mono` in Mint or White.
- Border-radius: 16px.

### Device Connection Overlay
- A full-screen `backdrop-filter: blur(20px)` overlay.
- Central card with a high-quality illustration or icon of the BLE device and a large "Connect" button in Mint.

### Navigation Tab Bar
- Position: Fixed bottom.
- Style: Glassmorphic bar with blurred background. Active icons use the Primary Mint color with a small dot indicator underneath.
