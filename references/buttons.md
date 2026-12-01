# Button Component System — v2.11
Code Design by Ramón Guillén

## Architecture and priority
Use one reusable button primitive (or equivalent existing framework component) with independent properties: priority (primary, secondary, tertiary), appearance (filled, outlined, text, ghost), format (label, icon, icon-label, FAB), semantic intent (default, success, warning, destructive), size, and interaction state. Determine action importance before appearance. Defaults: primary filled, secondary outlined, tertiary text/ghost. Avoid competing primary actions in one decision area. Use action-specific labels, not vague “Click here”. Buttons perform actions; links navigate. Use native semantics where possible.

- Filled: solid, high emphasis; outlined: moderate emphasis; text: low emphasis with clear affordance; ghost: transparent default with visible hover/pressed/focus. Icon-only: recognizable icon, descriptive accessible name and tooltip. FAB: one prominent contextual, frequent action per screen by default; avoid obscuring content, controls or safe areas.
- Center icon/label group horizontally and vertically; allow leading or trailing icons and consistent 8px default gap. Use shared typography, border, padding, theme and accent tokens. Keep labels legible in long/localized strings; expand width or reflow group, never clip or overlap.
- Semantic intent independent of brand: destructive uses accessible danger styling and explicit label; confirm consequential irreversible actions when appropriate. Warning/success only when warranted. Do not use color alone. In LTR form/dialog groups secondary left, primary right by default; respect platform and RTL conventions. Responsive groups retain logical reading/focus order.

## Geometry (CSS px web baseline)
| Size | Height | Inline padding | Icon | Label |
|---|---:|---:|---:|---:|
| XS | 28 | 8 | 12 | 11 |
| SM | 32 | 12 | 16 | 12 |
| MD (default) | 40 | 16 | 18 | 14 |
| LG | 48 | 20 | 20 | 15 |
| XL | 56 | 24 | 24 | 16 |

Heights are minimums; labels may require larger controls. Icon-only buttons square unless context requires otherwise. Derive normal radius round(R × .4), toolbar radius round(R / 3), FAB radius round(R × 2/3), R = platform corner radius 20–25px (24 default); default FAB 54px. Toolbar remains 32–36px, 16–18px icon, 8px gap, neutral idle; do not alter chart/table toolbar order or established KPI rules. Use an adequate hit area independently of visual geometry without overlapping adjacent targets.

## Interaction states
Default, hover, pressed, keyboard focus, disabled, loading, optional success and selected. Provide distinct feedback, visible focus ring, reduced-motion support and stable geometry (reserve spinner/label width; no layout shift). Loading prevents unintended duplicate submissions; success only after confirmed completion. Disabled prevents activation and explains why when useful; keep source info accessible during analytical data states. Selected is for actual toggles; use aria-pressed or appropriate selection semantics, not for momentary actions. Use aria-expanded and aria-haspopup for menu triggers where applicable; Escape dismisses menus and focus returns to trigger. Buttons must invoke actual actions; if a preview cannot implement one, label it illustrative or disable with explanation. Production cannot ship fake controls. Use concise actionable error feedback and preserve user input on failed submission.

## Accessibility
Web WCAG 2.2 AA minimum target 24×24 CSS px subject to exceptions; prefer larger targets, iOS 44×44 pt and Android 48×48 dp as platform guidance. Normal text contrast ≥4.5:1, large text ≥3:1, essential non-text indicators ≥3:1 where applicable. Validate actual rendered states in light/dark; derive contrasting foreground rather than hardcode black/white for every accent. Support Tab/Shift+Tab, Enter/Space for native buttons, visible focus, screen-reader accessible names, appropriate state announcement, hover/focus/touch tooltip access for icon-only buttons. No reliance on hover alone. Respect reduced motion and zoom.

## Implementation contract
Suggested fields: priority, variant, format, semantic, size, label, icon, iconPosition, disabled, loading, selected, success, fullWidth, tooltip, ariaLabel, type (button/submit/reset), onClick. Prefer native button type=button by default except intentional form submission. Preserve existing app functionality and permission boundaries. Use centralized tokens and existing UI primitives rather than duplicate components. For Figma, use Auto Layout, variants/properties, shared variables, accessible labels, handoff specs; only create Figma assets if requested.

## Acceptance
Check action hierarchy, recognizable labels, optical alignment, padding/radius, all relevant states, contrast, target size, keyboard/touch, reduced motion, stable loading width, real actions/error feedback, no duplicate submissions, semantic intent separate from accent, theme consistency, no responsive clipping. Confirm toolbar ordering and icon-only tooltips remain unchanged. Verify sorting handles nulls last in both directions, navigation responds to actual column overflow, exports genuinely work in production. Test long labels, 200% zoom and narrow widths; report PASS/FAIL/NOT VERIFIED. Quick Preview may use labeled demo data and explicit unsupported actions, not claim production readiness.

## Reference acknowledgment
Adapted from the user-supplied “Button Component Checklist & Usage Guidelines” credited to @vamshi.work. Original platform references: Apple HIG https://developer.apple.com/design/human-interface-guidelines/ ; Material Design 3 https://m3.material.io/components/buttons/overview ; WCAG 2.2 https://www.w3.org/TR/WCAG22/ ; Android accessibility https://developer.android.com/guide/topics/ui/accessibility . Code Design-specific geometry, routing, integration and acceptance rules are additions; this is an original condensed specification, not a reproduction of the guide.

## v2.11 Action Hierarchy & Confirmation refinement
Keep existing primary/secondary/tertiary priority independent of appearance and semantic intent. In the reference's four-pattern composition: Default = primary filled accent; Secondary = supporting neutral filled (new allowed alternative to outlined); Ghost = low-emphasis support; Destructive = explicit semantic red text/ghost, separated by divider or space where appropriate. No competing accent-filled actions. Destructive may be subtle on the main screen but explicit in confirmation. Confirmation dialog states action and consequences in plain language, uses explicit action labels (e.g. Conservar simulación / Eliminar simulación), no double negations or ambiguous Yes/No. Use safe cancel action and clear destructive confirmation, default focus to safer action when appropriate, accessible modal focus management and return, Escape/cancel without executing. Do not simulate irreversible action or claim completion before confirmed result. Use neutral secondary filled without changing palette role mapping. See motion.md for hover/pressed/focus/loading/success/confirmation timing; press scales visually only, no layout shift or reduced hit area. Retain established sizes, toolbars, accessible contrast and semantic tokens. Reference video illustrates hierarchy changes; actual motion values are proposed standards rather than measured source timings.
