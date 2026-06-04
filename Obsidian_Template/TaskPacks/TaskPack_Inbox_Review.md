# TaskPack: Inbox Review

## Purpose

Turn messy user-captured inbox items into classified inspiration, reusable patterns, and memory updates.

## When To Use

Use when the user asks Codex to review recent inbox items, organize inspiration, extract patterns, or prepare memory updates.

## Default Read Files

- `../00_Index/operating_context_index.md`
- `../00_Index/source_index.md`
- `../00_Index/pattern_index.md`
- `../Patterns/inspiration_patterns.md`
- recent files in `../Inbox/`

## Context Budget

- Read the operating index first.
- Read no more than 5 inbox items by default.
- Ask before scanning a whole folder or raw media archive.

## Allowed Writes

- Update safe summaries in `../00_Index/source_index.md`.
- Update relevant pattern files in `../Patterns/`.
- Create or update sanitized notes in `../Inspiration/`.

## Forbidden Actions

- Do not scrape platforms.
- Do not automate platform login.
- Do not download media.
- Do not move or delete raw user files unless explicitly approved.
- Do not copy private or copyrighted material into public examples.

## Required Checks

- Privacy risk
- Copyright risk
- Platform terms risk
- Copying risk
- Adaptation value
- Project fit

## Output Format

Return:

1. items reviewed
2. classifications
3. extracted patterns
4. risks found
5. files updated
6. recommended next action

## Stop Rule

Stop after classification and pattern extraction. Do not create content, covers, videos, or campaigns unless separately requested.

## Error Correction Rule

If an inbox item is misclassified or a privacy risk is missed, add a note to the error correction template and update the required checks.

