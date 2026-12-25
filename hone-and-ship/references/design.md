# Design

## Start with the product

- Inspect the actual screen or prototype as well as its source. Identify the framework, brand assets, tokens, components, and interaction conventions. Capture a baseline when before-and-after inspection will help.
- Frame the user, task, platform, business goal, constraints, and observable success criteria. For a small UI fix, address the specific obstacle. For an unclear flow, use available research, map the critical path, and prototype the uncertain step before investing in visual detail. Label research hypotheses as hypotheses.
- Scale the intervention. For polish, keep the product identity, working features, and information order within the brief. Fix the problems visible in the baseline. A new product or substantial redesign warrants a shared direction covering layout, semantic color, typography, spacing, density, component states, motion, and responsive and accessibility rules.
- For a new direction, write five short notes: product and audience, character, the materials or setting it belongs to, one or two places for visual emphasis, and one signature detail. Borrow the logic of a reference, such as its treatment of hierarchy or light, and derive the content and composition from the product.
- Where an authorized local design catalog is available and useful, consult the smallest relevant category. Check suggestions against the brand, user task, and actual stack. Identify findings only from searches you ran.
- For brand and creative assets, confirm the audience, placement, dimensions, and channel constraints. Use supplied brand assets and inspect the final crop or export at its intended size.

## Polish in order

Use all nine passes for a broad polish. For a focused change, use the affected passes. Existing brand and platform conventions take precedence over sample values.

1. **Spacing.** Use shared tokens. A 4px base is a useful starting point for a new system. Align repeated rows and columns. Use smaller gaps within groups and larger gaps between groups.
2. **Color.** Establish distinct semantic roles for surfaces, text, focus, and status. A neutral scale plus one dominant accent is a starting point. Reserve emphasis for meaningful actions, selection, or data. Check actual foreground and background pairs.
3. **Icons.** Use one icon family and consistent sizing and stroke. Keep labels where symbols alone are ambiguous. Mirror directional icons selectively in right-to-left layouts.
4. **Copy.** Show real content and concrete actions. Remove text that duplicates the surrounding UI. Use [Writing](writing.md) for useful labels, comparisons, and recovery messages.
5. **Type.** Establish clear roles, readable line lengths, and a small set of weights. Use tabular figures for columns of numbers. Check wrapping with long content and actual localized strings.
6. **Layout.** Prioritize the main task and give the first screen a clear reading order. Use a fluid app shell for tools and enough space for a landing page's product story. Let mobile reorder or simplify dense content according to the task.
7. **Details.** Align nested radii and control sizes. Make focus, hover, selection, and disabled states recognizable. Choose a chart for the user's question, give units and comparison periods, and use a table where exact lookup is the main job.
8. **Visuals.** Use a real product view, a meaningful chart, or a brand-appropriate image when it helps the user understand the product. Plan the crop and space for readable copy. Size assets for delivery and reserve space for media to avoid layout shift. Let one or two meaningful visuals carry the richness and keep surrounding controls quiet.
9. **Motion.** Add feedback or continuity where it communicates a real state change. Prefer short transitions and inexpensive properties such as opacity and transform. Match pointer effects to pointer capabilities, honor reduced motion, and keep touch and keyboard paths complete.

Judge decoration by whether it conveys meaning, supports the brand, or improves orientation. Treat gratuitous glow, gradient text, filler badges, and repeated card grids as candidates for removal. If the screen would still fit a different product after a name swap, revisit the copy, focal content, or signature detail before adding decoration.

## Make it usable and verify it

- Model the consequential states, including loading, empty, error, success, disabled, offline, and destructive confirmation where relevant. Wire the controls, preserve input on failure, and provide recovery. Use native or semantic controls and accessible names, relationships, and state.
- Check the primary flow across representative narrow and wide viewports. Exercise long text, zoom or reflow, keyboard operation, visible and unobscured focus, contrast, and appropriate touch targets. For web work targeting WCAG AA, check at least 4.5:1 for normal text and 3:1 for large text, plus applicable non-text contrast.
- For RTL, set the correct language and direction, use logical layout properties, mirror only direction-sensitive controls, and isolate mixed-script strings and signed numbers. Use script-appropriate fonts, zero added tracking for Arabic, and locale-aware number formatting. Check progress and chart reading order against their actual meaning.
- Use observed behavior, a prototype test, or a short usability task to resolve uncertain trade-offs. Review a rendered view when available. Automated checks complement visual inspection and real interaction.
- For design systems, share semantic tokens and behavior where components repeat. For handoff, record only the specs the implementer needs: variants, states, assets, responsive behavior, accessibility, and acceptance criteria.
