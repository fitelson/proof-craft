# Proof Craft

A proof-writing and proof-review skill shared by Codex and Claude, for
**human-readable mathematical and logical proofs in papers**. It favors
introductory explanations and minimal assumed background: the reader should
understand the organizing idea, prerequisites, and reasoning behind the result.

- [SKILL.md](SKILL.md): scope and entrypoint.
- [REFERENCE.md](REFERENCE.md): the reader's background, proof strategies,
  detailed technique templates, domain examples, and review checklist.
- [Finite reductions](references/finite-reductions.md): optional guidance for
  paper arguments relying on finite cases or computations.
- [Codex metadata](agents/openai.yaml): display name and invocation prompt.

The core is informed by Gary Chartrand, Albert D. Polimeni, and Ping Zhang,
*Mathematical Proofs: A Transition to Advanced Mathematics*, fourth edition
(Pearson, 2018), especially Chapters 0 and 2-8. Later relation/function material
and research extensions are labelled. The guide also records Branden's stronger
explanatory conventions; it does not attribute all of them to the textbook.

This is an agent skill consisting of instructions, not a proof checker or a
formal-certificate generator. It requires no runtime packages. The textbook is
not bundled. Mathematical correctness and preferred exposition are assessed
separately: a valid proof can still need a clearer idea, an explanatory bridge,
or background introduced before use.

## Use

For example:

> Use the proof-craft skill to write this proof for a reader new to the topic. Introduce
> the necessary definitions, explain the strategy, and justify the key steps.

> Use the proof-craft skill to review this paper proof. Distinguish logical gaps from
> places where the reader needs more explanation, and give concrete repairs.

For a nonroutine proof, the default is a short Idea/Strategy paragraph followed
by the argument. A multipart proof gets a short roadmap. Formal verification
can provide supplementary evidence, but the paper must explain the reasoning.

These are ordinary requests usable with either tool. Codex also supports the
explicit skill mention `$proof-craft`.

## Install

Place the complete repository folder at `~/.codex/skills/proof-craft` for Codex,
or `~/.claude/skills/proof-craft` for Claude Code. Keep `SKILL.md`, `REFERENCE.md`,
`references/`, and `agents/` together; all skill links are relative. An existing
installation should be compared or backed up before replacement.

For a shared checkout elsewhere, link each tool's skill directory to it, or use
a local wrapper pointing explicitly to the checkout's `REFERENCE.md`. The latter
must preserve the human-readable paper-proof scope. Restart the tool or start
a new task if it has not discovered the skill yet.

## Branden's Shared Installation

The canonical checkout on the current Mac is:

```text
~/Dropbox/non-MUSIC/todo/shared-skills/proof-craft
```

The compatibility path `~/.claude/skills-src/proof-craft` links to that checkout.
Local Claude and Codex wrappers point through it to the shared reference. The
wrappers are deployment details outside this repository; substantive guidance
belongs in the shared checkout. On another Mac, use its actual Dropbox path.

The wrappers' frontmatter controls local skill discovery, so keep their name
and description aligned with `SKILL.md`. The local Codex wrapper has its own
`agents/openai.yaml`; after changing the repository's metadata, copy that file
to `~/.codex/skills/proof-craft/agents/openai.yaml` and verify that they match.
Wrappers must route optional finite-reduction guidance to the shared checkout
as well as routing the main reference.

Synchronizing the folder through Dropbox makes the source available on other
machines. Each machine still needs a local installation or link. Dropbox
synchronization does not automatically update an independent installed copy.

## Version Control

Review changes with `git diff`, check the relative links and skill frontmatter,
and exercise representative writing/review tasks before publishing a substantive
revision. Keep proof guidance in `REFERENCE.md` and specialized extensions in
their linked references. When updating an existing Git checkout, fetch and
review upstream changes before merging; preserve local work.

Public repository: [fitelson/proof-craft](https://github.com/fitelson/proof-craft).
