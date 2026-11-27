# Context Manifest Example

Use this structure only when a focused handoff to another agent is useful.

## Project
- Root: `<repository-root>`
- Languages/toolchains: `<detected from manifests and configuration>`

## Task scope
- Goal: `<task summary>`
- Subsystem: `<affected area>`

## Selected files
| Path | Reason | Relationships |
|---|---|---|
| `path/to/source` | Implements the affected behavior | Called by `path/to/caller` |
| `path/to/test` | Covers the behavior being changed | Exercises the source above |

## Verification
- Commands: `<only commands verified from project files>`

## Excluded areas
- `<path or category>` — `<why it is not relevant>`

## Gaps and assumptions
- `<known missing context or unresolved assumption>`

## Sensitive data
- Secret values, credentials, session data, and unrelated personal information were excluded or redacted.
