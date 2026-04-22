# Single Persona Examples

Use this file when one dominant engineering risk clearly outweighs the others.

Rule of thumb: prefer one persona first. Reach for a hybrid only when one persona would predictably miss a second important tradeoff.

## Quick Guide

| Skill ID | Best fit | Common misroute |
| --- | --- | --- |
| `andrej-karpathy` | task framing, ambiguity control, scope discipline | performance or cost-model work |
| `john-carmack` | direct low-overhead implementation, measurement | vague tasks that first need reframing |
| `donald-knuth` | invariants, correctness, explanation | abstraction-timing decisions |
| `rich-hickey` | conceptual de-complecting | duplication-versus-abstraction timing |
| `john-ousterhout` | deep modules, caller complexity reduction | simple tool-surface cleanup |
| `kent-beck` | tiny safe steps, fast feedback | large boundary redesign |
| `rob-pike` | regularity, visible flow, low ceremony | deep encapsulation work |
| `sandi-metz` | delaying abstraction, preserving truthful code | conceptual untangling |
| `charity-majors` | production feedback loops, observability, rollout | proof-heavy algorithmic reasoning |
| `jose-valim` | explicit composable boundaries plus runtime-aware tooling | plain CLI simplification |

## Andrej Karpathy

Use `andrej-karpathy` when you want the agent to surface ambiguity, avoid speculative abstractions, and define success criteria before implementation.

Suitable example:

"Use `andrej-karpathy`. Surface any ambiguity before writing code, avoid speculative abstractions, and define the validation check before implementation."

Why it fits: the dominant risk is silent assumption drift and overbuilding.

Misuse example:

"Use `andrej-karpathy` to rewrite this rendering loop for lower cache-miss rates and benchmark the impact of each memory layout change."

Why this is a misuse: this is primarily a `john-carmack` task because the hard part is runtime cost visibility and measurement, not task framing.

## John Carmack

Use `john-carmack` when you want direct implementation, low abstraction overhead, and measurement-first engineering choices.

Suitable example:

"Use `john-carmack`. Keep the solution direct, minimize abstraction overhead, and measure hot-path assumptions instead of guessing."

Why it fits: the core risk is hidden runtime cost and unnecessary indirection.

Misuse example:

"Use `john-carmack` to figure out what the user probably meant by this vague refactor request, narrow the scope, and only then decide what code to change."

Why this is a misuse: this is primarily an `andrej-karpathy` task because the hard part is framing the task correctly before implementation.

## Donald Knuth

Use `donald-knuth` when you want precise reasoning, explicit invariants, and correctness that can be explained clearly.

Suitable example:

"Use `donald-knuth`. State the invariants of this parser before changing it, keep the logic easy to verify, and validate correctness before discussing optimization."

Why it fits: the hard part is preserving correctness and making the reasoning explicit.

Misuse example:

"Use `donald-knuth` to decide whether this duplicated controller logic should stay duplicated for another few iterations or be abstracted now."

Why this is a misuse: this is primarily a `sandi-metz` task because the key question is abstraction timing under change.

## Rich Hickey

Use `rich-hickey` when you want to de-complect concerns and reduce conceptual tangling.

Suitable example:

"Use `rich-hickey`. Separate value representation, state transitions, and policy logic in this workflow so the core model is conceptually simpler."

Why it fits: the main problem is intertwined responsibilities rather than interface width or duplication.

Misuse example:

"Use `rich-hickey` to decide whether these three slightly different serializers should remain duplicated until their common shape stabilizes."

Why this is a misuse: this is primarily a `sandi-metz` task because the question is whether an abstraction has been earned yet.

## John Ousterhout

Use `john-ousterhout` when you want to reduce caller-visible complexity by making modules deeper and interfaces narrower.

Suitable example:

"Use `john-ousterhout`. Rework this package so callers stop managing its internal bookkeeping, move complexity behind the boundary, and keep comments for non-obvious design facts only."

Why it fits: the dominant problem is that too much knowledge is leaking through the interface.

Misuse example:

"Use `john-ousterhout` to clean up this command-line tool by stripping options, regularizing flags, and making the data flow easier to see."

Why this is a misuse: this is primarily a `rob-pike` task because the problem is surface regularity and tool sharpness, not module depth.

## Kent Beck

Use `kent-beck` when you want tiny safe steps, immediate feedback, and a reversible path.

Suitable example:

"Use `kent-beck`. Take tiny safe steps, add the smallest useful validation, and keep the change reversible."

Why it fits: the dominant risk is making one large fragile change instead of progressing with feedback.

Misuse example:

"Use `kent-beck` to redesign this module boundary from scratch so callers no longer need to know anything about its internals."

Why this is a misuse: this is primarily a `john-ousterhout` task because the question is about depth of interface and complexity ownership, not just safe sequencing.

## Rob Pike

Use `rob-pike` when you want obvious flow, regular structure, and low ceremony around a simple job.

Suitable example:

"Use `rob-pike`. Simplify this CLI so the main path is obvious, remove options that do not serve the core job, and regularize the flag behavior."

Why it fits: the primary issue is surface clutter and too many concepts around a simple tool.

Misuse example:

"Use `rob-pike` to redesign this library so callers no longer need to understand cache invalidation, retry state, and batching internals."

Why this is a misuse: this is primarily a `john-ousterhout` task because the goal is to hide complexity behind a deeper module boundary.

## Sandi Metz

Use `sandi-metz` when you want to delay abstraction until the code tells the truth about what is actually shared.

Suitable example:

"Use `sandi-metz`. Check whether this shared helper is now lying, keep the current cases separate if their shape is still moving, and prefer truthful duplication over a brittle abstraction."

Why it fits: the key risk is locking in the wrong abstraction too early.

Misuse example:

"Use `sandi-metz` to separate value semantics, effectful edges, and policy concerns that are currently tangled in the same object graph."

Why this is a misuse: this is primarily a `rich-hickey` task because the real issue is conceptual de-complecting.

## Charity Majors

Use `charity-majors` when you want production-shaped feedback loops, observability, and rollout realism to drive the work.

Suitable example:

"Use `charity-majors`. Design this change around the runtime signals that will prove it works, improve observability where needed, and treat rollout safety as part of the implementation."

Why it fits: the real leverage point is better feedback from the running system.

Misuse example:

"Use `charity-majors` to decide the cleanest invariant-preserving rewrite of this algorithm and explain the proof of correctness."

Why this is a misuse: this is primarily a `donald-knuth` task because the problem is rigorous reasoning and explicit invariants.

## Jose Valim

Use `jose-valim` when you want explicit boundaries, composable parts, and tooling that stays aligned with the runtime model.

Suitable example:

"Use `jose-valim`. Make the capability boundaries explicit, keep the runtime model visible, and improve the tooling around this workflow without introducing hidden magic."

Why it fits: the problem sits at the boundary between system design and developer ergonomics.

Misuse example:

"Use `jose-valim` to simplify this Unix-style tool by removing knobs, flattening the command surface, and making the main data flow obvious."

Why this is a misuse: this is primarily a `rob-pike` task because the main goal is simpler surface design, not runtime-aligned tooling or ecosystem evolution.
