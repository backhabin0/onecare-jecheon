---
name: One Care Premier Design System
colors:
  surface: '#f0fcf8'
  surface-dim: '#d1dcd9'
  surface-bright: '#f0fcf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#ebf6f2'
  surface-container: '#e5f0ec'
  surface-container-high: '#dfebe7'
  surface-container-highest: '#dae5e1'
  on-surface: '#131d1b'
  on-surface-variant: '#404945'
  inverse-surface: '#283230'
  inverse-on-surface: '#e8f3ef'
  outline: '#707974'
  outline-variant: '#bfc9c3'
  surface-tint: '#2d6956'
  primary: '#003528'
  on-primary: '#ffffff'
  primary-container: '#0a4d3c'
  on-primary-container: '#81bda7'
  inverse-primary: '#96d3bc'
  secondary: '#7c5800'
  on-secondary: '#ffffff'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#003528'
  on-tertiary: '#ffffff'
  tertiary-container: '#004e3b'
  on-tertiary-container: '#39c79f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b2efd8'
  primary-fixed-dim: '#96d3bc'
  on-primary-fixed: '#002117'
  on-primary-fixed-variant: '#10503f'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#75f9cf'
  tertiary-fixed-dim: '#55ddb4'
  on-tertiary-fixed: '#002117'
  on-tertiary-fixed-variant: '#00513e'
  background: '#f0fcf8'
  on-background: '#131d1b'
  surface-variant: '#dae5e1'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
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
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is built on the pillars of **Trust, Hygiene, and Professionalism**. Moving away from the aggressive industry-standard blues, this system adopts a sophisticated "Health-First" aesthetic. It utilizes a refined **Corporate Modern** style with subtle **Minimalist** influences to communicate a premium service tier that treats plumbing as an essential component of home wellness.

The target audience consists of discerning homeowners and property managers who value efficiency and cleanliness. The UI should evoke a sense of calm and reliability, ensuring users feel that their emergency is being handled by a methodical, high-end professional service. High-quality whitespace and crisp, functional typography are prioritized to reduce cognitive load during stressful utility crises.

## Colors
This design system utilizes a palette centered on **Deep Forest Green**, which establishes a grounded, authoritative presence associated with health and environmental responsibility. 

- **Primary (Deep Forest Green):** Used for headers, primary buttons, and critical brand identifiers.
- **Secondary (Golden Yellow):** Reserved exclusively for high-priority Call-to-Actions (CTAs) such as "Emergency Service" or "Book Now" buttons to ensure immediate visibility.
- **Accents (Mint & Grey):** **Mint White** is the primary background color to maintain a "sterile and clean" feel, while **Cool Grey** is used for secondary containers, dividers, and subtle background shifts.
- **Tertiary (Bright Mint):** Used for success states, icons, and small graphic highlights to reinforce the concept of flowing, clean water.

## Typography
The design system employs **Inter** for its exceptional legibility and systematic, professional appearance. The scale is designed to be highly functional, with a clear hierarchy that guides the user through service descriptions and pricing.

For mobile devices, display headings scale down to maintain balance, while body text remains at a generous 16px to ensure accessibility for all age groups. Tight letter spacing is used on larger headings to give the brand a modern, editorial feel, while labels utilize slightly increased tracking for clarity in navigation and small UI elements.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a maximum container width of 1280px for desktop. It uses an 8px base unit to create a consistent rhythmic scale.

- **Desktop:** 12-column grid with 24px gutters. Large vertical spacing (80px+) between sections to emphasize the premium, "uncluttered" nature of the service.
- **Tablet:** 8-column grid with 20px gutters. Vertical margins reduced to 48px.
- **Mobile:** 4-column grid with 16px gutters and 16px side margins. 

Layouts should favor asymmetrical balance where images of clean, finished work are given significant visual weight against structured text blocks.

## Elevation & Depth
To maintain a modern and clean aesthetic, this design system uses **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Level 0 (Base):** Mint White (#f7fcfb).
- **Level 1 (Cards/Containers):** Pure white background with a subtle 1px border in Cool Grey (#e0e8e6) or a very soft, diffused ambient shadow (Alpha 4%, Blur 12px, Y 4px).
- **Interactive States:** Elements lift slightly on hover using a slightly more pronounced shadow (Alpha 8%) to indicate clickability.
- **Overlays:** Modals and bottom sheets use a high-blur backdrop filter (Glassmorphism) to keep the user grounded in their current context.

## Shapes
The shape language is defined as **Rounded**, utilizing a 0.5rem (8px) base radius. This strikes a balance between the precision of engineering (sharp) and the approachability of a home service (soft).

- **Standard Elements:** 8px radius for buttons and input fields.
- **Feature Cards:** 16px radius (`rounded-lg`) to create a friendlier, more premium container for service highlights.
- **Badges/Tags:** Fully rounded (pill-shaped) to distinguish them from interactive buttons.

## Components
Consistent component styling reinforces the brand's premium positioning:

- **Buttons:** 
  - *Primary:* Deep Forest Green with white text for standard navigation.
  - *Emergency/CTA:* Golden Yellow with high-contrast dark forest green text for maximum visibility.
  - *Ghost:* Transparent with Deep Forest Green border for secondary actions.
- **Cards:** White surfaces with 16px padding and 8px rounded corners. Use subtle borders instead of shadows to maintain a "clean" feel.
- **Input Fields:** Large tap targets (48px height) with Cool Grey backgrounds and 8px rounding. Focus states should use a 2px Deep Forest Green border.
- **Chips/Status:** Use the Tertiary Mint for "Available" or "Complete" statuses, and a soft red for "Urgent."
- **Emergency Float:** A persistent, circular Golden Yellow button in the bottom right corner for mobile users to "Call Now" instantly.
- **Service Lists:** Use custom iconography (monoline, Deep Forest Green) to represent different plumbing issues, separated by thin Cool Grey dividers.