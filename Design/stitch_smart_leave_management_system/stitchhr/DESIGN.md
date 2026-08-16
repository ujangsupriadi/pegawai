---
name: StitchHR
colors:
  surface: '#fff8f3'
  surface-dim: '#e1d9cf'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fbf2e8'
  surface-container: '#f6ece3'
  surface-container-high: '#f0e7dd'
  surface-container-highest: '#eae1d7'
  on-surface: '#1f1b15'
  on-surface-variant: '#5c403b'
  inverse-surface: '#343029'
  inverse-on-surface: '#f8efe5'
  outline: '#916f69'
  outline-variant: '#e6bdb6'
  surface-tint: '#bd1304'
  primary: '#ba1002'
  on-primary: '#ffffff'
  primary-container: '#df301c'
  on-primary-container: '#fffdff'
  inverse-primary: '#ffb4a7'
  secondary: '#006875'
  on-secondary: '#ffffff'
  secondary-container: '#5ce6fd'
  on-secondary-container: '#006572'
  tertiary: '#8c4d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#af6200'
  on-tertiary-container: '#fffdff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a7'
  on-primary-fixed: '#400100'
  on-primary-fixed-variant: '#920800'
  secondary-fixed: '#9eefff'
  secondary-fixed-dim: '#4ad8ee'
  on-secondary-fixed: '#001f24'
  on-secondary-fixed-variant: '#004e59'
  tertiary-fixed: '#ffdcc1'
  tertiary-fixed-dim: '#ffb778'
  on-tertiary-fixed: '#2e1500'
  on-tertiary-fixed-variant: '#6c3a00'
  background: '#fff8f3'
  on-background: '#1f1b15'
  surface-variant: '#eae1d7'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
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
  lg: 40px
  xl: 64px
  gutter: 24px
  margin: 32px
---

## Brand & Style

The design system is built for a professional HRIS environment that balances corporate reliability with human warmth. The aesthetic leans into **Modern Corporate** with a **Tactile** edge, ensuring that data-heavy interfaces feel organized rather than overwhelming. 

The brand personality is authoritative yet helpful. By pairing a high-energy primary red with a soft, organic cream background, the system avoids the coldness of typical enterprise software. The focus is on clarity, reduced cognitive load for HR tasks, and a sense of "stitched" integration between different user roles (Employees, Managers, and Admins). Visuals are clean, utilizing generous whitespace and structured card-based layouts to prioritize readability and user focus.

## Colors

The palette is designed to create a hierarchy of urgency and action against a comfortable, low-strain background.

- **Primary (#DF301C):** Used for core branding, main navigational states, and primary "Commit" actions (e.g., Submit Request).
- **Secondary (#00B7CD):** Used for informational highlights, interactive accents, and "Manager" specific indicators to distinguish roles.
- **Accent (#FF9100):** Reserved for warnings, pending states, and secondary actions that require attention without the finality of the primary red.
- **Background (#FFF1D1):** The "Cream" surface reduces eye strain during long periods of data entry and distinguishes the product from standard white-label competitors.
- **Status Tints:** 
  - **Approved:** Success Green (#2D8A4E)
  - **Pending:** Accent Orange (#FF9100)
  - **Rejected:** Primary Red (#DF301C)

## Typography

This design system utilizes **Inter** exclusively to leverage its exceptional legibility in data-dense environments. 

- **Headlines:** Use Semi-Bold (600) or Bold (700) with slight negative letter spacing to maintain a compact, authoritative feel.
- **Body Text:** Regular weight (400) is used for all descriptive text. Ensure a line height of at least 1.5x for body text to maintain readability against the cream background.
- **Labels:** Used for table headers, status badges, and small captions. These should often be presented in uppercase with increased letter spacing (0.05em) to differentiate them from interactive body text.

## Layout & Spacing

The system employs a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

- **Rhythm:** An 8px base unit drives all spacing. 
- **Generous Padding:** Dashboards must use `lg` (40px) padding for main container edges to provide visual breathing room. 
- **Card Spacing:** Elements within a card use `md` (24px) spacing, while tight clusters (like a label and its input) use `xs` (4px).
- **Responsive Behavior:** On mobile, side margins shrink to 16px, and complex tables reflow into stacked card views to ensure the leave-request process remains functional on-the-go.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Soft Ambient Shadows**.

- **Level 0 (Base):** The Cream background surface (#FFF1D1).
- **Level 1 (Cards):** Pure White (#FFFFFF) surfaces with a subtle 1px border (#E5DBC1) and a very soft, diffused shadow (0px 4px 12px rgba(74, 69, 62, 0.05)).
- **Level 2 (Modals/Dropdowns):** Elevated white surfaces with a more pronounced shadow (0px 12px 24px rgba(74, 69, 62, 0.12)) to indicate temporary interaction layers.
- **Depth Cues:** Interactive elements like buttons should feel slightly "raised." When hovered, they don't move but their shadow intensity increases slightly to provide tactile feedback.

## Shapes

The shape language is **Rounded**, conveying an approachable and modern persona. 

- **Primary Containers:** Standard cards and containers use a 0.5rem (8px) corner radius.
- **Interactive Elements:** Buttons and input fields share the 0.5rem radius for a consistent "clickable" language.
- **Status Badges:** Use a "Pill" shape (rounded-full) to clearly distinguish metadata from primary content or buttons.
- **Avatars:** Always circular to provide a soft contrast to the structured rectangular grid of the dashboard.

## Components

### Buttons
- **Primary:** Background Primary Red, White text. High-contrast and bold.
- **Secondary:** Transparent background, Secondary Cyan border and text. Used for "Cancel" or "View Details."
- **Ghost:** No border, Neutral text. Used for utility actions in tables.

### Status Badges
- Small, pill-shaped components. 
- **Approved:** Light Green background with Dark Green text.
- **Pending:** Light Orange background (Accent) with Dark Orange text.
- **Rejected:** Light Red background (Primary) with Primary Red text.

### Data Tables
- Clean, no vertical borders. 
- Horizontal dividers should be subtle (#E5DBC1).
- Header row uses `label-md` typography with a subtle tint of the primary color in the background (5% opacity).

### Leave Request Cards
- Summarized views for the Employee dashboard.
- Includes a left-side accent bar colored by the status of the request to allow for quick scanning.

### Input Fields
- White background to pop against the cream page surface.
- 1px border (#D1C7AF). Focus state uses a 2px Secondary Cyan border.

### Role Switcher (Admin Only)
- A distinct component in the top navigation using the Secondary Cyan to remind the user they are viewing the system with elevated privileges.