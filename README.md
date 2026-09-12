# Proof Craft

A proof-writing and proof-review skill shared by Codex and Claude.

- `SKILL.md`: self-contained skill entrypoint.
- `REFERENCE.md`: canonical proof-writing guidance, including technique
  skeletons, domain templates, and a self-review checklist.

The guidance is distilled from Chartrand, Polimeni, and Zhang,
*Mathematical Proofs: A Transition to Advanced Mathematics*, fourth edition.

## Existing Local Installation

The canonical checkout is `~/.claude/skills-src/proof-craft`.
The existing wrappers at `~/.claude/skills/proof-craft/SKILL.md` and
`~/.codex/skills/proof-craft/SKILL.md` both point to its `REFERENCE.md`.
They remain unchanged and are outside this repository.

Keep this checkout in place to preserve those existing references. To install
the skill elsewhere, keep `SKILL.md` and `REFERENCE.md` together; the entrypoint
uses a relative link. No additional packages are required to use the skill.

## Version Control

Review changes with `git diff`, then stage and commit the intended files.
Keep substantive proof guidance in `REFERENCE.md`.

Public repository: [fitelson/proof-craft](https://github.com/fitelson/proof-craft).
