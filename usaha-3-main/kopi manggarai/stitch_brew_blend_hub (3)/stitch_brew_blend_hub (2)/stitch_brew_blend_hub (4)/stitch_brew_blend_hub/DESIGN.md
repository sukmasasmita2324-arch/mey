---
name: Premium Botanica Brews
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#42493e'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#72796e'
  outline-variant: '#c2c9bb'
  surface-tint: '#3b6934'
  primary: '#154212'
  on-primary: '#ffffff'
  primary-container: '#2d5a27'
  on-primary-container: '#9dd090'
  inverse-primary: '#a1d494'
  secondary: '#855226'
  on-secondary: '#ffffff'
  secondary-container: '#ffbb85'
  on-secondary-container: '#7a491d'
  tertiary: '#393937'
  on-tertiary: '#ffffff'
  tertiary-container: '#50504d'
  on-tertiary-container: '#c4c2bf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bcf0ae'
  primary-fixed-dim: '#a1d494'
  on-primary-fixed: '#002201'
  on-primary-fixed-variant: '#23501e'
  secondary-fixed: '#ffdcc3'
  secondary-fixed-dim: '#fcb882'
  on-secondary-fixed: '#2f1500'
  on-secondary-fixed-variant: '#693b10'
  tertiary-fixed: '#e4e2de'
  tertiary-fixed-dim: '#c8c6c3'
  on-tertiary-fixed: '#1b1c1a'
  on-tertiary-fixed-variant: '#474744'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Work Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The design system centers on a "Modern Organic" aesthetic, blending the precision of high-end retail with the warmth of a local specialty café. It targets urban professionals and enthusiasts who value quality, aesthetics, and a moment of tranquility.

The style is a fusion of **Minimalism** and **Tactile** design. It utilizes expansive whitespace (cream-based) to let the rich product photography breathe, while subtle textures and soft elevation evoke a sense of physical presence. The emotional response should be one of "Ketenangan Premium" (Premium Calm)—inviting, sophisticated, and impeccably organized.

## Colors

The palette is inspired by the raw ingredients of the shop.

*   **Primary (Matcha Green):** A deep, saturated emerald (#2D5A27) used for primary actions, brand moments, and highlighting matcha-based selections.
*   **Secondary (Coffee Brown):** A warm, roasted amber (#8B572A) used for accents, category icons, and secondary buttons.
*   **Background (Cream):** A soft, off-white (#FDFBF7) serves as the primary canvas to reduce eye strain and provide a more premium feel than pure white.
*   **Neutral:** A near-black (#1A1A1A) for maximum legibility in typography and structural borders.

Success, warning, and error states should use desaturated versions of green, amber, and red to maintain the sophisticated mood.

## Typography

This design system uses **Plus Jakarta Sans** for headlines to provide a friendly yet modern Indonesian character, and **Work Sans** for body text to ensure high readability in product descriptions and menus.

*   **Headlines:** Should be set with tight letter-spacing to feel "locked" and intentional.
*   **Body Text:** Uses a generous line height (1.6) to ensure the Indonesian text, which can have longer words, remains airy and easy to scan.
*   **Labels:** Always uppercase with slight tracking for a professional, "labeled" look on small UI elements like price tags or category chips.

## Layout & Spacing

The design system employs a **Fluid Grid** with fixed maximum constraints. 

*   **Desktop:** 12-column grid with 24px gutters. Product cards typically span 3 or 4 columns.
*   **Mobile:** 4-column grid with 16px margins. Content is primarily stacked vertically.
*   **Spacing Rhythm:** All spacing must be multiples of 8px. Use 16px for internal component padding and 40px+ for section vertical separation to maintain the "premium" airy feel.
*   **Sidebars:** The shopping cart sidebar should occupy 25% of the viewport width on desktop, and 90% on mobile, sliding in from the right.

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**.

1.  **Level 0 (Base):** The Cream (#FDFBF7) background.
2.  **Level 1 (Cards/Surface):** Pure white (#FFFFFF) surfaces with a very soft, 10% opacity shadow (0px 4px 20px) to distinguish them from the cream base.
3.  **Level 2 (Modals/Sidebars):** Higher elevation with a 15% opacity shadow (0px 10px 40px) and a subtle 1px border in a slightly darker cream shade to define boundaries without being harsh.
4.  **Glassmorphism:** Use a light backdrop blur (12px) on the navigation bar to maintain context while scrolling through vibrant imagery.

## Shapes

The shape language is **Rounded**, reflecting the organic nature of coffee beans and tea leaves. 

*   **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) radius.
*   **Featured Elements:** Large product image containers and promotional banners use a 1rem (16px) radius to feel more inviting.
*   **Interactive Controls:** Checkboxes and radio buttons maintain consistent 4px and circular radii respectively.

## Components

*   **Buttons:** Primary buttons use the Matcha Green background with white text. Secondary buttons use a Coffee Brown outline. All buttons have a subtle hover transition where the background darkens by 5%.
*   **Product Cards:** A vertical stack featuring a high-resolution image at the top (1:1 aspect ratio), followed by the title in `headline-md`, price in `label-sm` (Green), and a subtle "Add" button.
*   **Search Bar:** A pill-shaped input with a soft inner shadow, using an icon for "Cari..." and a clear button.
*   **Modals:** Used for "Kustomisasi Pesanan" (Customization). Features a header with a close button, segmented controls for milk/sugar options, and a sticky footer with the total price and "Tambah ke Keranjang" button.
*   **Chips:** Used for dietary labels (e.g., "Vegan", "Sugar-Free"). Small, pill-shaped with light brown backgrounds and dark brown text.
*   **Lists:** Cart items should use a horizontal layout with a small thumbnail (64x64px), title, quantity toggle, and price.