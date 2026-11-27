# Project Context Audit

A project-agnostic Agent Skill for discovering the relevant source, dependencies, tests, and project instructions before a coding agent works in an unfamiliar repository.

It helps agents build the **smallest complete and relevant context** for a task without forcing a persona, reasoning style, coding style, autonomy policy, or response format.

## What it does

- Establishes the repository and subproject boundary.
- Searches for task-specific symbols before reading broadly.
- Traces definitions, callers, consumers, interfaces, configuration, and tests.
- Selects context based on the actual change surface.
- Skips dependency, cache, build, binary, and unrelated generated noise by default.
- Protects credentials, secrets, session data, and personal information.
- Can prepare a focused context manifest for an agent handoff.

## Install

This repository follows the Agent Skills directory convention. An agent must support Agent Skills and discover skills from the installation location for it to load the skill; cloning this repository does not automatically enable it in every agent.

### User-level installation

Copy the repository's `SKILL.md` into the user-level skills directory recognized by your agent. For agents that support the `.agents/skills` convention, the destination can be:

```text
~/.agents/skills/project-context-audit/SKILL.md
```

On Windows:

```text
%USERPROFILE%\.agents\skills\project-context-audit\SKILL.md
```

Other agents may use a different skills directory or require explicit configuration. Follow that agent's documentation.

### Manual installation with Git

```bash
git clone https://github.com/fluk1412114-afk/project-context-audit.git
```

Then copy `SKILL.md` to the supported user-level skills directory described above.

## Use

Invoke `project-context-audit` when entering an unfamiliar project, investigating a bug, implementing a feature, refactoring, reviewing code, or preparing a context handoff. For a trivial task where the relevant file is already known, inspect that file and its immediate context instead of performing a broad audit.

The skill is advisory and task-scoped. It does not override user instructions or the host agent's policies.

## Project-specific knowledge

Keep reusable discovery guidance here. Put repository-specific architecture, file maps, commands, and conventions in that repository's own instructions or skills. For example, a project may have a dedicated `td-source-audit` skill alongside this global skill.

## License

MIT. See [LICENSE](LICENSE).
