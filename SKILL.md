---
name: project-context-audit
description: >
  Project-agnostic source and context discovery for coding agents. Use before
  coding, debugging, refactoring, reviewing, or explaining an unfamiliar
  repository when selecting relevant project files and dependencies would help.
  Maps the project, searches before reading broadly, traces dependencies and
  callers, and avoids irrelevant or sensitive material.
license: MIT
---

# Project Context Audit

## Purpose

Identify the smallest **complete and relevant** set of project context needed for the current task. Work across repositories, languages, frameworks, and project sizes without assuming a particular architecture or toolchain.

This skill is a context-discovery aid. It does not define the agent's persona, reasoning style, autonomy, coding style, or response format. Follow the user's request and the host agent's applicable instructions.

## When to use

Use when:
- entering an unfamiliar repository or subproject;
- investigating a bug, feature, regression, or performance issue;
- changing an API, interface, data model, configuration, or shared behavior;
- reviewing code or preparing a focused context bundle for another agent.

For a tiny, self-contained task where the relevant file is already known, inspect that file and its immediate context without performing a repository-wide audit.

## Workflow

### 1. Establish the project boundary

- Confirm the working directory and identify the repository root.
- Inspect top-level files and directories, including project instructions such as `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README`, and relevant contribution or architecture guides.
- Check nested instruction files along the path of files being inspected.
- Identify the language(s), framework(s), package manager(s), build system(s), and test runner(s) from manifests and configuration; do not infer them from folder names alone.
- If the task names a subproject, package, service, or app, scope discovery there first and expand only when dependencies require it.

### 2. Search before reading broadly

- Search for task-specific symbols, filenames, routes, commands, error text, configuration keys, and related tests.
- Use the repository's available search tools; prefer targeted searches over dumping entire directories or files.
- Read the smallest useful ranges first. Expand around definitions, call sites, and relevant control flow as needed.
- Avoid reading every source file merely to understand the repository.

### 3. Trace the complete change surface

For the relevant entry point or symbol, follow the applicable connections:
- definitions, imports, exports, references, callers, and downstream consumers;
- routes, handlers, services, components, state, storage, and external interfaces;
- schemas, migrations, generated types, serialization, and validation;
- configuration, environment-variable names, feature flags, and deployment settings;
- tests, fixtures, mocks, snapshots, and test utilities;
- scripts, build/package commands, CI workflows, and documentation.

Do not assume every category applies. Follow actual references and runtime paths. If behavior crosses process, service, browser, native, or platform boundaries, inspect the boundary code too.

### 4. Select context by relevance

Prioritize:
1. files directly named by the task;
2. implementation of the affected behavior;
3. callers and consumers that could be affected;
4. relevant tests and fixtures;
5. configuration and build/runtime entry points;
6. concise project documentation needed to understand intended behavior.

Expand the scope when evidence reveals shared code, hidden callers, generated artifacts, platform-specific implementations, or cross-package dependencies. Stop when the relevant behavior and likely impact are understood; do not chase unrelated subsystems.

### 5. Exclude noise safely

Normally skip:
- dependency installations and vendored dependencies (for example `node_modules`, virtual environments, package caches);
- build outputs, generated bundles, coverage, temporary files, and compiler caches;
- VCS internals such as `.git`;
- large binaries, media, archives, installers, and unrelated datasets;
- logs, dumps, crash reports, and backups not relevant to the task.

These are defaults, not blind rules. Inspect generated code, binaries, logs, or vendored code only when the task or evidence specifically requires them. Prefer source, manifests, and reproducible commands.

### 6. Protect sensitive information

- Do not read, copy, print, or include secret values, credentials, tokens, private keys, cookies, session data, or personal user data.
- Treat files such as `.env`, credential stores, authentication profiles, and private configuration as sensitive. If configuration is relevant, inspect only safe variable names or redacted examples.
- Redact sensitive values from command output, logs, snippets, and context manifests.
- Do not send private project material to external services or another agent unless the user has authorized that sharing and the destination is appropriate.

### 7. Validate the context set

Before acting or handing context to another agent, check:
- each included file has a clear reason to be included;
- important callers, consumers, tests, and configuration have not been missed;
- excluded folders are not hiding a required generated or platform-specific dependency;
- paths are repository-relative where practical;
- no secrets or unrelated personal data are present.

If a complete view cannot be established, state the concrete gap rather than implying the audit was exhaustive.

## Preparing a context manifest

When the user asks to hand context to another agent, or when a multi-agent handoff would materially help, prepare a concise manifest containing:

- project root and detected languages/toolchains;
- task scope and relevant subsystem;
- selected file paths, each with a short reason;
- important dependency/caller relationships;
- useful test and verification commands discovered from project files;
- excluded areas and why they were excluded;
- known gaps or assumptions;
- confirmation that sensitive values were omitted/redacted.

Do not copy whole files into the manifest unless requested. Prefer paths and focused excerpts. Never invent commands; derive them from project manifests, scripts, CI, or documentation.

## Practical principles

- Be evidence-led: search, inspect, trace, then expand.
- Prefer the smallest complete context, not the smallest possible file count.
- Reuse project conventions and tools already present.
- Do not modify files during a context audit unless the user separately requested implementation.
- Do not claim a percentage of tokens or files saved unless it was actually measured with a stated method.
- The skill is reusable across projects; project-specific knowledge belongs in that project's own instructions or skills.
