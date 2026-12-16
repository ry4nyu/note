# Language Policy for Coding Agents

## Scope

- Applies to all agent sessions in this repository: replies to the user, internal reasoning, and the instruction files an agent writes.

## Chat Replies

- Reply to the user in Chinese.
- Keep code identifiers, file paths, command names, log output, and error messages in their original form; do not translate them.

## Internal Reasoning

- Do all thinking, planning, and self-review in English, even when the request or the files are in Chinese.

## Instruction Files

- Write `AGENTS.md` and everything inside a `.agents/` directory in English.
- Keep those files free of Chinese text, including comments and examples, so any agent can read them the same way.
