# Repository Guidelines

## Project Structure & Module Organization

This repository is a collection of technical notes and setup guides. Start at [agent/README.md](agent/README.md) for coding-agent onboarding. Tool-specific guides live in `agent/claude/`, `agent/codex/`, `agent/pi/`, and `agent/tool/`. The `Csharp/`, `Go/`, and `Java/` directories cover monolith and distributed architecture choices. `winc/` and `zed/` contain Windows setup guides, with a sample terminal keymap in `zed/keymap.json`. Place new notes with related material and update the nearest README or index when one exists.

## Local Review

Edit the Markdown directly. This repository has no build step, automated test suite, or coverage target.

- Run `git diff --check` to catch whitespace errors in tracked edits and `git diff` to review them. Use `git status --short` to spot new files that the diff omits.
- Preview changed Markdown and follow new or edited relative links. Check command examples in the shell named by the guide. Exercise configuration changes in the relevant tool when practical, and note any checks you could not run.

## Style & Naming

Preserve the language of existing guides, which are primarily in Chinese. Use one top-level title, descriptive subheadings, and filenames that match the topic and neighboring guides. Label fenced examples with the language or shell, such as `powershell`, `bash`, or `toml`. Use PowerShell syntax for Windows examples and mark placeholders clearly.

## Commits & Pull Requests

Keep commits focused and use short imperative subjects such as `Add Winc Windows setup guide`. Topic prefixes also appear in the history, for example `PowerShell guide: ...`. In pull requests, summarize the change and its purpose, list the checks you ran, and link a related issue when applicable. Include screenshots when they help reviewers assess a visual change.

## Agent Policies & Local Files

Consult the applicable policies under `.agents/spec/`. Keep temporary artifacts in `ai_tmp/<topic>/`. Keep credentials, unredacted logs, and machine-specific settings out of commits. Use placeholders in shared examples.
