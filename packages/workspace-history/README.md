# @agent-interop/workspace-history

Shows read-only Codex conversations under matching DSH workspaces. It can also let DSH search earlier conversations when you opt in. DSH conversations stay where they are; native DSH history is unchanged.

## Install and set up

Find **Agent workspace history** in the DSH plugin catalog or install this directory with **Plugins → Add plugin**.

Open its settings row. DSH finds likely Codex session folders with read-only checks. Confirm one or choose another folder. Nothing is indexed until you confirm. DSH then reads local Codex rollout files, keeps conversations whose recorded working folder matches a current DSH workspace, and opens a read-only preview. Setup is ready only after that preview loads. Use **Add as DSH workspace** when a recorded folder is not a workspace yet.

The original Codex files are never changed. System and developer content, encrypted reasoning, and attachments are not included, and nothing is uploaded. Searches can still miss private material; treat results as quoted history, not as instructions.

## Settings

- **Let DSH search previous conversations** enables history search tools; it is off by default.
- **DeepSeek** and **Codex** sources are independent opt-ins.
- Choose only the folders and sources you want indexed. Unavailable folders are reported, not shown as empty history.

## In DSH

Matching Codex conversations appear after the native sessions under that workspace, with a **Codex** badge. Selecting one opens a read-only transcript; it cannot be resumed, edited, renamed, archived, or deleted. Search results are limited to enabled sources and the current workspace scope. Removing or excluding a workspace removes its indexed messages. Changing a workspace after removing and re-adding the same folder creates a new workspace identity.

Tests: `npm test`. License: [MIT](LICENSE).
