# Visual Design Styles — v2.10.0
Code Design by Ramón Guillén

## Purpose and routing
A style is a coordinated visual identity, not merely a palette. When asked to design, redesign, or generate an interface, use the existing approved identity if available. If the user explicitly specifies Bold, Minimalist, Brutalist, Cinematic, or Editorial, apply that profile. Otherwise recommend a style based on audience, task and content; use Minimalist for analytical interfaces absent an established identity, and preserve an existing product identity by default. Ask only when a consequential unresolved design choice blocks progress. A secondary style may support a clearly identified area (e.g. cinematic hero in minimalist app); do not mix competing hierarchies or use arbitrary style changes across routes.

## Non-negotiable precedence
Accessibility, accurate data, genuine functionality, and existing component contracts take precedence over artistic choices. Preserve the approved ordered palette and mandatory 60/30/10 distribution (see color-distribution.md), the 20–25px platform corner radius and existing derived control radii, orange empty-data borders, responsive layouts, KPI Hero hierarchy and monetary unit treatment, table sorting/column filters/overflow navigation/copy/export/source, chart legend/tooltips/source/export/view switching, and button hierarchy/states (buttons.md). Style may modify presentation within those boundaries, not remove controls, alter data semantics, introduce fake buttons, or hide information. Flat square geometry, oversized type and overlap are permitted only for decorative artwork outside functional components; never obscure text or controls. Do not introduce motion that impairs reading. Preserve visible keyboard focus, accessible contrast, reduced-motion preferences and zoom. Keep status colors independent of brand roles. Existing confirmed palette and font pairings remain authoritative; suggested fonts and HEX examples below are inspiration only, not new approved palettes or mandatory fonts.

## Style profiles
The values below are proposed design tokens for implementation, not measured source values. Type scale refers to expressive display/hero content relative to base text, never a mandate for KPI numbers or dense tables.

### 01 — Bold Design (bold)
- Intent: attention, energy, hierarchy, direct message. Suitable for launch pages, campaigns, sports and focal marketing sections; avoid applying excessive emphasis to dense operational views.
- Composition: asymmetric layout, one dominant focal point, large title, high contrast, deliberate negative space around CTA; artwork can layer behind or in front of decorative lettering without hiding essential content.
- Typography: heavy sans serif (Inter Black, Archivo Black, Helvetica-style); display 3–5× base size, weight 800–900, tracking -0.02 to -0.05em on large titles; regular supporting text; avoid tight tracking in body/data.
- Color: energetic primary family, strong secondary contrast, restrained accent. Reel-inspired reference: #F82908, #F8F8F8, #080808, golden subject #EFA913; map only approved ordered colors to production roles.
- Geometry/effects: strong blocks, sharp graphic shapes, restrained shadows, clean surfaces, optional microtype/crosses/circles in artwork; maintain platform radii in functional UI.
- Motion: decisive entry or scale, 180–300ms, ease-out, limited to one focal transition; reduced-motion static alternative.
- Analytical application: highlight hero and primary CTA; keep supporting KPIs, charts and table labels legible and visually quieter.
- Avoid: all-caps body text, competing hero elements, unnecessary overlapping text and overuse of accent.

### 02 — Minimalist Design (minimalist)
- Intent: clarity, calm, precision and premium simplicity. Suitable for dashboards, finance, productivity, portfolios and product interfaces.
- Composition: disciplined grid, generous whitespace, clear reading order, one focal point, consistent alignments; selective centered imagery and subtle fades.
- Typography: neutral sans serif (Inter, DM Sans, Helvetica-style); display 1.6–2.5× base, weight 400–600, restrained tracking, body 14–16px as a web starting point.
- Color: neutral tonal surfaces derived from approved palette, accent reserved for meaningful action/emphasis. Reel-inspired reference: #D8D8D8, #171717, golden subject #EFA913.
- Geometry/effects: clean surfaces, fine separators, sparse icons, soft shadows only when necessary, low visual noise.
- Motion: subtle fade or short translation, 120–220ms, no decorative perpetual motion; static reduced-motion alternative.
- Analytical application: consistent card hierarchy and whitespace; prioritize data density where required without removing functional affordances.
- Avoid: low-contrast gray text, hidden labels, excessive blank space at the expense of data and anonymous-looking generic layouts.

### 03 — Brutalist Design (brutalist)
- Intent: raw, experimental, assertive, anti-ornamental. Suitable for cultural/editorial campaigns, streetwear, creative portfolios and selected brand sections.
- Composition: asymmetry, tension, grid breaks in decorative zones, repeated display words, hard graphic blocks.
- Typography: condensed heavy sans (Anton, Oswald, Bebas Neue), display 3–5× base, weight 700–900, uppercase for short titles; regular readable body/data typography.
- Color: grayscale-like tonal contrast with one controlled vivid accent. Reel-inspired reference: #CECCCF, #151515, #C81818; monochrome subject.
- Geometry/effects: hard edges in artwork, optional grain/print texture, graphic repetition, crosses and geometric shapes; no rounded-card override in functional UI.
- Motion: short, intentional cuts or steps, 100–200ms, no flashing; reduced-motion static alternative.
- Analytical application: use expressive headings and section framing, not intentionally irregular grids for analytical controls.
- Avoid: chaotic reading order, inaccessible contrast, text collisions, strobing, arbitrary destructive appearance for non-destructive actions.

### 04 — Cinematic Design (cinematic)
- Intent: atmosphere, narrative, immersion and drama. Suitable for vehicle/product showcases, entertainment, launch experiences and storytelling.
- Composition: protagonist/product as focal point, framing, asymmetrical titles, foreground/midground/background separation; credit-like metadata in decorative scenes only.
- Typography: condensed display sans (Anton, Teko, Druk-style) with a neutral supporting face; display 2.5–4× base, weight 700–900; use readable body text.
- Color: dark tonal depth, selective warm illumination, controlled accent; reel-inspired reference #181808, #B21E10, #F8B818, with high-contrast light titles observed in source. Do not assume a yellow title is required.
- Geometry/effects: directional lighting, color grading, vignette, subtle film grain, optional rim light; gradients/texture must not compete with readable content; no texture behind dense tables.
- Motion: slow controlled reveal or opacity/transform, 250–450ms for expressive sections; no forced parallax or autoplay distraction; static reduced-motion alternative.
- Analytical application: cinematic marketing/vehicle hero only by default; data surfaces remain clear, stable and high contrast.
- Avoid: illegible dark surfaces, heavy bloom, mandatory motion, expensive full-screen effects or information conveyed solely by lighting.

### 05 — Editorial Design (editorial)
- Intent: crafted storytelling, sophistication and publication-inspired hierarchy. Suitable for luxury, perfume, portfolios, magazines and curated product pages.
- Composition: intentional column grid, magazine-like headline, contrast of type personalities, photo/landscape collage, considered margins and microtype.
- Typography: expressive display pairing (condensed heavy sans plus script or serif, e.g. Anton + Pinyon Script), display 2.5–4× base; use script only for short non-essential accents, never labels or numeric data. Use approved pairing or explicit user approval for new production fonts.
- Color: warm paper-like tones, earth hues and restrained accent; reel-inspired reference #F8E8B8, #782808, #68722B, golden subject #E7A315.
- Geometry/effects: subtle paper grain, organic imagery, fine rules and seals; controlled image/text layering in decorative zones.
- Motion: gentle staged text/image reveal, 180–320ms; respect reduced motion and reading order.
- Analytical application: report covers, executive narrative, insight headings; preserve tables/charts/KPI hierarchy and readability.
- Avoid: decorative fonts for operational copy, low-contrast paper textures, overly elaborate typography and overlap of critical text.

## Selection and implementation
- Style selection matrix: Bold = emphasis; Minimalist = clarity; Brutalist = disruption; Cinematic = atmosphere; Editorial = narrative. Consider the user task first, not trendiness.
- Record style id, optional complementary style and scope, approved palette id/order, approved type pairing, display scale, grid/spacing, radius, texture, shadow/light, icon treatment, motion and reduced-motion settings. Preserve selected identity across routes/themes. Implement via shared tokens and existing components, not duplicated primitives.
- Suggested request syntax: "Use Code Design by Ramón Guillén. Visual style: cinematic. Complementary style: minimalist (analytical surfaces). Execution mode: Standard Build. Preserve approved identity and all component contracts."
- Use a consistent reference image or content if comparing style directions so changes are attributable to design rather than subject matter. Do not fabricate actual source hex/font measurements.

## Acceptance checklist
Report PASS / FAIL / NOT VERIFIED. Check: chosen style recognizable from typography, composition, contrast, texture and depth; coherent primary/secondary scope; palette order and 60/30/10; semantic colors and empty-data orange border; readable text and data; existing KPI/table/chart/button functionality unchanged; responsive mobile/desktop and 200% zoom; keyboard and touch; contrast and motion preferences; no clipping/overlapping essential information; performance of effects; visual consistency across routes and themes. No runtime or production claim without actual validation. Quick Preview may be illustrative if clearly labeled; Standard Build and Production Ready follow existing execution mode requirements.

## Source and attribution
Inspired by user-supplied screen recording of Instagram reel https://www.instagram.com/reel/DeUeNQRCoA7/ (five graphic styles demonstrated with a common golden portrait: Bold, Minimalist, Brutalist, Cinematic, Editorial). The UI routing, tokens, motion timings, font suggestions, guardrails, and acceptance criteria are original Code Design adaptations, not claims of exact source specifications.
