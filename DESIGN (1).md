# Design System Strategy: The Atmospheric Inventory

## 1. Overview & Creative North Star
### The Creative North Star: "The Crystalline Warehouse"
In traditional inventory SaaS, data is often trapped in rigid, claustrophobic grids. This design system breaks that "template" monotony by treating the dashboard as an ethereal, organized workspace. We move away from the "industrial" feel of logistics and toward a "high-end editorial" experience.

The system prioritizes **Atmospheric Depth**. By leveraging glassmorphism, intentional asymmetry, and tonal layering, we transform a data-heavy environment into a breathable, premium interface. The goal is to make the user feel like a "Digital Curator" rather than a data entry clerk. We achieve this by letting the UI "breathe" through generous white space and soft, overlapping surfaces that mimic high-end architectural materials.

---

## 2. Colors & Surface Philosophy
The palette is rooted in professional sophistication, moving beyond "standard blue" into a spectrum of atmospheric tints.

### The "No-Line" Rule
**Explicit Instruction:** Traditional 1px solid borders are strictly prohibited for sectioning. We define space through "Volume, not Lines." Boundaries are created via:
- **Tonal Shifts:** Placing a `surface_container_lowest` card atop a `surface_container_low` background.
- **Negative Space:** Using the spacing scale to create distinct visual islands.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of frosted glass and fine paper. 
- **Base Layer:** `background` (#f8f9fa).
- **Secondary Sections:** `surface_container_low` (#f1f4f5).
- **Primary Content Cards:** `surface_container_lowest` (#ffffff).
- **Active/Floating Elements:** `primary_container` (#65a7ef) with 12% opacity and a 20px backdrop-blur.

### The "Glass & Gradient" Rule
To ensure a custom, production-ready feel:
- **CTAs:** Use a subtle linear gradient from `primary` (#0262a5) to `primary_dim` (#005692) at a 135-degree angle. This adds "soul" and weight to actions.
- **Glassmorphism:** Apply to sidebars or floating filter panels using `surface_bright` at 70% opacity with a `blur(16px)` effect.

---

## 3. Typography: Editorial Authority
We utilize a dual-typeface system to balance character with readability.

*   **Display & Headlines (Manrope):** Chosen for its modern, geometric construction. Use `headline-lg` and `display-sm` for high-level data summaries (e.g., "Total Stock Value") to provide an authoritative, editorial feel.
*   **Body & Labels (Inter):** The workhorse. Inter’s tall x-height ensures that dense inventory lists remain legible at `body-sm` (0.75rem).

**Hierarchy Tip:** Use `on_surface_variant` (#5a6062) for labels to create a soft contrast against the `on_surface` (#2d3335) body text. This "tonal pairing" guides the eye without the harshness of pure black.

---

## 4. Elevation & Depth
### The Layering Principle
Depth is achieved through **Tonal Layering** rather than structural shadows.
- **Level 0 (Deepest):** `surface_dim` for the global background.
- **Level 1 (Default):** `surface` for main content areas.
- **Level 2 (Elevated):** `surface_container_lowest` (Pure White) for cards. This creates a natural "lift."

### Ambient Shadows
Where floating effects are required (Modals, Popovers):
- **Value:** `0px 12px 32px -4px`.
- **Color:** Use a tinted shadow: `on_surface` (#2d3335) at 6% opacity. This mimics natural ambient light reflecting off the "blue" environment.

### The "Ghost Border" Fallback
If contrast is needed for accessibility:
- Use `outline_variant` (#adb3b5) at **15% opacity**. It should be felt, not seen.

---

## 5. Components & Interaction
### Buttons
- **Primary:** Gradient fill (`primary` to `primary_dim`), `rounded-md` (0.75rem). No border.
- **Secondary:** `surface_container_high` background with `primary` text.
- **Tertiary:** Transparent background, `primary` text, transitions to a 5% `primary` tint on hover.

### Inventory Cards
- **Restriction:** No dividers. Use `surface_container_low` for the card header and `surface_container_lowest` for the body to create a natural visual break.
- **Radius:** Use `xl` (1.5rem) for main dashboard cards and `md` (0.75rem) for inner nested elements.

### Input Fields
- **State:** Default state uses `surface_container_highest` as a subtle fill rather than a border. 
- **Focus:** Transition to a 1px `primary` ghost border with a soft `primary_fixed` outer glow (4px spread).

### Specialized SaaS Components
- **Status Pills:** Use `tertiary_container` for "In Transit" and `secondary_container` for "Stocked." Keep text in `on_tertiary_container` for high-end color harmony.
- **The "Glass" Metric:** For key KPIs, use a `surface_bright` card with 40% opacity and a backdrop-blur.

---

## 6. Do's and Don'ts

### Do:
- **Do** use `primary_fixed_dim` for subtle hover states on interactive rows.
- **Do** lean into asymmetry. A large metric card next to a slim vertical list creates a sophisticated, custom-designed feel.
- **Do** use `surface_container_highest` for "Empty State" illustrations to keep them integrated.

### Don't:
- **Don't** use 100% black (#000000). Use `on_background` (#2d3335) for all text to maintain the soft-blue atmosphere.
- **Don't** use `none` or `sm` roundedness unless for very small utility icons. Inventory items should feel "tactile" and "friendly" via `md` or `lg` corners.
- **Don't** use dividers in tables. Use alternating row colors (`surface` vs `surface_container_low`) or simply generous vertical padding.

### Accessibility Note:
While we lean into soft tones, ensure all `on_surface` text against `surface` backgrounds maintains a 4.5:1 contrast ratio. Use the `error` (#a83836) token sparingly but boldly for low-stock alerts to ensure they "break" the calm blue aesthetic and demand attention.