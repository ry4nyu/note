# Scratch Output Policy for Coding Agents

## Where to Write

- Write every throwaway artifact an agent produces to `ai_tmp/` in the repository root: temporary scripts, probe and debug code, generated deliverables (reports, exports, screenshots, diagrams), SQL snippets, and captured command output.
- Never drop these files in the repository root, in a module directory, or next to source files. They are git-ignored scratch data and must not pollute tracked paths.

## Naming

- Group each task in its own subdirectory: `ai_tmp/<topic>/`. Create a new topic directory instead of reusing one from an unrelated task.
- Use descriptive file names with the proper extension (`.ps1`, `.py`, `.sql`, `.md`, `.json`, ...) so the artifact can be re-run or opened directly.

## Handling

- Assume `ai_tmp/` is not committed. To keep a finding, move the content into a tracked doc under the right topic directory and link it there.
- Delete task directories once they are no longer needed; do not let scratch files accumulate.
- Never place credentials, tokens, or unredacted logs in `ai_tmp/`.
