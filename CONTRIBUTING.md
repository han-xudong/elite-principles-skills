# Contributing

This repository accepts new personas only when they clear a high evidence bar.

## Acceptance Criteria

A new persona must have all of the following:

1. A recognizable public body of technical work.
2. At least two primary sources authored or delivered by the person.
3. A distinct engineering philosophy that changes agent behavior in practice.
4. Enough material to derive concrete principles, constraints, and execution defaults.

## Rejected Additions

Do not add:

- Unsourced quote collections.
- Meme personas.
- Generic "thought leaders" without actionable engineering material.
- People whose public material is too thin to support a differentiated skill.

## Required Skill Structure

Every persona `SKILL.md` must include:

- A directory name in the form `<persona>`
- YAML frontmatter with `name`, `description`, and `license`
- A `name` value that matches the directory slug
- Opening thesis
- `When to Use`
- `Avoid When`
- `Core Principles`
- `Behavioral Constraints`
- `Default Execution Mode`
- `Tradeoff Bias`
- `Source Basis`

## Source Rules

Primary sources should be one of:

- Books
- Essays
- Official blog posts
- Talks
- Lecture transcripts
- Design notes
- Interview transcripts with substantive technical content

If a claim cannot be tied to one of those, cut it.

## Review Checklist

Before submitting:

1. Verify that the persona has at least two primary sources in `docs/personas.md`.
2. Verify that the skill differs materially from existing personas.
3. Verify that any direct quotation is exact and attributable.
4. Verify that the file does not drift into biography or fandom.
5. Verify that the slug, directory name, and frontmatter `name` all match.
