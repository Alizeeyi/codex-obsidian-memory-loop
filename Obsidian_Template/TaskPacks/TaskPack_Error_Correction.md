# TaskPack: Error Correction

## Purpose

Turn mistakes, user corrections, and repeated workflow failures into durable memory.

## When To Use

Use when Codex made an error, repeated a mistake, overread context, missed a privacy risk, copied too closely, or used the wrong workflow.

## Default Read Files

- `../00_Index/operating_context_index.md`
- `../Memory/rulebook_template.md`
- `../Templates/error_correction_template.md`
- the file or output where the error happened

## Context Budget

- Read only the error source and the relevant rule or TaskPack.
- Ask before reading broad history.

## Allowed Writes

- Error correction entries
- Rulebook updates
- TaskPack updates
- Pattern updates
- Decision log entries

## Forbidden Actions

- Do not hide the error.
- Do not make unrelated refactors.
- Do not update skills or automation without a separate approved task.

## Required Checks

- What was the bad behavior?
- What should have happened?
- Was the root cause missing context, unclear rules, wrong assumptions, or tool limitation?
- Which reusable rule should change?
- How should the next run verify the fix?

## Output Format

Return:

- error summary
- root cause
- corrected behavior
- files to update
- verification step
- residual risk

## Stop Rule

Stop after recording the correction and updating the agreed rule files. Do not continue the original task unless the user asks.

## Error Correction Rule

This TaskPack is itself the error correction rule. If it is insufficient, update this file and the rulebook.

