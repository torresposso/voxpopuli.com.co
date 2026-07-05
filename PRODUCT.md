# Product

## Register

brand

## Users

**Primary audience 1 — Organizations (public and private):** HR directors, program coordinators, and institutional decision-makers evaluating the foundation for contracted training, consultancy, or human-development programs. They arrive with a brief scan mindset and need to immediately perceive credibility, track record (25 years), and professionalism.

**Primary audience 2 — Individual learners from the Colombian Caribbean region:** Adults seeking diplomados, workshops, and courses for professional or personal growth. They need to find the program catalog, understand relevance to their lives, and take the enrollment step with minimal friction.

**Context of use:** Mix of mobile (Caribbean coast, variable connectivity) and desktop (institutional decision-makers). Pages must perform well on slow 4G connections. Emotional entry point: curiosity and aspiration, not crisis.

## Product Purpose

The official website of Fundación VoxPopuli — a Colombian NGO founded in 2000 — serves as the primary digital presence for a dual conversion goal: (1) enrolling individuals in the program portfolio (diplomados, talleres, cursos) and (2) connecting organizations with the foundation for institutional contracting. A secondary but significant purpose is demonstrating 25 years of impact in human rights, civic education, and pedagogical innovation across the Colombian Caribbean.

Success looks like: a visitor who lands on the homepage understands the mission, trusts the institution, and takes one clear next step — either signing up for a program or reaching out.

## Brand Personality

**Three words:** Humanista. Crítica. Transformadora.

**Voice:** Empowering, not paternalistic. Rigorous, not cold. Close and Caribbean in spirit, not folksy or provincial. The tone treats readers as conscious citizens capable of growth, never as passive beneficiaries.

**Emotional goals:** Confidence in the institution's seriousness. Inspiration about one's own potential. Belonging — the sense that this organization speaks *for* and *with* you, not *at* you.

## Anti-references

- **Generic SaaS / startup aesthetics:** Cream/sand backgrounds, Notion-style cards, soft shadows everywhere, rounded-everything. Specifically forbidden by the brandbook — no warm-neutral tinted backgrounds.
- **Charity / NGO clichés:** Stock photos of communities presented as passive subjects, sad children, asistencialista framing. The foundation works *with* communities, not *for* them.
- **Orthogonal sterility:** Flat grid layouts with 90° corners, no tension, no energy. The brand's geometric diagonal language must be present.
- **Corporate coldness:** Navy/gold fintech aesthetic, impersonal government-website formalism. Institutional gravitas must coexist with human warmth.
- **Gradient text, ghost-card borders, identical-card grids** — all forbidden per impeccable absolute bans.
- **Eyebrow / kicker inflation:** No uppercase tracked labels above every section. Diagonal geometry and typography weight carry section identity.

## Design Principles

1. **Amplification, not decoration.** Every visual decision must serve the mission of amplifying human voice and civic participation. Ask: does this element strengthen the message or just fill space?
2. **Tension makes it alive.** The indigo/orange chromatic tension and diagonal geometry are not stylistic options — they are the brand's argument made visible. A page without this tension is a page without a point of view.
3. **Proximity without paternalism.** Human warmth in copy and imagery must never slide into condescension. Communities are shown as agents, not subjects.
4. **Performance is inclusion.** The Colombian Caribbean has real connectivity constraints. Fast load times, lazy-loaded WebP/AVIF images, graceful degradation for `saveData` mode — these are equity decisions, not optional polish.
5. **Clarity as intellectual honesty.** The foundation values transparency; the UI must reflect it. Clear hierarchy, legible text at full contrast, zero decorative obscurity.

## Accessibility & Inclusion

- **WCAG 2.1 Level AA** minimum. No exceptions.
- **Contrast:** ≥4.5:1 for body text, ≥3:1 for large text against all backgrounds. The deep indigo primary + orange accent pairing requires verification on mid-tone surfaces.
- **Reduced motion:** Mandatory `prefers-reduced-motion` support — disables skew animations, clip-path transitions, and GPU-heavy effects. Static content must be fully readable without animation.
- **Slow-network resilience:** Lazy-load all non-critical images; respect `navigator.connection.saveData` to disable blur, complex transforms, and decorative animations.
- **Language:** Site language is Spanish (Colombia). `lang="es-CO"` on `<html>`. Screen-reader labels and ARIA in Spanish.
- **Keyboard and focus:** All interactive elements must be keyboard-operable with visible focus indicators that meet contrast requirements.
