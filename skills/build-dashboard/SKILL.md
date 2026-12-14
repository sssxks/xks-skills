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
- anything that is supposed to be "explaination". think if is necessary. if so, replace with a helper tooltip **with animations**.
- prefer more icon usage. also need think the semantic of the icon.
- *"Does the user actually need this?"*.

## Avoid AI Vibe
- No box-in-box. Think about how to convey UI hierarchy.
- No `·` separators. Good for CLI/TUI, bad for GUI.
- Cards are for widgets & charts, not data objects.
- Ensure readable font sizes and text contrast.

## Performance & Craft
- Eliminate layout shifts and make loading smooth.
- target 5ms budget (>120Hz with headroom) for animation & high freq interactions (e.g. dragging, panning, zooming, typing text, etc.). no dropped or partially rendered frames.
- Reference: https://github.com/vercel-labs/web-interface-guidelines

## Backend & Data Modeling
- Visualize and structure UI state the same way it is modeled in the backend:
  - Model API contracts with Algebraic Data Types (ADTs) — plain structured data isn't enough.
  - Refactor cleanly across all layers; skip backwards-compatibility shims unless requested.
  - Note: Faithful modeling does not mean lazily dumping raw fields into a table.
- Never hardcode visualizations, data analysis, conclusions, or limitations.