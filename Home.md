# PunyPython Wiki

**Possessing prodigious potential for producing pragmatic and proficient Python programs.**

PunyPython is an educational Python reference repository — a growing collection of runnable, heavily-commented scripts organized by topic and problem type.

## What is in this repo

Two kinds of content:

| Section | What it is |
|---|---|
| **LearnXinY/** | Structured transcription of the [Learn X in Y Minutes — Python](https://learnxinyminutes.com/python/) guide, expanded with original examples co-authored with Claude (Anthropic). Each topic is its own runnable file. |
| **Algorithm collections** (`Arrays/`, `Lists/`, `Mathmatical/`, `Textual/`) | Multiple implementations of the same problem side by side — meant to be read together, not picked as "the answer." |
| **venv_manager.py** | A small CLI utility for creating, listing, and deleting Python virtual environments. |

## Quick navigation

- [Repository Structure](Repository-Structure) — full file map with one-line descriptions
- [LearnXinY Reference](LearnXinY-Reference) — topic index for the language-guide section
- [Algorithm Approaches](Algorithm-Approaches) — which problems have multiple solutions and why
- [venv_manager](venv-manager) — CLI reference for the virtual-environment tool
- [Contributing](Contributing) — style guide, license requirements, and how to add examples

## Commenting philosophy

Scripts are commented at three intensities:

- **Rudimentary topics** (Primitives, Variables): comments label *what* each line does.
- **Intermediate topics** (Collections, ControlFlow): comments explain *why* a pattern is used or what pitfall it avoids.
- **Advanced topics** (Functions, Classes): comments focus on *when* to reach for a technique and what its trade-offs are.

## License

All content is released under [Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/).

- Core `LearnXinY/` examples transcribed from [learnxinyminutes.com/python](https://learnxinyminutes.com/python/) © its contributors.
- Original supplemental examples (marked "co-authored with Claude" in each file) © the repository contributors, also CC BY-SA 3.0.
- Algorithm files in `Arrays/`, `Lists/`, `Textual/`, and `Mathmatical/` are original implementations, CC BY-SA 3.0.
