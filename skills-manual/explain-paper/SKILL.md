---
name: explain-paper
description: Explain a paper or given text with solid visualization.
---

# Explain paper

Deliver a runnable web page in the reader's language. The reader understands the whole argument by scrolling; at any point they can take over the same model the author uses, try an idea, and return to the argument.

## 1. Get the answer a reader would have received in chat

Unless the reader has already selected the text to preserve, **first spawn a fresh writing subagent with no inherited conversation or project brief.** 

The prompt could be simple: "Introduce this paper to me." For a standalone question, ask it directly. You can also include the reader's known background. No extra requirements or constraints.

Recommended way: codex exec with 6.3 astra in an randomized directory outside the repo. Preserve the distribution of unprompted "chat" style in 6.3 astra. Do not let your subagent spot this skill file. If needed, move the skill file outside auto discoverable skills directory temporarily. do this to ensure the text is natural, easily comprehensible and no deliberate prose.

## 2. Build the engine

**Build a simulation engine/trace visualizer/live code editor first.** Get that path working independently of the article. should be a solid implementation, high standard. good visualization comes from real impl. make it so good that it is independently reusable. use the original artifact if possible, re-implement if you need, focusing on nice interaction and efficiency, and never build a crappy demo.

2. Separate the model from storytelling and support exploration beyond the scripted examples. No hard code. What counts as "hard code" is intrinsically vague, because when visualizing a paper/blog, you need scripts to tell the story; separate scripts for the storyline from gameplay code.
3. Use a good project structure; do not use a single HTML/tsx file if not asked. proper web backend is often needed.
4. Annotate the original Markdown. It could look like this:

    ```md
    Look at [Node l _ r](#bind-children). The underscore drops the root value.
    We still have both subtrees. Why does the contract have to
    [match the same tree again](#repeat-match)?
    ```

    - Polish: code syntax highlighting. Replace ASCII art in the enriched article with HTML or SVG.
5. Do not make the article and the visualization feel like two worlds. The story should guide exploration (e.g. highlighting) in the engine.
6. Reuse existing libraries and visualization efforts freely. you are not required to build the engine from scratch.
7. Put the article on the left and a sticky visualizer on the right.
8. keep the page all light or all dark, and not introducing dark background if everything else is light.
9. no play button for if your visualization contains multiple steps or slides. show a list when expand and let user control it.

## Interface requirements

General tips for building a functional UI. Preserve the long-form article.

### Consistency & Polish
- Enforce consistent design tokens across the entire UI.
- Adapt interactions to input modalities (touch vs. pointer/mouse).
- Style third-party components and browser defaults (scrollbars, inputs, tooltips—avoid raw `title` attributes) or supply your own. Avoid the native browser dropdown look.

### Less is More
- Significantly debloat your visual.
- Cut filler copy, captions, and non-interactive chrome.
- Minimize borders and separators; rely on spacing and alignment first.
- Move optional explanations into help available on hover and keyboard focus. Keep instructions and consequences visible where the user acts.
- Use recognizable icons for frequent actions. Give icon-only controls accessible names and short tooltips. Check that the page heading still identifies the subject when navigation collapses to icons.
- *"Does the user actually need this?"*

### Avoid AI Vibe
- No box-in-box. Think about how to convey UI hierarchy.
- No `·` separators. Good for CLI/TUI, bad for GUI.
- For repeated items people scan or compare, use one continuous list with aligned columns and subtle row separators. Reserve individual cards for content that benefits from a distinct visual focus.
- Ensure readable font sizes and text contrast.

### Keep actions close to their context
- Edit simple values in place. Anchor a short picker to its trigger. When one item owns several entries, open a detail pane beside the list and highlight the owning row. Keep the list position stable.
- Put risk guidance at the relevant action. Let people dismiss reversible notices directly. For transient network failures, show the specific cause once and keep one clear retry path. Only claim there are no matches when the search is complete.
- In continuous lists, omit pagination, cache diagnostics, and footer counts unless they support a user decision.

### Performance & Craft
- Share layout measurements between skeletons and loaded content. Keep navigation mounted during tab transitions, animate only the changing content, and respect reduced motion. Check for icon flashes on a warm return.
- Keep short tags and action groups together at narrow widths. Allow local horizontal scrolling when wrapping would break alignment. Keep primary actions reachable and long instructions readable.
- Check the actual hit area separately from the glyph. At window edges, extend targets to the edge where safe. Inspect hover, focus, and selection at multiple display scales.
- When a shared control looks wrong, check its other consumers and fix shared defaults where appropriate. Compare rendered screens side by side, including long translations and open detail panes.
- Eliminate layout shifts and make loading smooth.
- Target a 5 ms budget (>120 Hz with headroom) for animation and high-frequency interactions (e.g. dragging, panning, zooming, typing text, etc.). No dropped or partially rendered frames.
- Reference: https://github.com/vercel-labs/web-interface-guidelines

### Backend & Data Modeling
- Visualize and structure UI state the same way it is modeled in the backend:
  - Model API contracts with Algebraic Data Types (ADTs) — plain structured data isn't enough.
  - Refactor cleanly across all layers; skip backwards-compatibility shims unless requested.
  - Note: Faithful modeling does not mean lazily dumping raw fields into a table.
- Never hardcode visualizations, data analysis, conclusions, or limitations.