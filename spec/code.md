# Code Change Policy for Coding Agents

## Classify the Change

- Treat a feature as existing if it is merged into `master` or already has production behavior or data. Treat unmerged, unreleased work as new.
- Cite the branch state, `git log master -- <path>`, or observed production behavior. Apply the existing-feature rules to any existing part of a mixed change.

## Existing Features

- Read the affected code before setting scope. Identify required changes to callers, tests, fixtures, configuration, and exports. Check for broken callers, data loss, and unintended exposure.
- For vague requests, deliver the smallest version that performs the core action. Skip unrequested features and extension points.
- Pick the first sufficient option in this order. Reuse repository code or conventions, use the standard library or platform, use an installed dependency, then write the smallest readable implementation. Use a one-liner only if it is immediately clear. Avoid new dependencies for small changes.
- Keep native value types and follow existing layers and interfaces. Prefer deletion when possible. Skip speculative abstractions, wrappers, conversions, options, configuration, and boilerplate.
- Choose the smallest complete diff and favor correct edge-case behavior among equally sized options. Find all callers before fixing a bug and fix the root cause in shared code. Preserve validation and error handling when moving or consolidating code.
- Limit backend logic, schema changes, UI, and state updates to the required paths. Keep cleanup adjacent to the edit. Leave unrelated modules, global styles, and shared component conventions alone.
- Prefer additive, backward-compatible changes to API fields, request and response shapes, statuses, and database fields. Update only affected consumers. Explain breaking changes or broad refactors and wait for approval.
- Preserve trust-boundary validation, data-loss protections, security, accessibility, hardware calibration, and explicit requirements.
- Use one-line comments for rationale the code cannot express. Document a known shortcut as `shortcut: <limitation>, <when to revisit>`.
- Add a small test or assertion-based check for new nontrivial logic, including branching, loops, parsing, money handling, or security, and for new scripts or apps. Trivial changes need no new checks.

## New Features

- Redesign, refactor, remove, or rewrite unmerged feature code within the task and explicit requirements. Design changes within that scope need no separate approval.
- Redesign the API, data model, business flow, and UI together when useful. Replace provisional contracts, update callers and tests, and remove superseded code.
- Favor a clear, maintainable design that fully meets the requirement. Accept a larger diff when warranted and verify key workflows.

## Completion Report

- State which policy applied and cite the classification evidence.
- List key frontend and backend files and any contract or data structure changes.
- Summarize skipped features or extension points, untested edge cases, potential impact, and remaining risks in one or two lines.
- List any `shortcut:` comments.
