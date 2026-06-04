# TaskPack Overview

TaskPacks define how Codex should work on a specific type of task.

Each TaskPack should tell Codex:

- what to read
- what it may write
- what it must not do
- what checks are required
- what output format to use
- when to stop

## Available TaskPacks

| TaskPack | Use For | Default Output |
| --- | --- | --- |
| `TaskPack_Inbox_Review.md` | Classify messy inbox items and extract patterns | Review summary and updated pattern notes |
| `TaskPack_Content.md` | Create or review content briefs | Content brief or draft |
| `TaskPack_Cover_Thumbnail.md` | Create cover or thumbnail briefs | Visual brief and prompt |
| `TaskPack_Video.md` | Plan short video ideas or review video references | Video brief or QA notes |
| `TaskPack_QA.md` | Check privacy, platform, copying, or quality risk | QA report |
| `TaskPack_Error_Correction.md` | Turn mistakes into reusable rules | Error correction entry |

## Default Context Budget

Unless the user asks for a broader review:

- read the operating context index
- read one TaskPack
- read one to three relevant pattern or memory files
- ask before reading a whole folder

