---
name: Lotus Wood Finish Design System
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#504441'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#827470'
  outline-variant: '#d4c3be'
  surface-tint: '#77574d'
  primary: '#442a22'
  on-primary: '#ffffff'
  primary-container: '#5d4037'
  on-primary-container: '#d4ada1'
  inverse-primary: '#e7bdb1'
  secondary: '#b02f00'
  on-secondary: '#ffffff'
  secondary-container: '#ff5722'
  on-secondary-container: '#541100'
  tertiary: '#003909'
  on-tertiary: '#ffffff'
  tertiary-container: '#005312'
  on-tertiary-container: '#77c772'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd0'
  primary-fixed-dim: '#e7bdb1'
  on-primary-fixed: '#2c160e'
  on-primary-fixed-variant: '#5d4037'
  secondary-fixed: '#ffdbd1'
  secondary-fixed-dim: '#ffb5a0'
  on-secondary-fixed: '#3b0900'
  on-secondary-fixed-variant: '#862200'
  tertiary-fixed: '#a3f69c'
  tertiary-fixed-dim: '#88d982'
  on-tertiary-fixed: '#002204'
  on-tertiary-fixed-variant: '#005312'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  product-title:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
  price-lg:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '700'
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
  container-max: 1280px
  gutter: 1rem
  section-padding: 4rem
  card-gap: 1rem
  stack-xs: 0.25rem
  stack-sm: 0.5rem
  stack-md: 1rem
---

## Brand & Style
The brand personality for this design system is **Professional, Energetic, and Premium**. It bridges the gap between industrial reliability and high-end residential luxury. The UI evokes a sense of "instant transformation"—showcasing how a simple coating can elevate a space to a villa-grade aesthetic.

The visual style is **High-Contrast / Modern**, heavily influenced by the high-velocity "Social-Commerce" aesthetics of Shopee and TikTok Shop. This involves using high-density information layouts, frequent use of promotional badges, and real-time urgency triggers (like countdowns) to drive conversion, all while maintaining a sophisticated "High-End Architectural" backdrop through photography.

## Colors
This design system utilizes a high-contrast palette to drive user action while maintaining brand authority:
- **Deep Wood Brown (#5D4037):** Used for structural elements, navigation, and primary headings to establish trust and link the UI to the physical product (wood paint).
- **Vibrant Orange (#FF5722):** The "Conversion Layer." Reserved strictly for CTAs, sale prices, countdown timers, and "Flash Sale" indicators. 
- **Clean White (#FFFFFF):** The canvas. Used to keep the "High-Energy" layout from feeling cluttered.
- **Success Green (#2E7D32):** Used for "In Stock" labels and verified purchase badges.

## Typography
The typography strategy balances "Impact" with "Readability." 

**Montserrat** is used for all major headings and price points to provide a geometric, modern, and "loud" advertising feel. The heavy weights (700-800) are essential for the high-energy e-commerce aesthetic.

**Be Vietnam Pro** is selected for body text and product descriptions. It offers a contemporary, approachable feel that is highly legible in dense card layouts typical of mobile-first shopping interfaces. 

Price displays should always use Montserrat Bold to ensure they stand out against descriptive text.

## Layout & Spacing
The layout follows a **Fluid Grid** model with high-density components. 
- **Desktop:** 12-column grid with 24px gutters. Product listings use a 4 or 5-column span.
- **Mobile:** 2-column "Infinite Scroll" grid for product cards to emulate the TikTok/Shopee shop experience.
- **Visual Rhythm:** Use tight spacing (`stack-xs` and `stack-sm`) within product cards to group badges, prices, and titles closely, creating an "urgent" information-heavy look. Use generous `section-padding` between major content blocks (Hero, Flash Sale, Gallery) to allow the luxurious photography to breathe.

## Elevation & Depth
This design system uses **Tonal Layers** combined with **Ambient Shadows** to create a "pop-out" effect for high-priority items:
- **Base Level (0):** Pure white background for the main canvas.
- **Surface Level (1):** Light grey (#F5F5F5) for section backgrounds to separate product categories.
- **Card Level (2):** White cards with a subtle, soft shadow (0px 4px 20px rgba(0,0,0,0.08)) to make products appear tactile and clickable.
- **Urgency Level (3):** Floating action buttons and "Add to Cart" bars use a stronger shadow with a hint of the secondary color (0px 8px 24px rgba(255, 87, 34, 0.2)) to draw the eye.

## Shapes
A **Rounded (0.5rem)** language is applied across the system. This provides a modern, friendly feel that softens the "industrial" nature of paint products.
- **Buttons & Chips:** Use `rounded-lg` (1rem) to appear inviting and touch-friendly.
- **Product Cards:** Use `rounded-lg` for the container, but the image inside should have its top corners rounded to match.
- **Sale Badges:** Often use a "Ticket" shape or pill-shape to distinguish from standard UI elements.

## Components
- **Product Cards:** Must include a high-resolution wood texture thumbnail, a "Flash Sale" progress bar (if applicable), and a floating "Heart" icon for favorites.
- **Buttons:** 
    - *Primary:* Solid Orange (#FF5722) with White bold text. 
    - *Secondary:* Outline Deep Brown (#5D4037) for "View Details."
- **Badges:** Small, high-contrast labels (e.g., "Best Seller," "Extra Durable") placed in the top-left corner of product images. Use semi-transparent dark backgrounds or solid Orange.
- **Countdown Timers:** Bold Montserrat numbers in a "Boxed" style with a Deep Brown background and Orange accents to drive urgency.
- **Input Fields:** Clean white fills with 1px Deep Brown borders on focus.
- **Flash Sale Bar:** A horizontal section with a vibrant orange gradient background and high-motion graphics (e.g., lightning bolts) to house the countdown and top-selling items.