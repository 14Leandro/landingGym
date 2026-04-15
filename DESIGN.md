# Design System Strategy: Kinetic Precision

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The High-Performance Engine."** 

This is not a generic fitness app; it is a precision instrument for human optimization. We are moving away from the "friendly gym" aesthetic toward a sophisticated, editorial-industrial look. The experience should feel like a premium automotive dashboard or a high-end fashion lookbook. We achieve this through **Kinetic Asymmetry**—placing elements off-center to imply movement—and **Tonal Depth**, where the UI feels like a series of obsidian plates layered over one another. This design system rejects the "flat web" in favor of a tactical, immersive environment that motivates through authority and energy.

## 2. Colors & Surface Architecture

The palette is anchored in `#0e0e0e` (Surface), providing a "blacked-out" elite gym environment. Accents of `primary` (Electric Lime) and `secondary` (Vibrant Orange) are used as "energy leaks" within the dark interface.

### The "No-Line" Rule
Traditional 1px borders are strictly forbidden for sectioning. They create visual friction that kills the "flow" of an energetic brand. Instead, define boundaries through background shifts. A `surface-container-low` (#131313) section should sit on a `surface` (#0e0e0e) background to create a sophisticated, seamless transition.

### Surface Hierarchy & Nesting
Treat the interface as a physical stack of materials:
*   **Base Layer:** `surface` (#0e0e0e) for the main viewport.
*   **Mid-Ground:** `surface-container` (#1a1a1a) for content blocks or section backgrounds.
*   **Active Layer:** `surface-container-highest` (#262626) for interactive elements like cards or modals.
This nesting creates "perceived depth" without cluttering the user's cognitive load.

### The "Glass & Gradient" Rule
To inject "soul" into the dark UI, use **Glassmorphism** for floating navigation bars or action sheets. Use `surface_variant` at 60% opacity with a 20px backdrop blur. 
*   **Signature Texture:** Apply a subtle linear gradient (45-degree) from `primary` (#f3ffca) to `primary_container` (#cafd00) on main CTAs to mimic the glow of high-end gym lighting.

## 3. Typography: Editorial Impact

The typography scale is designed for high-velocity scanning and aggressive motivation.

*   **Display & Headlines (Space Grotesk):** This is our "Engine." It’s wide, technical, and commanding. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for hero headlines to create a "wall of text" impact that feels professional and intense.
*   **Body & Titles (Lexend):** Chosen for its hyper-readability and geometric clarity. Lexend keeps the user grounded when reading workout stats or nutrition plans.
*   **Visual Hierarchy:** Always pair a `headline-lg` in all-caps with a `body-md` in sentence case. This high-contrast pairing ensures the user feels the energy of the brand while effortlessly absorbing the information.

## 4. Elevation & Depth

We eschew traditional "Drop Shadows" for **Tonal Layering**.

*   **The Layering Principle:** To lift a card, don't add a shadow; change its color. Place a `surface-container-low` card on a `surface-container-lowest` background. This "soft lift" feels more modern and premium.
*   **Ambient Shadows:** If an element must float (e.g., a "Start Workout" FAB), use a large, 40px blur shadow using a 6% opacity of `on_surface` (#ffffff). It should look like a soft glow, not a dark stain.
*   **The "Ghost Border" Fallback:** For input fields where definition is required for accessibility, use the `outline_variant` (#484847) at 20% opacity. This creates a "suggestion" of a container rather than a hard box.

## 5. Components

### Buttons
*   **Primary:** Filled with the `primary_container` (#cafd00) to `primary_dim` (#beee00) gradient. Use `DEFAULT` (0.25rem) rounding for a technical, aggressive look. 
*   **Secondary:** Ghost style with a `secondary` (#ff7439) text color and a 10% opacity `outline_variant` border.
*   **States:** On hover, primary buttons should "glow" by increasing the shadow spread.

### Cards & Lists
*   **Rule:** No dividers. Separate list items using 16px of vertical space and a slight color shift to `surface_container_low`.
*   **Asymmetry:** In cards, place the `label-md` (category) in the top right and the `headline-sm` in the bottom left to create a dynamic diagonal visual path.

### Performance Chips
*   Use `full` rounding (9999px). Use `primary` for "Active" states and `surface_container_high` for "Inactive" states. These should look like tactile buttons on a machine.

### Input Fields
*   Background: `surface_container_highest` (#262626).
*   Active State: A 2px bottom-only border of `secondary` (#ff7439) to signal focus without boxing the user in.

### Specific Fitness Components
*   **Progress Rings:** Use `secondary` (#ff7439) for the path and `primary` (#f3ffca) for the glow effect at the leading edge of the progress.
*   **Intensity Meters:** Use a stepped bar chart style using `surface_container_highest` as the base and filling segments with the `primary` color.

## 6. Do's and Don'ts

### Do:
*   **Do** use extreme white space. Let the `display-lg` typography breathe to maintain an "Editorial" feel.
*   **Do** use "Inertial Scrolling" for horizontal lists of workouts to emphasize the "High-Energy" feel.
*   **Do** use `primary` (#f3ffca) for "Success" and `secondary` (#ff7439) for "Warning" to maintain brand color dominance over standard greens/reds.

### Don't:
*   **Don't** use 100% opaque borders. It breaks the "Physical Layering" illusion.
*   **Don't** use standard "Body" fonts for headlines. It will make the system feel like a generic SaaS product instead of a fitness powerhouse.
*   **Don't** clutter the screen. If there are more than 5 elements on a screen, use `surface-container` tiers to group them into no more than 3 visual "chunks."
*   **Don't** use pure white text (#ffffff) on pure black (#000000) for long body copy; use `on_surface_variant` (#adaaaa) to prevent "vibration" and eye strain during heavy workouts.