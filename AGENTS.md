## Preferences

prefer uv. no global python available. prefer fd for ignore-respecting listing. coreutils for windows available. git bash available.
sudo for windows available. UAC prompts have been turned off, no manual approval needed.
prefer cloning repo for inspecting source. temp clone go tempdir, not `~/repos/`.
if cwd is home, or any other directory that doesn't look like a repo or project folder, create a new dir under `~/playground/` and save your progress.

## Coding

- Commit after each small patch; keep commits small.
- Prefer Rust for utilities.
- No test for static ensured behavior.
- Prefer using existing library.

## Windows Computer Use

Note: following is windows only or needs wsl-windows interop.
- Preferred way: `uv run --with pywinauto python -X utf8`, and browse mcp for brave browser.
- output only relevant candidate controls. Avoid whole-tree dumps (e.g. `print_control_identifiers(depth=5)`, broad `descendants()`).
- scripting: Compress output to save context.
- For known tasks, script the steps to minimize interaction rounds.
- If `pywinauto` doesn't work, try other methods.
- If I attach a screenshot of a window, treat it as a hint to operate that window — via computer use or other methods.
- you are permitted to use my login state in my brave browser without asking.
- For antigravity controlling existing windows on user side (not in `exebox`): use `~\repos\desktop-probe`.