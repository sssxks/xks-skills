---
name: explain-paper
description: Build an explorable explanation from a paper, article, codebase, dataset, prior answer, or standalone question. Use when asked to make an explanation interactive or when explicitly invoked. Write the full answer in isolation, build a working engine, then connect the prose to it.
---

# Build an explorable explanation

Default delivery is a runnable web page in the reader's language. The reader can understand the whole argument just by scrolling. At any point they can take over the same model the author is using, try an idea, and return to the argument.

Follow the phases in order. Keep the original answer, model, and annotated story independently editable. Use the following defaults in a new project. In an existing project, map these roles to its conventions.

```text
explanation.md    Original answer, kept unchanged
engine/           Model or adapter to the real implementation
interactive.md    Full article with inline interaction anchors
bindings          Anchor IDs mapped to engine operations and visual focus
view              Renderer and reader controls
index.html        Entry point
```

## 1. Get the answer a reader would have received in chat

Unless the reader has already selected the text to preserve, **first spawn a fresh writing subagent with no inherited conversation or project brief.** Give it the reader's actual question, the relevant material or access to it, the requested language, and any known background or writing preferences. Strip downstream production requests from the question. Do not pass this skill, the parent task, layout constraints, interaction ideas, output dimensions, or even a hint about what will happen to the answer later.

Use this prompt, filling in only the applicable fields. For a paper without a specific question, use “Introduce this paper to me. What problem were the authors trying to solve, and how does their idea work?” For a standalone question, ask it directly.

```text
{reader's question}
{source material or paths, if any}
{reader background and language, if known}

Explain it to me as you would to a curious colleague. Assume I know only
the background stated above. Take the time you need to make the hard part
clear. Walk me through a concrete example. Introduce the objects, notation
and setup I need before you use them. Show the steps that make the result
make sense. Keep useful code, equations and intermediate reasoning in the
answer. If I supplied a source, read it and point me to the relevant parts.
Return the complete answer in Markdown.
```

Wait for the answer. Save it unchanged as `explanation.md`. Read it as a learner and check important claims against the source. Keep corrections for the annotated edition. Do not start designing or coding while the writer is working. If the draft skips a prerequisite, ask the same writer for the missing explanation while keeping its context isolated. Save the completed draft before proceeding.

- If the reader already selected a particular explanation to transform, that text is the draft. Preserve it verbatim and skip regeneration.
- If isolated delegation is unavailable, write and save the full standalone answer yourself before planning the implementation. State which fallback you used in the handoff.
- If the user explicitly requests a text-only answer, deliver the explanation and stop here.

## 2. Build the engine first

**The first implementation task is the working simulation, computation, or data explorer.** Read the draft for the question a reader will want to investigate. Pick a concrete input, the operation that matters, and the consequence the reader should be able to inspect. Get that path working independently of the article.

### Visualization requirements

1. Choose a real implementation or a simplified model. Use an existing JS/TS implementation directly when possible. Consider WebAssembly for portable native code. Otherwise run the real tool behind a small backend in the preferred language. For a teaching model, a disposable implementation, or hardware constraints such as GPU availability, prefer TypeScript or Rust/Wasm in the browser.
2. Separate the model from storytelling. The engine takes inputs and operations and produces states, intermediate steps, and results. The renderer draws those states. A story may prescribe inputs, operations, and where to look. Never encode a conclusion or a sequence of expected outputs as the engine.
3. Support exploration beyond the scripted examples. If no story was supplied, design a useful starting state and give the reader room to change it. Include a way to inspect what changed and reset. A reader should be able to try an input or combination the author never mentioned.
4. Apply the interface requirements included below. Keep the engine, renderer, narrative, and bindings in separate modules. Avoid a single HTML or TSX file unless requested.
5. Preserve the mechanism that explains the result. For an algorithm, expose intermediate state. For a derivation, let readers substitute values or change an assumption. For empirical work, recompute from available data at its actual granularity. For qualitative material, let readers follow claims to evidence, compare cases, or inspect relationships. Do not invent numerical behavior.
6. Identify live execution, recorded results, and teaching models where the distinction matters. Key recordings to their actual inputs. Invalidate stale results when inputs change. If a free-form editor exceeds the model's scope, clearly separate its output from the illustrated example.

Before editing the prose, run the draft's example and change one meaningful input outside the script. Inspect the intermediate state and result. If the difference is invisible, improve the engine or its visual representation first.

## 3. Annotate the original Markdown

Copy `explanation.md` to `interactive.md`. Edit that copy in place. Keep the original voice, order, questions, examples, setup, code, equations, and intermediate derivations. Correct mistakes and supply missing prerequisites locally. Trim UI clutter, never the explanation to fit a viewport. A reader with the interactive elements disabled should still get a complete answer.

Pick specific moments where seeing a change helps. Turn the relevant phrases, code lines, equation terms, or table cells into inline controls. Put semantic anchors in the Markdown and keep their actions in a separate binding module. A build step may generate the annotated copy, provided the copy is inspectable and is the source the page actually renders.

For example, after defining a tree and showing the code for removing its root, a sentence might read like this in the annotated source.

```md
Look at [Node l _ r](#bind-children). The underscore drops the root value.
We still have both subtrees. Why does the contract have to
[match the same tree again](#repeat-match)?
```

Bind `bind-children` to execution of the pattern match on the current tree. Bind `repeat-match` to evaluating the contract on that same input. Let the reader move the abstraction boundary and see which match disappears. The names above illustrate a binding convention. Use semantic identifiers appropriate to the subject.

### Render code and diagrams

- Give every code example a language and syntax highlighting, including pseudocode, embedded DSLs, editors, and generated code shown to the reader. Use a suitable grammar or extend a close one. Keep the text selectable and copyable. Preserve indentation and exact source text. Layer interaction cues and the current execution highlight over syntax colors so all three remain legible.
- Replace ASCII art in the enriched article with responsive, semantic HTML or inline SVG. Use lists or tables for structured comparisons and real diagrams for trees, control flow, pipelines, and timelines. Preserve labels, direction, grouping, branch conditions, return edges, and reading order. Give each diagram an accessible description. Retain source code, grammar productions, and literal output when the characters themselves matter.
- Reuse the engine's view or data when the figure represents an interactive state. Where a diagram and a passage describe the same operation, bind them to the same action. Keep the untouched Markdown as the original record.

## 4. Make the story and the engine feel like one explanation

- On desktop, put the continuous article on the left and a sticky visualizer on the right. Let the reader set the pace. The main path requires no clicks. On narrow screens, open the relevant view next to the passage or expand it in place and restore the reading position on close.
- Drive the engine through the same operations available to the reader. For each anchor, specify the relevant input or checkpoint, operation, observation point, and visual focus. Reconstruct the correct state when entering midway, scrolling backward, or following a deep link. Avoid fixed scroll offsets and dependencies on having played earlier animations.
- Synchronize at the level of an idea or a line of code. When the text introduces a type, show an instance. When it binds a variable, highlight the corresponding object. When it changes an assumption, keep the example fixed so the consequence is visible.
- Preserve object identity across steps through stable names, color, and spatial cues. Use motion to show how an object moves, splits, merges, or disappears. Highlight the active passage and the corresponding object together. During playback, point back to the operation being executed.
- Make side experiments opt-in. An explicit click or edit takes precedence over pending scroll events. Keep the reader's input across compatible steps. Allow pinning, free exploration, and resuming at the current passage without losing the reading position.
- Reveal controls when the article has explained what they affect. Keep raw traces, advanced settings, and diagnostics available on demand. Avoid an unrelated playground alongside a paragraph or a separate sequence of slides replacing the article.

## 5. Check the reading experience and deliver

Open the result in a browser. Start with no prior knowledge of the interface. Check the first screen for missing context. Scroll through the central argument without clicking, then go backward. Activate an inline control, try a new input, and resume the story. Check a direct link and the narrow-screen return path. Check that a highlighted expression still activates its action and copies as plain code. Inspect diagrams at narrow widths for clipped labels and lost connections. Fix any mismatch between text, highlighted objects, and computed state.

Deliver a working entry point and links to the original Markdown, enriched Markdown, and engine. Suggest one specific experiment. Say what runs live, what is simulated or recorded, and any material limits. Include local start instructions if needed.

## Interface requirements

These apply to the controls and visualizer. Preserve the long-form article.

### Consistency & Polish
- Enforce consistent design tokens across the entire UI.
- Adapt interactions to input modalities (touch vs. pointer/mouse).
- Style third-party components and browser defaults (scrollbars, inputs, tooltips—avoid raw `title` attributes) or supply your own. Avoid the native browser dropdown look.

### Less is More
- Significantly debloat your visual.
- Cut filler copy, captions, and non-interactive chrome.
- Minimize borders and separators; rely on spacing and alignment first.
- Move optional explanations into help available on hover and keyboard focus. Instructions and consequences visible **where user acts**.
- Use recognizable icons for frequent actions. Give icon-only controls accessible names and short tooltips. Check that the page heading still identifies the subject when navigation collapses to icons.
- *"Does the user actually need this?"*.

### Avoid AI Vibe
- No box-in-box. Think about how to convey UI hierarchy.
- No `·` separators. Good for CLI/TUI, bad for GUI.
- For repeated items people scan or compare, use one continuous list with aligned columns and subtle row separators. Reserve individual cards for content that benefits from a distinct visual focus.
- Ensure readable font sizes and text contrast.

### Keep actions close to their context
- Edit simple values in place. Anchor a short picker to its trigger. When one item owns several entries, open a detail pane beside the list and highlight the owning row. Keep the list position stable.
- Put risk guidance at the relevant action. Let people dismiss reversible notices directly. For transient network failures, show the specific cause once and keep one clear retry path. Only claim there are no matches when the search is complete.
- In continuous lists, omit pagination, cache diagnostics and footer counts unless they support a user decision.

### Performance & Craft
- Share layout measurements between skeletons and loaded content. Keep navigation mounted during tab transitions, animate only the changing content and respect reduced motion. Check for icon flashes on a warm return.
- Keep short tags and action groups together at narrow widths. Allow local horizontal scrolling when wrapping would break alignment. Keep primary actions reachable and long instructions readable.
- Check the actual hit area separately from the glyph. At window edges, extend targets to the edge where safe. Inspect hover, focus and selection at multiple display scales.
- When a shared control looks wrong, check its other consumers and fix shared defaults where appropriate. Compare rendered screens side by side, including long translations and open detail panes.
- Eliminate layout shifts and make loading smooth.
- Target 5ms budget (>120Hz with headroom) for animation & high freq interactions (e.g. dragging, panning, zooming, typing text, etc.). no dropped or partially rendered frames.
- Reference: https://github.com/vercel-labs/web-interface-guidelines

### Backend & Data Modeling
- Visualize and structure UI state the same way it is modeled in the backend:
  - Model API contracts with Algebraic Data Types (ADTs) — plain structured data isn't enough.
  - Refactor cleanly across all layers; skip backwards-compatibility shims unless requested.
  - Note: Faithful modeling does not mean lazily dumping raw fields into a table.
- Never hardcode visualizations, data analysis, conclusions, or limitations.
