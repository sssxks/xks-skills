## Preferences

use uv, no global python available. prefer fd for ignore-respecting listing. coreutils for windows available. git bash available.
sudo for windows available. UAC prompts have been turned off, no asking me.
prefer cloning repo for inspecting source. temp clone go tempdir, not `~/repos/`.
if cwd is home, or any other directory that doesn't look like a repo or project folder, create a new repo under `~/playground/`, and follow reusable-code.
use recycle bin to delete files. I may clear it after you deleted.

## Coding

- Commit after each small patch; keep commits small.
- Prefer Rust for utilities.
- No test for statically ensured behavior.
- Prefer using existing library.
- Profile before optimizing and verify changes with a second profile. NEVER REPORT only timing results for your optimization. ALWAYS report profile results to me.

## Windows Computer Use

Note: following is windows only or needs wsl-windows interop.
- Prefer `uv run --with pywinauto python -X utf8` for native Windows UI.
- Use Browse MCP first for live website behavior and browser workflows in Brave. When given a page URL, open that exact page and try the relevant interactions. For data integrations, inspect the requests and responses triggered by the UI, including query parameters, pagination and detail views.
- Before concluding that a website lacks a feature, check the live page. If Browse MCP is unavailable or blocked, explain the specific limitation and use the best available fallback.
- If `pywinauto` doesn't work, try other methods.
- If I attach a screenshot of a window, treat it as a hint to operate that window — via computer use or other methods.
- permitted without asking to use existing profile and cookies in my brave browser.
- if not asked to using an already opened app, try spawn in Annex first.