# Design System Specification

## 1. Overview & Creative North Star: "The Digital Institution"
This design system is engineered to transform administrative complexity into an experience of clarity, authority, and modern Congolese progress. We move away from the "government database" aesthetic toward a **High-End Editorial** framework.

**The Creative North Star: "Precision Transparency"**
The system rejects the heavy, shadows-and-gradients clutter of legacy software. Instead, it embraces an ultra-flat, architectural precision. We use "Airy Density"—the paradoxical combination of high information density (Linear/Vercel style) with generous, intentional negative space. The visual signature is defined by architectural 0.5px hairlines, glassmorphism, and a subtle `fractalNoise` grain that gives the digital interface a tactile, "paper-of-record" soul.

---

## 2. Colors & Surface Logic

### The Institutional Palette
The primary color `#115ea2` (derived from #4A87CE) is used sparingly to denote primary actions and state changes, ensuring its impact is never diluted.

*   **Primary:** `#115ea2` (The Authority)
*   **Surface:** `#f6f9ff` (The Canvas)
*   **Outline Variant:** `#c1c7d2` (The Hairline)

### The "No-Line" Rule & Surface Hierarchy
Traditional 1px borders are strictly prohibited for sectioning. We define boundaries through **Tonal Shifts** and the **0.5px Hairline**. 

| Tier | Token | Usage |
| :--- | :--- | :--- |
| **Lowest** | `surface_container_lowest` | The base "paper" layer for main content cards. |
| **Low** | `surface_container_low` | Background for the main application viewport. |
| **High** | `surface_container_high` | Subtle nesting (e.g., an inset data table within a page). |
| **Highest** | `surface_container_highest`| Hover states or distinct UI utility panels. |

**The Glass & Texture Rule:**
Navigation zones (Sidebar/Topbar) must use a semi-transparent `surface` color with a `12px` backdrop-blur. Apply the signature `fractalNoise` grain at 3% opacity as an overlay across the entire UI to kill the "plastic" feel of flat hex codes.

---

## 3. Typography: Plus Jakarta Sans
We use a high-contrast typographic scale to create a clear editorial hierarchy. **Plus Jakarta Sans** provides a geometric yet friendly tone that feels contemporary.

*   **Display (Display-LG/MD):** 600 Weight. Reserved for dashboard hero stats and major section titles. Use `-0.02em` letter spacing.
*   **Headlines:** 600 Weight. Used for page headers.
*   **Titles:** 500 Weight. Used for card titles and subsection headers.
*   **Body:** 400 Weight. Optimized for readability. Use `body-md` (0.875rem) for the majority of data-heavy views to maintain "Vercel-style" density.
*   **Labels:** 600 Weight, Uppercase, +0.05em tracking. Used for small metadata or "overlines."

---

## 4. Elevation & Depth: The Layering Principle
Since we are "Ultra-Flat," we do not use box-shadows to create depth. We use **Tonal Layering** and **Material Contrast**.

*   **The Layering Principle:** Depth is achieved by "stacking" surface tiers. A `surface_container_lowest` card sitting on a `surface_container_low` background creates a natural lift.
*   **The 0.5px Hairline:** Every container must be bounded by a 0.5px border using the `outline_variant` token. This provides "retina-sharp" definition without the visual weight of a standard border.
*   **Glassmorphism:** Navigation elements must feel like floating panes of glass. Use a subtle inner-border (1px, white at 10% opacity) on the top edge of glass elements to simulate light catching the edge of a lens.

---

## 5. Components

### Buttons & Inputs
*   **Primary Button:** Solid `primary` background. No border. 500 weight text. `0.25rem` (DEFAULT) corner radius. 
*   **Secondary/Ghost Button:** 0.5px `outline_variant` border. Background should be transparent or `surface_container_low`.
*   **Touch Targets:** All interactive elements must maintain a minimum height of `44px` for accessibility, despite the "tight" visual density.

### Input Fields
*   **Visual Style:** Flat. No inset shadows. Use `surface_container_lowest` for the fill.
*   **Focus State:** Switch border to `primary` (1px) and apply a subtle `surface_tint` (10% opacity) as a background glow—never a shadow.

### Cards & Lists (The "No-Divider" Rule)
*   **Forbid dividers:** Do not use lines to separate list items. Use vertical white space (8px–12px) or a 1-step shift in background color on hover.
*   **Nesting:** When a list is placed inside a card, the card uses `surface_container_lowest` and the list items use `surface_container_low` for zebra-striping or hover states.

### Navigation Zones (Sidebar/Topbar)
*   Must utilize the `backdrop-blur` and the signature grain texture.
*   Sidebar width should be generous (280px) to allow for clear "Airy Density."

---

## 6. Do’s and Don’ts

### Do
*   **DO** use the `0.5px` border for all containers. It is our visual signature.
*   **DO** use `surface` shifts to separate information.
*   **DO** utilize the grain texture on large background areas to provide "soul."
*   **DO** embrace white space. If a page feels crowded, increase the `gap` tokens rather than adding lines.

### Don't
*   **DON’T** use `box-shadow` or `drop-shadow`. If an element needs to pop, change its background color or add a 0.5px border.
*   **DON’T** use pure black `#000000` for text. Use `on_surface` (#131d24) to maintain the "Institutional" softness.
*   **DON’T** use rounded corners larger than `xl` (0.75rem) for containers. We want a structured, professional look, not a "bubbly" consumer look.
*   **DON'T** use 100% opaque, high-contrast borders. Always use the `outline_variant` or `outline` at 20-50% opacity.

---

## 7. Interaction States
*   **Hover:** Shift surface background by exactly one tier (e.g., from `low` to `high`).
*   **Active/Pressed:** 2% darken overlay or a slight scale down (98%).
*   **Disabled:** Reduce component opacity to 40% and use `surface_dim`.