---
name: Fundación VoxPopuli
description: Amplifying citizen voice through 25 years of pedagogical rigor and Caribbean energy.
colors:
  indigo-fundacional: "oklch(0.349 0.1206 281.85)"
  naranja-caribe: "oklch(0.7187 0.166 57.77)"
  vox-neutral: "oklch(0.11 0.05 281.85)"
  vox-paper: "oklch(0.90 0.04 281.85)"
typography:
  display:
    fontFamily: "'Plus Jakarta Sans', system-ui, sans-serif"
    fontSize: "clamp(3rem, 6vw, 5.5rem)"
    fontWeight: 800
    lineHeight: 1.0
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "'Plus Jakarta Sans', system-ui, sans-serif"
    fontSize: "clamp(2rem, 4vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  title:
    fontFamily: "'Plus Jakarta Sans', system-ui, sans-serif"
    fontSize: "clamp(1.25rem, 2.5vw, 1.75rem)"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  body:
    fontFamily: "'Plus Jakarta Sans', system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "normal"
  label:
    fontFamily: "'Plus Jakarta Sans', system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.04em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  pill: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  2xl: "64px"
  3xl: "96px"
  section: "128px"
components:
  button-primary:
    backgroundColor: "{colors.naranja-caribe}"
    textColor: "{colors.vox-neutral}"
    rounded: "{rounded.none}"
    padding: "14px 40px"
  button-primary-hover:
    backgroundColor: "oklch(0.65 0.18 57.77)"
    textColor: "{colors.vox-neutral}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.naranja-caribe}"
    rounded: "{rounded.none}"
    padding: "14px 40px"
  button-ghost-hover:
    backgroundColor: "oklch(0.349 0.1206 281.85 / 0.08)"
    textColor: "{colors.naranja-caribe}"
  input-field:
    backgroundColor: "{colors.vox-paper}"
    textColor: "{colors.vox-neutral}"
    rounded: "{rounded.none}"
    padding: "12px 16px"
  nav-link:
    textColor: "{colors.vox-paper}"
    typography: "{typography.label}"
---

# Design System: Fundación VoxPopuli

## 1. Overview

**Creative North Star: "El Megáfono Constituyente"**

This system is the visual argument of a megaphone, not a brochure. Fundación VoxPopuli has spent 25 years amplifying human voice in the Colombian Caribbean — every design decision must carry that weight. The aesthetic is geometric and unapologetic: deep indigo as institutional bedrock, orange Caribe as civic energy, diagonal cuts as the visual grammar of disruption. Nothing here is decorative. Form is argument.

The typographic system is single-family, maximum-commitment. Plus Jakarta Sans at ExtraBold is the institutional voice at full volume; at Regular it is the patient pedagogue. The contrast is weight, not family. Headings do not murmur; they announce. Body text does not hide behind tinted neutrals; it sits in near-black on paper-white at full contrast.

Motion, when used, is structural — the skew animations reveal the diagonal geometry of the brand, not the interactivity of its components. A page without tension (chromatic and geometric) is a page that has forgotten what the organization stands for.

This system explicitly rejects: generic SaaS cream-and-sand backgrounds; Notion-style soft cards with rounded corners; charity NGO aesthetics that frame communities as passive recipients; government-website formalism; editorial-magazine affectations (italic serif drop caps, broadsheet grid, lowercase tracked metadata). It also rejects gradient text, ghost-card borders, and identical card grids — each of these is a tell that a tool made this, not a conviction.

**Key Characteristics:**
- Dual chromatic tension: Índigo Fundacional (institutional weight) vs. Naranja Caribe (civic energy)
- Diagonal geometry at 8–15° via `clip-path` and `transform: skewX()` as the structural motif
- Single-family typography at extreme weight contrast (800 display, 400 body)
- Flat depth model — no decorative shadows; elevation expressed through diagonal cuts and color planes
- Images enveloped in polygonal frames with duotone indigo overlay; natural color revealed on hover
- WCAG 2.1 AA throughout; connectivity-aware (WebP/AVIF, `saveData` graceful degradation)

## 2. Colors: The Índigo Fundacional + Naranja Caribe Palette

Two colors in active tension. Neither is a supporting cast; both are leads. No neutral softens them at the center.

### Primary
- **Índigo Fundacional** (`oklch(0.349 0.1206 281.85)` ≈ `#2d2a72`): The institutional bedrock. Used for primary backgrounds, navigation, hero sections, and structural planes. This is the color of the organization's written history — dark, precise, trustworthy without warmth-by-default.

### Secondary
- **Naranja Caribe** (`oklch(0.7187 0.166 57.77)` ≈ `#e07b2a`): Civic energy. Used exclusively for primary CTAs, diagonal accent elements, geometric highlights, and interactive states. Its rarity on neutral surfaces is intentional; on indigo backgrounds it becomes the action.

### Neutral
- **Vox Neutral** (`oklch(0.11 0.05 281.85)` ≈ `#0d0b18`): Near-black with a faint indigo undertone. Used for body text on paper surfaces, icon fills, and border treatments. Never plain black; the hue alignment keeps the system coherent.
- **Vox Paper** (`oklch(0.90 0.04 281.85)` ≈ `#e4e2f0`): Off-white with a gentle indigo tint (NOT warm, NOT cream). Used for body-text backgrounds, surface layers over the indigo plane, and reading areas. Its slight hue alignment toward the primary prevents the common AI failure of defaulting to warm sand.

### Named Rules
**The Tension Mandate.** No screen may be purely indigo nor purely paper without the orange appearing as a structural element (CTA, accent geometry, or section divider). The chromatic tension is the brand's argument; neutralizing it neutralizes the organization's voice.

**The Orange Rarity Rule.** Naranja Caribe covers ≤20% of any given viewport. More than that and the energy becomes noise. Less than 5% and the brand becomes just another indigo institution.

**The No-Warm-Background Rule.** `--vox-paper` is the only permitted near-white. No warm-tinted neutrals (no cream, sand, bone, linen, parchment). Any token in the OKLCH range L 0.84–0.97, C < 0.06, hue 40–100 is prohibited. The Caribbean anchor is carried by orange and typography, never by background hue.

## 3. Typography

**Display & Body Font:** Plus Jakarta Sans (with `system-ui, sans-serif` fallback)

*Note: Plus Jakarta Sans appears on the impeccable reflex-reject list, but the brandbook designates it as the exclusive institutional typeface — an already-committed brand identity that identity-preservation rules protect. Squire Lemon (the logo font) is strictly prohibited outside the logomark.*

**Character:** A single-family system at extreme weight contrast. ExtraBold (800) commands; Regular (400) teaches. The font's geometric construction and open apertures give ExtraBold headings a precision that feels designed, not just large. At body weight it reads without fatigue.

### Hierarchy
- **Display** (800, `clamp(3rem, 6vw, 5.5rem)`, line-height 1.0, tracking -0.02em): Reserved for hero statements — one per page, maximum two words, uppercase preferred. Acts as the megaphone; it announces, it doesn't explain.
- **Headline** (700, `clamp(2rem, 4vw, 3.5rem)`, line-height 1.1, tracking -0.02em): Major section headers. Uppercase or title case; never sentence case at this size. Apply `text-wrap: balance`.
- **Title** (600, `clamp(1.25rem, 2.5vw, 1.75rem)`, line-height 1.3, tracking -0.01em): Sub-section and card headers. Title case. Apply `text-wrap: balance`.
- **Body** (400, `1rem` / 16px, line-height 1.6): All prose. Max line length 65–75ch. Color: `--vox-neutral` on `--vox-paper`; or `--vox-paper` on `--vox-primary`. Apply `text-wrap: pretty` on paragraphs ≥3 lines.
- **Label** (600, `0.875rem`, tracking 0.04em, uppercase): Navigation items, button text, category tags. Short, functional, spaced for legibility.

### Named Rules
**The Single Voice Rule.** One typeface, two weights in production: 400 (Regular) and 800 (ExtraBold). SemiBold (600) is permitted for labels and subtitles. Loading four weights for one family is unnecessary complexity and a connectivity cost on Caribbean mobile networks.

**The Uppercase Threshold Rule.** Uppercase is reserved for Display headings, Label elements, and CTAs. Body copy and Headline-level text in sentence case or title case. All-caps body text is prohibited — it reduces reading speed and signals corporate impersonality.

**The Letter-Spacing Floor.** Display and Headline letter-spacing minimum is -0.02em. Going tighter makes letters touch and reads as cramped. Going wider than 0em on ExtraBold display text looks amateurish.

## 4. Elevation

This system is **flat by default**. Depth is not expressed through shadows — it is expressed through the architecture of color planes and diagonal cuts. The Índigo Fundacional plane is the structural ground; the Vox Paper surface floats above it not via shadow but via geometric boundary (a `clip-path` diagonal or a hard color break).

`box-shadow` is reserved exclusively for interactive states: a CTA button on hover, a focused input field. At rest, all elements are shadow-free. The absence of shadow is not a limitation — the diagonal geometry creates perceived separation more effectively than a soft drop shadow ever could.

### Shadow Vocabulary
- **State shadow** (`0 4px 16px oklch(0.11 0.05 281.85 / 0.20)`): Applied on `:hover` and `:focus-visible` to buttons and interactive cards. Maximum 8px blur; never decorative.

### Named Rules
**The Flat-By-Default Rule.** If you reach for `box-shadow` on a card, a section, or a static element, stop. Ask: can a diagonal cut or a color plane transition do this instead? If yes, use that. Shadow is reserved for state change acknowledgment.

**The No-Wide-Shadow Rule.** Shadows with blur radius ≥16px on static elements are prohibited. The "ghost card" pattern (1px border + wide drop shadow) is doubly prohibited. Pick one: a single solid border at the brand color OR the state shadow at rest — never both as decoration.

## 5. Components

Component character: **structural and diagonal**. CTAs inherit the brand's skew geometry. Inputs are strictly rectilinear — functionality without affectation. No element is soft, rounded, or welcoming in the SaaS sense. Each one carries institutional authority.

### Buttons
- **Shape:** Strictly rectilinear (0px radius). The exception is pill buttons for tag/filter contexts only.
- **Primary:** Naranja Caribe background (`oklch(0.7187 0.166 57.77)`), Vox Neutral text (`oklch(0.11 0.05 281.85)`), padding `14px 40px`. Label weight (600), uppercase, tracking 0.04em. **Optionally skewed** at -8° via `transform: skewX(-8deg)` with inner `skewX(8deg)` counter-rotation on the text — reserved for hero CTAs where the diagonal motif is explicit.
- **Hover / Focus:** Darken orange to `oklch(0.65 0.18 57.77)`, add state shadow. `translateY(-2px)` transition (`ease-out`, 180ms). Focus ring: 2px offset, `oklch(0.7187 0.166 57.77)` color.
- **Ghost:** Transparent background, Naranja Caribe border (1px) and text. On hover: faint indigo wash background `oklch(0.349 0.1206 281.85 / 0.08)`.
- **Prohibited:** No border-radius > 4px. No gradient backgrounds. No ghost-card pattern (1px border + wide shadow). No soft drop shadow at rest.

### Cards / Containers
- **Corner Style:** None (0px) or at most 4px (sm). Never 12px+.
- **Background:** Vox Paper (`oklch(0.90 0.04 281.85)`) for content cards; Índigo Fundacional for featured/hero cards.
- **Shadow Strategy:** None at rest per the Flat-By-Default Rule. State shadow on hover for interactive cards.
- **Border:** A single 1px border at `oklch(0.349 0.1206 281.85 / 0.15)` is permitted on paper-background cards against paper-background contexts for separation. Never decorative.
- **Internal Padding:** `24px` (lg) minimum. Generous whitespace is not softness — it is legibility.
- **Diagonal Treatment:** Section containers may use `clip-path: polygon(0 0, 100% 0, 100% calc(100% - 48px), 0 100%)` or `skewY(-4deg)` for section transitions. Inner content counter-rotated.

### Signature Component: The Diagonal Frame (Image treatment)
The brand's photographic motif. Images are never placed as rectangles:
- Clipped to a parallelogram via `clip-path: polygon(8% 0, 100% 0, 92% 100%, 0 100%)` (adjustable per context)
- Overlaid with an Índigo Fundacional duotone filter at 70% opacity (CSS `mix-blend-mode: multiply` + `filter: grayscale(100%)` on `:not(:hover)`)
- On `:hover`: `filter: none; opacity: 1` reveals natural color — transition `0.4s ease-out`
- Images served in WebP/AVIF with `loading="lazy"` and explicit `width`/`height`

### Inputs / Fields
- **Style:** Strictly rectilinear (0px radius). Background: Vox Paper. 1px bottom border: `oklch(0.349 0.1206 281.85 / 0.4)`. Left, right, and top borders: none. Underline-style as default.
- **Focus:** Bottom border shifts to full Naranja Caribe (`oklch(0.7187 0.166 57.77)`) at 2px. No glow. State shadow: `0 2px 0 oklch(0.7187 0.166 57.77)`.
- **Error:** Bottom border and label in `oklch(0.55 0.22 20)` (deep red). Error message below in body weight, error color.
- **Disabled:** 40% opacity on the entire field. No other treatment.

### Navigation
- **Style:** Full-width, Índigo Fundacional background. Logo left, links right. Label weight (600), uppercase, tracking 0.04em, Vox Paper color.
- **Default:** Text Vox Paper. No underlines.
- **Hover:** Naranja Caribe text color. Transition 150ms ease-out.
- **Active / Current:** Naranja Caribe with a 2px bottom line.
- **Mobile:** Collapse to hamburger; drawer slides from right over an indigo scrim. Same color rules apply within the drawer.

## 6. Do's and Don'ts

### Do:
- **Do** use `clip-path` or `transform: skewX()` at 8–15° for section transitions, image frames, and hero CTAs. The diagonal is the brand's grammar — every page needs at least two diagonal elements.
- **Do** apply duotone indigo overlay on all photography by default; reveal natural color on `:hover`. This is the primary image treatment, not optional.
- **Do** use ExtraBold (800) uppercase for Display headings. The organization has something to say; say it at full volume.
- **Do** keep body text in Plus Jakarta Sans Regular (400) at line-height 1.6, max 65–75ch, full contrast (`--vox-neutral` on `--vox-paper` or `--vox-paper` on `--vox-primary`).
- **Do** serve all images in WebP or AVIF, lazy-loaded, with explicit dimensions. Performance is inclusion — Caribbean coast mobile connectivity demands it.
- **Do** respect `prefers-reduced-motion`: disable skew animations, clip-path transitions, and hover-reveal image effects. Static content must be fully accessible without animation.
- **Do** verify contrast: body text ≥4.5:1, large text ≥3:1. The indigo-on-paper combination (~13:1) passes easily. Orange text on paper (~3.2:1) passes for large/bold text only — never use Naranja Caribe for body text on Vox Paper.
- **Do** treat the orange as scarce. Naranja Caribe covers ≤20% of any viewport. Its power is its rarity against the indigo ground.

### Don't:
- **Don't** use warm-tinted backgrounds. `--vox-paper` is the only permitted near-white; it tilts toward indigo, not warmth. No cream, sand, bone, linen, parchment, ivory, or any OKLCH token with hue 40–100 and chroma < 0.06.
- **Don't** use generic SaaS / startup aesthetics: soft cards, Notion-style layouts, rounded-everything, subtle shadows on every surface. These flatten the brand's institutional gravity.
- **Don't** frame communities as passive recipients (charity NGO clichés). Images must show people as agents, not subjects. Alt text must be specific and dignified.
- **Don't** use orthogonal layouts with 90° corners and zero geometric tension. A page without diagonal cuts has forgotten what VoxPopuli stands for.
- **Don't** use corporate coldness: navy/gold fintech palettes, government-website formalism, impersonal whitespace without voice.
- **Don't** use gradient text (`background-clip: text`). Prohibited absolutely. Use solid color, or weight/size for emphasis.
- **Don't** use ghost-card patterns (1px border + box-shadow with blur ≥16px on the same element). Pick one treatment.
- **Don't** set `border-radius` > 8px on cards or containers. Pill shapes are for tags only. Large radii ("insanely rounded" 24px+ on a card) are the tool tell.
- **Don't** repeat uppercase tracked eyebrow labels above every section heading. The diagonal geometry and weight contrast carry section identity. One deliberately named kicker as a brand system is voice; eyebrows on every section is AI scaffolding.
- **Don't** use Squire Lemon outside the logomark. Absolute prohibition. It exists only for "VOX POPULI" in the logo.
- **Don't** load more than three type weights. 400, 600, and 800 are the permitted set.
- **Don't** use stock photography without duotone treatment and polygonal framing. Generic unprocessed rectangles break the brand system.
