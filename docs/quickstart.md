# Quickstart

This guide helps you try the workflow in about 10 minutes.

## 1. Copy The Template

Copy `Obsidian_Template/` into your Obsidian vault.

Rename it if you want, for example:

```text
Creator_Memory_Loop/
```

Do not copy private client data, raw media archives, or old messy vaults into this template on day one.

## 2. Read The Operating Index

Open:

```text
00_Index/operating_context_index.md
```

Fill in:

- project name
- current goal
- current phase
- current priorities
- current constraints

Keep it short. This is the file Codex can read at the start of a task.

## 3. Capture One Inbox Item

Add one safe note to `Inbox/`.

Use:

- `idea_capture_template.md`
- `screenshot_note_template.md`
- `link_note_template.md`

For public examples, describe screenshots instead of attaching raw private images.

## 4. Ask Codex To Review The Inbox

Use a prompt like:

```text
Please review my Obsidian inbox using TaskPack_Inbox_Review.

Read only:
- 00_Index/operating_context_index.md
- TaskPacks/TaskPack_Inbox_Review.md
- Patterns/inspiration_patterns.md
- the newest 3 inbox notes

Classify them, extract reusable patterns, update safe summaries, and stop.
Do not create content yet.
Do not scan the whole vault.
```

## 5. Use A Pattern In A Task

After Codex extracts a pattern, use a task-specific prompt:

```text
Please create a content brief using TaskPack_Content.

Read only:
- 00_Index/operating_context_index.md
- TaskPacks/TaskPack_Content.md
- Patterns/content_patterns.md
- Memory/project_memory_template.md

Create one brief and stop.
```

## 6. Keep The Loop Small

The goal is not to build a giant archive.

The goal is to keep enough memory for Codex to work without reading long chat history or your entire vault.

