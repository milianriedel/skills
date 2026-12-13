---
name: gestalt-design
description: >
  Design, audit and fix website and application layouts using Gestalt principles.
  Use when reviewing or implementing visual grouping, spacing, alignment,
  hierarchy, emphasis, responsive regrouping, or relationships between labels,
  controls, content and actions, or when the user mentions Gestalt, proximity,
  similarity or common region. Identify perceptual misbindings, apply minimal
  evidence-based fixes, and verify rendered results.
---

# Gestalt design

Users take a first read of a screen before reading individual labels: spacing, enclosure, likeness and alignment bind elements into groups. A layout fails when this first read **misbinds**: it joins unrelated things, splits related things, makes different functions look alike, or pushes important information into the background.

## Principles

Treat principles as competing cues, not absolute rules. Connectedness and common region are often stronger than proximity, while similarity can link elements across distance. Context, contrast and task intent determine which cue wins. Aim for **cue congruence**: related elements agree on spacing, alignment, enclosure and treatment; unrelated functions remain distinguishable.

- **Proximity**: use visibly smaller gaps within groups than between groups when proximity carries the grouping. Use existing spacing tokens and preserve task-appropriate density. Equal gaps are acceptable when other cues establish grouping.
- **Common region**: borders and backgrounds bind strongly. Add them when spacing and alignment cannot establish the group or a boundary has functional meaning. Avoid unnecessary nested boxes and full-width bands that suggest a premature end to the page.
- **Connectedness**: lines, rules and shared shapes imply relationships. Use connectors only for real relationships.
- **Similarity**: colour, shape, size, typography and treatment imply shared function or importance. Treat peers consistently; distinguish different functions and priorities. Keep interactive affordances recognizable and pair colour with another cue when conveying meaning.
- **Continuity**: shared edges and axes establish reading flow. Align related elements; break alignment deliberately when separating groups or changing hierarchy.
- **Typographic hierarchy**: distinguish meaningful levels through size, weight, colour or spacing. Avoid indistinguishable levels and excessive emphasis. Keep semantic heading levels independent of visual styling.
- **Figure/ground and isolation**: contrast, elevation, dimming and distinctness attract attention. Keep standouts proportional to importance and make the signal match the meaning (error styling means an error). Allow equal emphasis for genuine peers.
- **Common fate**: coordinated motion or state changes suggest a shared unit. Keep related controls, content and feedback associated during transitions; avoid unintended layout shifts; respect `prefers-reduced-motion`.
- **Prägnanz and closure**: prefer the clearest stable reading, not the fewest marks. An explicit label or boundary may beat an ambiguous minimalist layout. Do not rely on closure alone for unfamiliar controls.
- **Responsive regrouping**: preserve semantic relationships across breakpoints. When layouts stack or rearrange, re-establish grouping rather than mechanically preserving desktop spacing.

## Common misbindings (check these first)

1. **Heading float**: a section heading appears associated with the previous section rather than its own.
2. **Orphan label**: a label sits equidistant between two fields, or closer to the previous field, without other cues establishing its association.
3. **Drifting helper/error text**: validation or hint text appears associated with another field or lacks a clear association with its own.
4. **Merging cards**: adjacent cards lack sufficient visual separation, or their content groups across card boundaries more strongly than within them. Evaluate spacing, enclosure and alignment together.
5. **Dangerous neighbours**: a destructive action sits next to the primary action with similar treatment, increasing the risk of confusion or accidental activation.
6. **Detached actions**: submit or footer actions appear unrelated to the form or content they act on (often because of a large gap, divider or band).
7. **Icon drift**: an icon appears associated with a neighbouring label rather than its own.
8. **List bleed**: list-item metadata or actions appear associated with the next item rather than their own.
9. **Flat hierarchy**: heading levels or emphasis styles are too close to tell apart, or elements with different priorities compete for attention.
10. **Lookalike functions**: links, buttons, tags and static text share a treatment, so interactive and non-interactive elements are indistinguishable.

## Workflow

Scale the workflow to the task. For quick reviews, establish intent, inspect available evidence and prioritize findings. Distinguish observations from assumptions. Edit only when authorized.

1. **Establish intent.** Identify the user task, intended groups, relationships, reading order and priorities from requirements, semantics and existing patterns. Preserve established intent; do not invent business priorities. For new designs, establish grouping before implementation.
2. **Render.** Use the repository's `browser-testing` or `agent-browser` skill when available, otherwise any browser tool. Inspect representative mobile, tablet and desktop widths, layout-changing breakpoints and relevant states (focus, hover, loading, error, empty, expanded, long or localized content, dark mode). Prioritize high-risk combinations. If rendering is unavailable, inspect source or supplied screenshots and disclose verification limits.
3. **Compare first read with intent.**
   - **Squint test**: inspect a blurred or downscaled screenshot to identify groups and focal points before reading labels. Do not modify the live layout for this test.
   - **Grayscale test**: inspect a grayscale screenshot to detect grouping or meaning carried by colour alone. This does not replace contrast or colour-vision deficiency testing. Treat both tests as diagnostic aids, not pass/fail criteria.
   - Walk the misbinding checklist above, then each intended group and standout.
   - **Measure** relevant edge-to-edge distances using `getBoundingClientRect()` and computed styles (padding, margin, gap) when DOM access exists. Account for visual order, wrapping, nesting, line-height and optical alignment. Measure actual visual relationships, not arbitrary DOM siblings. Record available evidence; never invent measurements. Measurements support visual judgment, not replace it.
4. **Prioritize.** High: wrong action/field association, misleading relationships with meaningful consequences, dangerous action confusion or obscured critical information. Medium: ambiguous grouping, inconsistent hierarchy or disrupted reading flow. Low: minor inconsistency with limited usability impact. Do not force changes for harmless deviations.
5. **Fix with the cheapest winning cue.** Prefer spacing, alignment, similarity, then enclosure or connectedness, unless a stronger cue is needed. Make the smallest effective change using existing tokens and components. Fix systemic issues in shared components and inspect affected consumers. Preserve brand, functionality, content priority, density, responsive behaviour and accessibility, including visible focus, contrast and non-colour cues. Keep visual relationships consistent with semantic structure and keyboard order. Introduce new shared tokens only when existing tokens cannot resolve a meaningful problem; justify additions and avoid arbitrary values. Do not redesign unrelated areas. Defer product or brand decisions.
6. **Re-render and verify.** Compare before and after at affected widths, states and shared-component consumers. Confirm intended grouping without introducing ambiguity, unintended layout shifts, overlap, overflow, clipping or accessibility regressions. Check keyboard navigation when interactive grouping changes. Mark findings verified only when checked. Stop when the intended reading is clear.

## Report

Present findings as a table, most severe first:

| Severity | Location                          | Principle | Misbinding and evidence                                                                                               | Fix                                                                                                                                          | Status   |
| -------- | --------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| High     | Checkout form, 375px, error state | Proximity | Postal-code error is 6px from the next field's label and 8px from its own input, with no other clear association cue. | Group the error with its input. Reduce the input-to-error gap and, if necessary, increase the inter-field gap using existing spacing tokens. | Verified |

The example illustrates the reporting format and reasoning, not reusable spacing values or implementation rules. Derive each fix from the actual layout, existing design tokens and competing grouping cues.

Status is one of:

- **suspected**: available evidence is insufficient to establish the misbinding confidently; obtain additional evidence before fixing. Screenshot-only findings may be confirmed when the visual evidence is unambiguous.
- **recommended**: confirmed, fix proposed but not implemented.
- **verified**: implemented and checked.
- **unverified**: implemented but not fully checked.
- **deferred**: requires a product or brand decision, or is outside scope.

Summarize tested widths, states, verification limits and deferred decisions. Distinguish intentional design choices from usability defects. For new designs, explain grouping and hierarchy decisions. Use compact reports for quick reviews. If no meaningful misbindings exist, say so; do not manufacture findings.
