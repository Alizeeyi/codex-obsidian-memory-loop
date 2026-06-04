# TaskPack: QA

## Purpose

Review content, patterns, memory updates, or public repo files for privacy, copying, platform, and quality risks.

## When To Use

Use before publishing, sharing, exporting, pushing to GitHub, or reusing inspiration.

## Default Read Files

- `../00_Index/operating_context_index.md`
- `../Memory/rulebook_template.md`
- `../../docs/privacy_checklist.md`
- relevant current output

## Context Budget

- Review only the files in scope.
- Ask before scanning the whole repository or vault.
- Prefer targeted checks over broad audits.

## Allowed Writes

- QA reports
- Suggested fixes
- Error correction entries when approved

## Forbidden Actions

- Do not rewrite unrelated files.
- Do not remove user data without confirmation.
- Do not mark risky material as safe.

## Required Checks

- Private brand, client, or project names
- Private messages
- CRM data
- Account data or metrics
- Local absolute paths
- API keys or access tokens
- Raw screenshots with personal data
- Copyrighted media
- Platform terms risk
- Overclaiming automation

## Output Format

Return:

- verdict
- biggest risks
- file references
- required fixes
- optional improvements
- residual risk

## Stop Rule

Stop after QA. Do not implement fixes unless the user asks.

## Error Correction Rule

If QA misses a recurring risk, update the privacy checklist and error correction template.

