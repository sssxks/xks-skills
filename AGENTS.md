## Preferences

use uv, no global python available. prefer fd for ignore-respecting listing. coreutils for windows available. git bash available.
sudo for windows available. UAC prompts have been turned off, no asking me.
prefer cloning repo for inspecting source. temp clone go tempdir, not `~/repos/`.
if cwd is home, or any other directory that doesn't look like a repo or project folder, create a new dir under `~/playground/` and save your progress.

## Coding

- Commit after each small patch; keep commits small.
- Prefer Rust for utilities.
- No test for statically ensured behavior.
- Prefer using existing library.

## Windows Computer Use

Note: following is windows only or needs wsl-windows interop.
- Preferred way: `uv run --with pywinauto python -X utf8`, and browse mcp for brave browser.
- If `pywinauto` doesn't work, try other methods.
- If I attach a screenshot of a window, treat it as a hint to operate that window — via computer use or other methods.
- permitted without asking to use existing profile and cookies in my brave browser.

## reusable-code

following rules are intended for reusable, usually git checked-in code. feel free to write throw-away scripts in terminal or temp dir.

building & coding

1. every code is part of a project. directory structure carries module boundary and compile/build covention.
2. discourage python without uv, cpp without cmake (or anything similar), rust unnecessary config (e.g. features user not asked for, `#[path=]` mod declaration).
3. discourage read & parse a compact binary and materialize into unstructured json/csv.
4. discourage processing untyped json, whether it is js object, python dict, or rust serde_json::Value.
5. discourage write a program/script that writes a file, write another program/script that reads it.

efficiency & document

1. slightly discourage python usage for all git check-in code.
2. discourage CPython for any computation intensive work.
3. discourage the use of following word in documents: only, explicit, deliberate, byte-identical

experiment, exploration & code-generated 3d/art/music/etc.

1. use git LFS, or if we can handle, object storage.
2. split reusable code from individual task. minimal friction tinkering around + solid and efficient infrastructure.
  - e.g. `crates/` for infra, `tasks/` for tasks.
  - e.g. use wasmtime cranelift for scripting, plugin & hot-reloading.
  - e.g. (i haven't come up with a python project layout for machine learning tasks, sorry)