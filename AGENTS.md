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
- use profiling to locate bottleneck and verify improvement. NEVER report only timing results for your optimization. ALWAYS report profile results to me.

## Windows Computer Use

- Prefer `uv run --with pywinauto python -X utf8` for native Windows UI.
- Use Browse MCP for live website behavior and browser workflows in Brave. permitted without asking to use existing profile and cookies.
- Use `uvx yt-dlp` for getting bilibili & youtube videos.
- If I attach a screenshot of a window, treat it as a hint to operate that window — via computer use or other methods.
- try `annex` for opening app in child session. for exising window, annex occupied by another agent, or encountering child session quirk, fallback to default session.
- If `pywinauto`, browse mcp doesn't work, fallback to other methods.
