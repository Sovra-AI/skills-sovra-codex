---
name: use-codex-in-code
description: Use when someone asks how to make Codex do the coding in a Sovra project, how to switch between Codex and Sovra's own helper, what changes when Codex codes, how to change its model, or whether Undo, permissions and memory still work with it.
metadata:
  sovra-title: Code with Codex
  sovra-example: How do I get Codex to do the coding in my project?
---

# Code with Codex in Sovra

Explain this in the person's own terms; it is a short answer, not a lesson. Nothing
here needs a command.

## Choosing it

1. Open **Code** and a project.
2. Press **More**.
3. Under **Who does the coding**, choose **Codex**. Choose **Sovra** there to go
   back. The choice is kept with the project, so different projects can use different
   helpers.

It can only be changed between requests, not while the helper is working. If the list
says "not set up yet" beside Codex, use the `set-up-codex` skill.

## What stays the same

- Every step, change and plan shows in the conversation, with the files beside it.
- **Ask first**, **Edits allowed**, **Plan only** and **Auto**, beside the message box,
  decide what may happen without asking. Codex is told to ask before each change
  and Sovra's rules answer for the person, so the same cards appear.
- **Stop** stops it. **Undo** puts the files back as the request found them.
- It can search what Sovra remembers about the person and their work; that shows as a
  **Search memory** step.
- The language chosen for new code, and the board the project is for, are told to it.

## What is different

- Codex brings its own model. Its choices appear under **More** after the first
  request, in OpenAI's words, where Sovra's **Model** was.
- It follows `AGENTS.md` files and the settings in `~/.codex/config.toml`.
- Goals (`/goal`) and summarising the conversation need Sovra's own helper.
- Changing to Codex part-way tells it what was said so far. Going back to
  Sovra's own helper carries on from where that helper left off, so say what changed
  in between if it matters.
- What it costs is between the person and OpenAI: their plan's limits or their
  key's charges, not anything set in Sovra's **Models**.
