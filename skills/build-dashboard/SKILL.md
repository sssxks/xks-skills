---
name: build-dashboard
description: Use when building an functional GUI, e.g. dashboard, editor, ...
---

## Consistency & Polish
- Enforce consistent design tokens across the entire UI.
- Adapt interactions to input modalities (touch vs. pointer/mouse).
- Style third-party components and browser defaults (scrollbars, inputs, tooltips—avoid raw `title` attributes) or bring own own. do not use user agent native drop down look.

## Less is More
- Significantly debloat your visual.
- Cut filler copy, captions, and non-interactive chrome. 
- Minimize borders and separators; rely on spacing and alignment first.
- Move optional explanations into help available on hover and keyboard focus. Keep essential instructions and consequences visible where the user acts.
- Use recognizable icons for frequent actions. Give icon-only controls accessible names and short tooltips. Check that the page heading still identifies the subject when navigation collapses to icons.
- *"Does the user actually need this?"*.

## Avoid AI Vibe
- No box-in-box. Think about how to convey UI hierarchy.
- No `·` separators. Good for CLI/TUI, bad for GUI.
- For repeated items people scan or compare, use one continuous list with aligned columns and subtle row separators. Reserve individual cards for content that benefits from a distinct visual focus.
- Ensure readable font sizes and text contrast.

## Keep actions close to their context
- Edit simple values in place. Anchor a short picker to its trigger. When one item owns several entries, open a detail pane beside the list and highlight the owning row. Keep the list position stable.
- Put risk guidance at the relevant action. Let people dismiss reversible notices directly. For transient network failures, show the specific cause once and keep one clear retry path. Only claim there are no matches when the search is complete.
- In continuous lists, omit pagination, cache diagnostics and footer counts unless they support a user decision.

## Performance & Craft
- Share layout measurements between skeletons and loaded content. Keep navigation mounted during tab transitions, animate only the changing content and respect reduced motion. Check for icon flashes on a warm return.
- Keep short tags and action groups together at narrow widths. Allow local horizontal scrolling when wrapping would break alignment. Keep primary actions reachable and long instructions readable.
- Check the actual hit area separately from the glyph. At window edges, extend targets to the edge where safe. Inspect hover, focus and selection at multiple display scales.
- When a shared control looks wrong, check its other consumers and fix shared defaults where appropriate. Compare rendered screens side by side, including long translations and open detail panes.
- Eliminate layout shifts and make loading smooth.
- target 5ms budget (>120Hz with headroom) for animation & high freq interactions (e.g. dragging, panning, zooming, typing text, etc.). no dropped or partially rendered frames.
- Reference: https://github.com/vercel-labs/web-interface-guidelines

## Backend & Data Modeling
- Visualize and structure UI state the same way it is modeled in the backend:
  - Model API contracts with Algebraic Data Types (ADTs) — plain structured data isn't enough.
  - Refactor cleanly across all layers; skip backwards-compatibility shims unless requested.
  - Note: Faithful modeling does not mean lazily dumping raw fields into a table.
- Never hardcode visualizations, data analysis, conclusions, or limitations.
