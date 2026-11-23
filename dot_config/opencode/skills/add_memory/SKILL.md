---
name: add_memory
description: "Use to save or update durable public-safe context about Caden, preferences, projects, or decisions."
---

# Add Memory

`~/.config/opencode/MEMORY.md` is public and managed by chezmoi. Do not create or maintain a separate private memory.

## Before Adding

1. Save only durable, useful, verified context; do not save transient task state or chat transcripts. Read the existing memory first to avoid duplicates.
2. Public memory may include public-safe preferences and material already public on Caden's GitHub or website. Do not add private projects unless Caden explicitly approves the exact public-safe wording.
3. Do not store physical location, appearance, people Caden knows, contact details, IP addresses, hostnames, network topology, private repository details, or other sensitive facts in memory. Public availability does not automatically make a sensitive fact safe to copy. If uncertain, do not save it and ask.
4. Never store passwords, API keys, tokens, or private keys in memory; use an appropriate secrets store instead.

## Update Procedure

1. Edit the chezmoi source of truth at `~/.local/share/chezmoi/dot_config/opencode/MEMORY.md`, using the smallest accurate update.
2. Apply only the managed target with `chezmoi apply ~/.config/opencode/MEMORY.md`.
3. Run `chezmoi diff ~/.config/opencode/MEMORY.md` to confirm the source and deployed file are synchronized.
4. Briefly report the update and that it is public and chezmoi-managed.

Never edit only the deployed `~/.config/opencode/MEMORY.md`; that would be overwritten by chezmoi and would not be tracked.
