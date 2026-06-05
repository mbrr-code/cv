---
name: Precision & Prestige
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e2'
  on-secondary-container: '#646464'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1b1b'
  on-tertiary-container: '#848484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e4e2e2'
  secondary-fixed-dim: '#c8c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.4'
    letterSpacing: 0.1em
  caption:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
spacing:
  margin-page: 40mm
  gutter-grid: 24px
  stack-xl: 80px
  stack-lg: 48px
  stack-md: 24px
  stack-sm: 12px
---

## Brand & Style

The design system is rooted in the principles of the International Typographic Style (Swiss Design). It targets a high-end creative audience, prioritizing clarity, objectivity, and structural rigor. The emotional response is one of quiet authority and uncompromising quality, reflecting a background in luxury communication and public institutions.

The style is **Modern Minimalism**. It utilizes heavy whitespace as a functional element rather than a void, guiding the eye through a disciplined information hierarchy. The aesthetic avoids decorative flourishes, relying instead on the beauty of mathematical proportions, crisp alignment, and high-contrast monochromatic values to convey a sense of curated sophistication.

## Colors

The palette is a sophisticated monochromatic spectrum designed for high-end print and digital fidelity.

- **Primary (#1A1A1A):** Deep charcoal used for primary text and structural elements to ensure maximum legibility without the harshness of pure black.
- **Secondary (#4A4A4A):** Slate gray reserved for metadata, descriptions, and secondary labels to create tonal depth.
- **Accent (#000000):** Absolute black, used sparingly for heavy weights, hairline borders, or specific emphasis points.
- **Surface (#FFFFFF / #F9F9F9):** The canvas is crisp white, with subtle off-white tones used for background zoning if necessary.

The interaction between these shades should create a high-contrast environment that feels both architectural and expansive.

## Typography

This design system utilizes **Inter** exclusively to leverage its systematic, utilitarian nature. The hierarchy is built on extreme contrast in size and weight.

- **Scale:** Use `display-xl` for the name/main header to create a massive visual anchor.
- **Caps:** Use `label-caps` for section headers (e.g., EXPERIENCE, EDUCATION) to provide clear structural breaks.
- **Body:** `body-md` is the workhorse for descriptions, prioritizing high line-height for readability.
- **Details:** Use `caption` in Secondary Slate for dates and locations to separate them from primary content.

All typography must be aligned to a strict baseline grid to maintain the Swiss aesthetic.

## Layout & Spacing

The layout is optimized for **A4 Print**, utilizing a **fixed 12-column grid**.

- **Margins:** Generous 40mm margins on the top and sides create a "frame" effect, emphasizing the high-end editorial nature of the document.
- **Column Use:** Information should be distributed across the columns asymmetrically (e.g., labels spanning 3 columns, content spanning 9 columns) to create a dynamic but balanced feel.
- **Rhythm:** Vertical spacing follows a geometric progression. Use `stack-xl` between major sections and `stack-sm` between items within a list.
- **Alignment:** All elements must strictly adhere to the vertical grid lines. Text should be left-aligned (ragged right) to maintain a modern feel; never justify text.

## Elevation & Depth

In keeping with the Modern Minimalist and Swiss influence, this design system rejects shadows and blurs. Depth is achieved through **Tonal Layering** and **Line Work**.

- **Flat Hierarchy:** Elements exist on a single plane. Visual separation is created by the use of whitespace and the occasional 0.5pt hairline border in `Primary Charcoal`.
- **Zoning:** Use very light neutral fills (`#F9F9F9`) to define specific areas like a sidebar or a footer without adding the "weight" of a shadow.
- **Negative Space:** Depth is perceived through the "breathing room" around elements, making high-density areas feel more significant.

## Shapes

The shape language is strictly **Sharp (0px roundedness)**. 

To reflect the structured nature of public institutions and the precision of luxury communication, all containers, buttons, and dividers must have 90-degree corners. This reinforces the architectural and grid-based philosophy of the design system. Any visual accents (like color blocks or image placeholders) should maintain these crisp, unyielding edges.

## Components

### Buttons & Links
Primary actions should be styled as solid `Primary Charcoal` blocks with white `label-caps` text. Secondary actions use a 1px solid border with no fill.

### Input Fields / Forms
(If applicable for digital versions) Use a single bottom border (hairline) rather than a full box to maintain a minimal, "signed document" feel.

### Lists & Experience Items
Each experience item starts with a `label-caps` date in the left column. The right column contains the `headline-md` title, followed by `body-md` descriptions. Use a small square bullet (2px by 2px) if bullet points are necessary.

### Dividers
Use 0.5pt hairline strokes in `secondary_color_hex`. Dividers should rarely span the full page width; instead, use them to underline section headers or separate specific dates from descriptions.

### Tags / Skills
Use "Ghost Chips"—no background fill, just a 1pt `Primary Charcoal` border with `caption` text, providing a technical, cataloged look.