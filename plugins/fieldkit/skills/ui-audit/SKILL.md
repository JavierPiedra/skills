---
name: ui-audit
description: Only when explicitly invoked, audit rendered UI for color hierarchy, competing accents, neutral tint and visual noise using the 60/30/10 heuristic and a blur test.
---

# ui-audit

Review the color hierarchy of a screen or flow. Work read-only by default.
Recommend the smallest changes that improve visual focus without changing
product behavior. Do not edit code, design files, or production systems unless
the user separately requests implementation.

## Collect evidence

- When project sources are available, read the applicable instructions, design
  guide, tokens and styles for the affected components. Use the established palette.
- Inspect the rendered UI. Use supplied screenshots or
  capture the requested routes at relevant viewport sizes, themes, and states.
  Record the route, viewport, theme, and state for each capture. Use only an
  authorized browser or connector. Leave private authentication to the user.
  Do not change live data.
- Identify the screen's intended primary action from the task or actual UI.
  If it is ambiguous, report that ambiguity.
  If only source is available, distinguish code findings from unverified
  visual findings.

## Audit criteria

1. **Color distribution (60/30/10).** Aim for roughly 60% dominant neutral
   background, 30% secondary surfaces (cards, sidebar, panels), and at most
   roughly 10% accent. Judge visible surface area and perceived emphasis.
   Label the split for each viewport as an estimate. A third competing hue should be reduced
   to accent weight or removed when it has no distinct purpose. Treat the ratios
   as a guide.
2. **Accent count.** Count distinct accent-bearing UI elements in each
   viewport and identify their purpose. More than three is a warning that
   emphasis may be diluted. Check the effect before recommending a change. Reserve the strongest
   accent treatment for one primary action where the screen has one.
   Distinguish independent emphasis from repeated elements that convey the
   same state or function. Note intentional exceptions.
3. **Neutral tint.** Check whether backgrounds, borders, and secondary
   surfaces share an intentional warm or cool undertone. If the neutrals
   clash with the palette, consider mixing approximately 4% of the accent
   color into the base neutral through the existing design tokens. Do not
   tint every neutral indiscriminately or introduce another arbitrary hue.
   Preserve contrast in both light and dark themes where supported.
4. **Blur test.** Blur a copy of each representative screenshot until text
   and fine detail disappear while the main regions remain visible. Use an
   available local image-processing tool. Never alter the application to
   perform the test. Check for a dominant neutral field, coherent secondary
   regions and a small focal accent. Identify competing patches. Keep original and blurred evidence when possible. If a blur
   cannot be produced or inspected, mark the test unverified.

Do not sacrifice accessibility, focus indicators, error/warning/success
semantics, chart encoding, or meaningful brand and content imagery to meet
a ratio or element count. Identify these exceptions separately. Check
affected text, controls, and state indicators against applicable contrast
requirements. Report any contrast that could not be measured. A visual
pass does not establish accessibility compliance.

## Report

Lead with the most important change (or state that no change is warranted).
Cover these points for each inspected screen.

- Route/state, viewport, theme, and screenshot evidence.
- Estimated neutral / secondary / accent split and the accent count, with
  any semantic exceptions identified.
- Pass, needs change, or unverified for each of the four audit criteria.
- Order findings by impact. Identify the affected element, evidence, effect
  on hierarchy and the smallest specific correction. Name the existing
  token or component when known. Avoid generic aesthetic judgments.
- Verification gaps and any accessibility conflicts.

Keep recommendations within the color audit. If implementation is requested,
use existing tokens and verify the same captures, including the blur test,
after the change. Do not claim an improvement without before/after evidence.
