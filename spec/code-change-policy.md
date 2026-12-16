# Code Change Policy for Coding Agents

## Classify the Change

- Treat a feature as existing if it is merged into `master` or already has production behavior or data. Treat unmerged, unreleased work as new.
- Cite the branch state, `git log master -- <path>`, or observed production behavior. Apply the existing-feature rules to any existing part of a mixed change.

## All Changes

- Reuse existing features and component code first. Pick the first sufficient option: reuse repository code or conventions, use the standard library or platform, use an installed dependency, then write the smallest readable implementation. Use a one-liner only if it is immediately clear. Avoid new dependencies for small changes.
- Keep native value types and follow existing layers and interfaces. Prefer deletion when possible.
- Deliver the smallest version that performs the core action. Skip unrequested features, speculative abstractions, wrappers, conversions, options, configuration, extension points, and boilerplate. Keep cleanup adjacent to the edit.
- Preserve trust-boundary validation, data-loss protections, security, accessibility, hardware calibration, and explicit requirements.
- Use one-line comments for rationale the code cannot express. Document a known shortcut as `shortcut: <limitation>, <when to revisit>`.
- Add a small test or assertion-based check for new nontrivial logic, including branching, loops, parsing, money handling, or security, and for new scripts or apps. Trivial changes need no new checks.

## Existing Features

- Read the affected code before setting scope. Identify required changes to callers, tests, fixtures, configuration, and exports. Check for broken callers, data loss, and unintended exposure.
- Choose the smallest complete diff and favor correct edge-case behavior among equally sized options. Find all callers before fixing a bug and fix the root cause in shared code. Preserve validation and error handling when moving or consolidating code.
- Limit backend logic, schema changes, UI, and state updates to the required paths. Leave unrelated modules, global styles, and shared component conventions alone.
- Prefer additive, backward-compatible changes to API fields, request and response shapes, statuses, and database fields. Update only affected consumers. Explain breaking changes or broad refactors and wait for approval.

## New Features

- Unmerged, unreleased features may be rewritten in full within the task: delete code, rename fields, and replace provisional contracts. Redesign the API, data model, business flow, and UI together when it helps, without a separate approval.
- Update callers, tests, and docs, and remove superseded code. Accept a larger diff when it buys a clearer, more maintainable design, but still verify key workflows and do not add extension points beyond the requirement.
