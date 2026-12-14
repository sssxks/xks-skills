---
name: build-visualization
description: apply when building an visualization.
---

1. decide: real thing v.s. simplified model. 
  - real thing: if the thing is already in js/ts, use directly. wasm is also sweet spot. otherwise, write a backend in preferred language.
  - simplified model: constriant(e.g. GPU, etc.), or throwaway model. implement in ts/rust-wasm, prefer no backend, because you are already going to build your own impl.
2. no hard code. what is "hard code" is intrinsically vague, because when visualizing an paper / blog, you need scripts to tell the story; separate scripts for storeline from gameplay code.
3. if no given story, you need to design the open-world exploration for the user, apart from building the simulator itself.
4. refer to `build-dashboard` skill for functional GUI preferences.
5. never structure as an single HTML/tsx if not asked.