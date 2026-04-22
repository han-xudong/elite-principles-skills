# Elite Principles Skills

[![License: MIT](https://img.shields.io/badge/license-MIT-15803d.svg)](LICENSE)
[![Personas: 10](https://img.shields.io/badge/personas-10-2563eb.svg)](#included-personas)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-plugin-111827.svg)](#install)
[![Cursor Ready](https://img.shields.io/badge/Cursor-ready-7c3aed.svg)](#use-with-cursor)

Source-grounded engineering personas for coding agents.

This repo turns public engineering philosophies into usable skills: not imitation, not quotes, and not fan-fiction. Each persona is reduced to operational guidance an agent can actually use under pressure: principles, behavioral constraints, and a default execution bias.

[Install](#install) · [Use with Cursor](#use-with-cursor) · [Examples](#examples) · [Included Personas](#included-personas)

## Contents

- [Elite Principles Skills](#elite-principles-skills)
  - [Contents](#contents)
  - [Why This Exists](#why-this-exists)
  - [Showcase Prompt](#showcase-prompt)
  - [Included Personas](#included-personas)
    - [Framing and Execution](#framing-and-execution)
    - [Correctness and Design](#correctness-and-design)
    - [Tools and Runtime Boundaries](#tools-and-runtime-boundaries)
    - [Operations and Production Reality](#operations-and-production-reality)
  - [How To Choose Quickly](#how-to-choose-quickly)
  - [Install](#install)
    - [Option A: Claude Code Plugin (recommended)](#option-a-claude-code-plugin-recommended)
    - [Option B: CLAUDE.md (per-project)](#option-b-claudemd-per-project)
    - [Option C: Local checkout (manual plugin path)](#option-c-local-checkout-manual-plugin-path)
  - [Use with Cursor](#use-with-cursor)
  - [Examples](#examples)
  - [Repository Shape](#repository-shape)
  - [Project Rules](#project-rules)
  - [Contributing](#contributing)
  - [License](#license)

## Why This Exists

Most persona prompting is shallow. It tends to be biographical, theatrical, or vague enough that it does not change engineering behavior in a reliable way.

This project is trying to do the opposite:

- grounded in public source material,
- focused on engineering decisions rather than personality cosplay,
- designed for real tasks like debugging, API design, rollout planning, refactoring, and code review.

If a claim cannot be defended from public material, it should not be here.

## Showcase Prompt

This is the shape of prompt the repo is meant to make possible:

```text
Use `andrej-karpathy`.
Task: Add email validation to the signup form.
Before writing code, surface any ambiguity in the request, define one falsifiable success check, and make the first change as small and testable as possible.
```

And when a hybrid is actually justified:

```text
Use `kent-beck` + `john-ousterhout`.
Take small safe steps with fast feedback, but keep pushing complexity behind a deeper module boundary instead of leaking bookkeeping to callers.
```

That is the product: sharper operating bias, not stylistic mimicry.

## Included Personas

The personas are grouped by the kind of engineering risk they are best at controlling.

### Framing and Execution

- [`andrej-karpathy`](skills/andrej-karpathy/SKILL.md) — ambiguity control, task framing, scope discipline
- [`john-carmack`](skills/john-carmack/SKILL.md) — direct implementation, runtime cost visibility, measurement
- [`kent-beck`](skills/kent-beck/SKILL.md) — tiny safe steps, feedback loops, reversible change

### Correctness and Design

- [`donald-knuth`](skills/donald-knuth/SKILL.md) — correctness, invariants, precise reasoning
- [`rich-hickey`](skills/rich-hickey/SKILL.md) — conceptual simplicity, de-complecting, value-oriented design
- [`john-ousterhout`](skills/john-ousterhout/SKILL.md) — deep modules, interface quality, complexity management
- [`sandi-metz`](skills/sandi-metz/SKILL.md) — delaying abstraction, truthful code under change

### Tools and Runtime Boundaries

- [`rob-pike`](skills/rob-pike/SKILL.md) — regularity, clear flow, low-ceremony tools
- [`jose-valim`](skills/jose-valim/SKILL.md) — explicit boundaries, composable systems, runtime-aware tooling

### Operations and Production Reality

- [`charity-majors`](skills/charity-majors/SKILL.md) — observability, production feedback, rollout realism

## How To Choose Quickly

Pick the persona that matches the dominant risk in the task.

- If the danger is solving the wrong problem, use `andrej-karpathy`.
- If the danger is hidden runtime cost or abstraction overhead, use `john-carmack`.
- If the danger is breaking correctness or violating invariants, use `donald-knuth`.
- If the danger is conceptual tangling, use `rich-hickey`.
- If the danger is shallow interfaces leaking too much knowledge, use `john-ousterhout`.
- If the danger is taking too large a step, use `kent-beck`.
- If the danger is interface clutter and too much ceremony, use `rob-pike`.
- If the danger is abstracting too early, use `sandi-metz`.
- If the danger is weak runtime validation or poor observability, use `charity-majors`.
- If the danger is unclear boundaries in tooling or runtime-aware architecture, use `jose-valim`.

If one persona clearly dominates, do not use a hybrid.

## Install

### Option A: Claude Code Plugin (recommended)

From within Claude Code, first add the marketplace:

```text
/plugin marketplace add han-xudong/elite-principles-skills
```

Then install the plugin:

```text
/plugin install elite-principles-skills@elite-principles
```

This installs the personas as a Claude Code plugin, making them available across all your projects.

### Option B: CLAUDE.md (per-project)

New project:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/han-xudong/elite-principles-skills/main/CLAUDE.md
```

Existing project (append):

```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/han-xudong/elite-principles-skills/main/CLAUDE.md >> CLAUDE.md
```

This installs the lightweight persona routing layer as project instructions, without requiring a plugin install.

### Option C: Local checkout (manual plugin path)

```bash
git clone https://github.com/han-xudong/elite-principles-skills.git
claude --plugin-dir /absolute/path/to/elite-principles-skills
```

Use this if you want to develop against the repo locally or avoid marketplace installation.

## Use with Cursor

This repository includes a committed Cursor rule at `.cursor/rules/elite-principles.mdc`, so the same persona-routing layer can apply in Cursor as well.

- In this repository: open the folder in Cursor and the rule will apply automatically because it is committed with `alwaysApply: true`.
- In another project: copy `.cursor/rules/elite-principles.mdc` into that project's `.cursor/rules/` directory.
- For setup notes and cross-tool guidance: see [CURSOR.md](CURSOR.md).

## Examples

Examples are intentionally compact and contrastive:

- [examples/single-personas.md](examples/single-personas.md): all ten personas, each with one suitable example and one misuse example
- [examples/hybrid-personas.md](examples/hybrid-personas.md): the supported pairs and when they are actually justified
- [examples/neutral.md](examples/neutral.md): the explicit no-persona fallback

The misuse examples are important. They are there to stop nearby personas from collapsing into each other.

## Repository Shape

The important top-level pieces are:

- `skills/`: one folder per persona, under `skills/<persona>/SKILL.md`
- `examples/`: single, hybrid, and neutral usage examples
- `agents/`: bundled Claude subagents, including the persona recommender
- `commands/`: helper commands for listing and recommending personas
- `CLAUDE.md` and `CURSOR.md`: tool-specific integration guidance

## Project Rules

Three rules define the project:

1. No invented quotes.
2. No unsourced principles.
3. No personas without enough public material to support actionable guidance.

This project is about engineering behavior, not mythology.

## Contributing

If you want to add or improve a persona, the quality bar is simple:

- bring sources,
- keep the behavior operational,
- keep adjacent personas meaningfully different.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the working rules.

## License

This repository is licensed under MIT. See [LICENSE](LICENSE) for details.
