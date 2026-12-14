---
name: reusable-code
description: Reusable and maintable code. use these instructions when starting a brand new project (coding project or code2design/art/3d/music/...), or answering the user's request to "clean up" code or refactor project structure.
---

following rules are intended for reusable, usually git checked-in code. feel free to write throw-away scripts in terminal or temp dir.

building & coding

1. every code is part of a project. directory structure carries module boundary and compile/build covention.
2. discourage python without uv, cpp without cmake (or anything similar), rust unnecessary config (e.g. features user not asked for, `#[path=]` mod declaration).
3. discourage read & parse a compact binary and materialize into unstructured json/csv.
4. discourage processing untyped json, whether it is js object, python dict, or rust serde_json::Value.
5. discourage write a program/script that writes a file, write another program/script that reads it.

efficiency & document

1. slightly discourage python usage overall, especially projects with no other ppl collaborating on.
2. discourage CPython for any computation intensive work.
3. discourage the use of following AI common word in documents: only, explicit, deliberate, byte-identical

experiment, exploration & code-generated 3d/art/music/etc.

1. use git LFS, or if we can handle, object storage.
2. split reusable code from individual task. minimal friction tinkering around + solid and efficient infrastructure.
  - e.g. `crates/` for infra, `tasks/` for tasks.
  - e.g. use wasmtime cranelift for scripting, plugin & hot-reloading.
  - e.g. (i haven't come up with a python project layout for machine learning tasks, sorry)