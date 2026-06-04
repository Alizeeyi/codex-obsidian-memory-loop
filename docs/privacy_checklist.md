# Privacy Checklist

Use this before sharing, exporting, pushing to GitHub, or asking Codex to process a folder.

## Private Data

Check that files do not contain:

- private brand, client, or project names
- private messages
- CRM data
- customer records
- student, tutor, or team member information
- account data
- real business metrics
- unpublished strategy
- private Obsidian vault content

## Local And Secret Data

Check that files do not contain:

- local absolute paths
- `.env` files
- API keys
- access tokens
- login details
- private automation scripts
- unaudited skills

## Media And Platform Risk

Check that files do not contain:

- raw screenshots with personal data
- private recordings
- copyrighted media copied without permission
- downloaded platform videos
- platform content obtained through scraping
- content that violates platform terms

Respect platform terms, copyright, creator rights, and privacy.

This template is for user-captured notes and safe summaries, not unauthorized scraping or media reuse.

## Public Repo Rules

Use only:

- Mock Brand
- Mock Project
- Mock Screenshot Description
- Mock Content Example
- Mock TaskPack Run

Do not include real private materials even if they seem harmless.

## Final Review Prompt

Use this prompt before publishing:

```text
Please QA this repository for privacy before publishing.

Check for:
- private brand/client/project names
- private messages
- CRM data
- account metrics
- local absolute paths
- API keys or tokens
- raw screenshots or recordings
- copyrighted media
- platform scraping or login automation claims

Return a file-by-file risk report and stop.
```

