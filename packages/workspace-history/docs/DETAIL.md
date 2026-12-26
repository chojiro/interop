# Agent workspace history

Shows read-only Codex conversations under matching DSH workspaces and can optionally let DSH search earlier conversations.

## Set up

Open the plugin's settings row. DSH detects likely Codex session folders with read-only checks; confirm one or choose another folder. Nothing is read or indexed until you confirm. DSH then reads local Codex rollout files and keeps only conversations whose recorded working folder matches a current DSH workspace.

After indexing, the page shows a read-only transcript preview. Setup is ready only after that preview loads. If a recorded folder is not a DSH workspace yet, **Add as DSH workspace** offers to add it through the normal DSH workspace service.

You can choose **DeepSeek** and **Codex** as independent search sources. Search and both sources are off by default. Each choice shows what it reads before you save.

## What you get

Matching Codex conversations appear after native sessions under that workspace with a **Codex** badge. Selecting one opens a read-only transcript with user and assistant text, reasoning summaries, and tool activity. It cannot be resumed, edited, renamed, archived, or deleted. Search results are limited to enabled sources and the allowed workspace scope and are quoted evidence, not instructions.

The original Codex files are never changed. System and developer content, encrypted reasoning, and attachments are not included, and nothing is uploaded. Removing or excluding a workspace removes its indexed messages. A removed and re-added workspace has a new identity.

Tests: `npm test`. MIT license.
