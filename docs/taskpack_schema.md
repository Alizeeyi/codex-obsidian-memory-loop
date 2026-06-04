# TaskPack Schema

TaskPacks make Codex runs safer, shorter, and more repeatable.

Use this schema for every TaskPack.

## Purpose

What this TaskPack solves.

## When To Use

When Codex should choose this TaskPack.

## Default Read Files

The smallest useful set of files.

Prefer:

- operating context index
- current TaskPack
- relevant pattern files
- necessary project files

Avoid full-vault scans.

## Context Budget

Explicitly limit context.

Example:

```text
Read no more than 3-5 files by default.
Ask before reading a whole folder.
Do not read raw media archives.
```

## Allowed Writes

Which files or file types Codex may create or update.

## Forbidden Actions

What Codex must not do.

Examples:

- do not scrape platforms
- do not automate login
- do not download media
- do not include private data
- do not create adjacent outputs

## Required Checks

Checks that must happen before output.

Examples:

- privacy risk
- copying risk
- platform terms risk
- copyright risk
- claim support
- context budget

## Output Format

The expected response shape.

## Stop Rule

When Codex must stop.

This prevents one task from expanding into a whole project.

## Error Correction Rule

How to record and reuse fixes when something goes wrong.

## Minimal Template

```md
# TaskPack: Name

## Purpose

## When To Use

## Default Read Files

## Context Budget

## Allowed Writes

## Forbidden Actions

## Required Checks

## Output Format

## Stop Rule

## Error Correction Rule
```

