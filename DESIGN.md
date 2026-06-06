# Design Brief: Ridley's Pens B2B Website

**Purpose**: Premium B2B lead-generation website for IMCO Office Products International (Ridley's Pens) — custom promotional pens manufacturer, 30+ years expertise, exports to Europe/Middle East/Asia.

**Tone & Aesthetic**: Industrial + corporate luxury. Premium positioning with export credentials. Glass-morphism cards suggest precision and transparency. Red accent signifies quality and confidence.

**Palette**:
| Token | OKLCH | Purpose |
|-------|-------|---------|
| Primary Red | 0.62 0.22 29 (#E63946) | CTAs, highlights, key accents, brand signature |
| Primary Black | 0.18 0.01 22 (#1D1D1D) | Text, structure, dark surfaces, hero backgrounds |
| White | 0.99 0 0 (#FFFFFF) | Main backgrounds, cards, clean surfaces |
| Muted Grey | 0.94 0.005 0 (#F0F0F0) | Secondary backgrounds, section dividers |
| Text (Dark) | 0.18 0.01 22 | Body text, labels, descriptions |
| Subtle Accent | 0.65 0.18 28 (red-shifted) | Hover states, secondary buttons, borders |

**Typography**:
- Display: Montserrat (bold, geometric sans) — headlines, tagline "Connecting Thoughts", CTAs
- Body: Poppins (clean, modern sans) — descriptions, feature text, body paragraphs
- Mono: Geist Mono (technical) — specs, measurements if needed

**Shape Language**: `border-radius: 0.625rem` for subtle rounded corners on cards, inputs, buttons. Sharp corners on hero images for product precision.

**Structural Zones**:
| Zone | Background | Purpose |
|------|-----------|------|
| Header/Nav | White with subtle shadow | Logo, navigation, sticky on scroll |
| Hero | Black (#1D1D1D) with 3D pen model | Headline, 3D floating pen, red CTAs |
| Video Section | White with gradient accent | Embedded video, title, description |
| Features Grid (6 cards) | Alternating white/grey, glass-morphism | Premium features, smooth scroll animation |
| Products Showcase | White background | 7-item grid: Ball/Gel/Liner/Retractable/Corporate/Custom/Packaging |
| Upload & Preview | Light grey (#F0F0F0) | Logo upload, live pen preview mockup |
| Interactive 3D Pen | Dark hero bg with floating labels | Mouse-tracking rotation, magnified zone, shine effects |
| Testimonials | White background | Client logos, testimonial cards |
| Contact Form | White card with subtle shadow | Name/Company/Phone/Email/Requirement/Quantity/Message |
| Footer | Black (#1D1D1D) with white text | Logo, tagline, links, social icons |


**Elevation & Depth**: 3D shadows simulating pen depth. Buttons lift on hover (+2px offset, enhanced shadow). Press effect on active (compressed, minimal shadow). Cards elevated with subtle borders and glass-morphism blur.

**Motion Choreography**:
- Entrance: fade-in-up (0.6s) staggered per card/section, respects `prefers-reduced-motion`
- Buttons: scale micro-animations (hover +5%, active -5%) with 0.15s transitions
- 3D Pen: continuous float (3.5s), rotates on mouse move, magnified zone appears on hover
- Scroll triggers: cards scale-in as viewport enters
- No bouncy/excessive animation — premium restraint

**Component Patterns**:
- Buttons: 3D styled (red or black variants), Montserrat bold, white text, shadow-3d, smooth press effect
- Cards: white or glass-morphism, rounded-lg, subtle border, elevated shadow, hover lift
- Glass-Morphism: `background: rgba(255, 255, 255, 0.1)`, `backdrop-filter: blur(10px)`, `border: 1px solid rgba(255, 255, 255, 0.2)`
- Pen Shine: `filter: drop-shadow(0 0 24px oklch(0.62 0.22 29 / 0.4))`, linear-gradient overlay for glass effect
- Feature Icons: 24x24 lucide-react icons in red or black, consistent stroke-width

**Responsive Design**: Mobile-first. Hero text stacks, pen model scales on small screens. Feature grid 1→2→3 columns. Products 2→4 columns. Forms full-width on mobile.

**Signature Details**:
- Floating 3D pen in hero with red glow halo
- Inside-barrel printing magnified preview zone
- Red accent "Connecting Thoughts" tagline
- Pen shine animation on hover
- Glass-morphism cards with subtle frosted effect
- Red/black CTA button hierarchy (primary red, secondary black)

**Dark Mode**: No — light mode only for premium B2B positioning (high readability, clean corporate aesthetic).

**Constraints**: No Bootstrap blues. Every color from red/black/white palette. Montserrat + Poppins exclusively. Premium animations (0.3s smoothness, no bounces). Glassmorphism only on designated cards/overlays, not everywhere.

