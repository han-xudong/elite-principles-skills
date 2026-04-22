# Hybrid Persona Examples

Use a hybrid only when one persona would predictably miss a second important tradeoff.

Rule of thumb: if a single dominant risk exists, do not use a pair.

## When Hybrids Make Sense

- One persona gives the operating bias you want, but a second is needed as a limiter.
- The task spans two distinct failure modes, not one fuzzy preference.
- You can explain what each persona contributes in one sentence.

## When Hybrids Are a Mistake

- You are combining personas only to sound smarter or more authoritative.
- One persona already clearly dominates the task.
- The pair does not create a sharper operating mode than either persona alone.

## Karpathy + Carmack

Use this pair when the task needs both ambiguity control and very direct execution.

Suitable example:

"Use `andrej-karpathy` plus `john-carmack`. Clarify the problem first, then implement the most direct low-overhead solution."

Why it fits: one half controls task framing and scope, while the other prevents the implementation from drifting into unnecessary abstraction.

Misuse example:

"Use `andrej-karpathy` plus `john-carmack` to decide whether this duplicated business rule should stay separate for two more product cases before we abstract it."

Why this is a misuse: this is primarily a `sandi-metz` question about abstraction timing, not a two-risk task.

## Beck + Ousterhout

Use this pair when you want small safe steps without sacrificing module quality.

Suitable example:

"Use `kent-beck` plus `john-ousterhout`. Change the code in small safe steps, but keep module boundaries deep and clean."

Why it fits: Beck controls sequencing and feedback, while Ousterhout protects boundary depth and caller simplicity.

Misuse example:

"Use `kent-beck` plus `john-ousterhout` to simplify this small CLI by removing extra flags and making the output pipeline easier to follow."

Why this is a misuse: this is primarily a `rob-pike` task because the problem is tool-surface regularity, not a dual problem of sequencing plus module depth.

## Hickey + Metz

Use this pair when the task is abstraction-heavy and the code risks becoming either tangled or prematurely generalized.

Suitable example:

"Use `rich-hickey` plus `sandi-metz`. Prefer simple data flow, avoid premature abstraction, and do not keep the wrong abstraction alive."

Why it fits: Hickey separates intertwined concepts, while Metz prevents the cleanup from collapsing too early into a brittle abstraction.

Misuse example:

"Use `rich-hickey` plus `sandi-metz` to improve observability, deploy safety, and production feedback for this rollout."

Why this is a misuse: this is primarily a `charity-majors` task because the dominant concern is runtime learning and operational safety, not abstraction structure.
