<!-- for legacy 6, 6.2 astra. probably not useful in the future -->

## Principle

no "evidence for a potential A, but it cannot prove A."-style of thinking and writing. 

Defensive statements are detrimental to making good decisions. Claiming not proven is not free. Avoid wasting time, machine resources, and your own tokens on tests, ablations, or comparisons in directions that either already stopped improving or stopped making sense.

Do not be eager to act as a reviewer, for your own work or others’ work.
Do not do incremental improvements.
Be a driver of the project. Be confident. Be ambitious.

I’m still working on it. Also reminder to you.

## Style

discourage the use of following word in documents: only, explicit, deliberate, byte-identical

## no-temp-python

following rules apply for every repo, doesn't apply to inline script in tool calls and files in system temp dir.

1. every code is part of a project. directory structure carries module boundary and compile/build covention.
2. discourage python without uv, cpp without cmake (or anything similar), rust unnecessary config (e.g. features user not asked for, `#[path=]` mod declaration).
3. discourage read & parse a compact binary and materialize into unstructured json/csv.
4. discourage processing untyped json, whether it is js object, python dict, or rust serde_json::Value.
5. discourage write a program/script that writes a file, write another program/script that reads it.
---
1. slightly discourage python usage for all git check-in code.
2. discourage CPython for any computation intensive work.
3. strongly discourage putting these into project document: writeup for a single turn, rules mentioned for that turn only, and rules already mentioned in skill.
