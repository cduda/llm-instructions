# LLM Instruction Baseline

This repository provides shared guidance for LLM-assisted development. `AGENTS.md` explains how to apply it: use the shared standards when relevant, and treat the target repository's own manifests, configuration, and conventions as authoritative.

## Shared instructions

The files in `instructions/` cover:

- General development practices, including design, security, and verification.
- Node.js runtime, CLI, dependency, and resource-handling guidance.
- TypeScript implementation and type-safety practices.
- Documentation and API-comment practices.
- Jest-specific testing guidance for repositories that use Jest.

## Repository-specific instructions

Use `instructions/repository/` for guidance that applies only to a particular repository, such as domain behavior, architecture, APIs, deployment, or project-specific tools. Keep each file focused, and add a matching entry to the repository-specific section of `AGENTS.md` so readers know when it applies. Do not put project assumptions in the shared instruction files.

When using this baseline in another repository, tailor or replace any inherited repository-specific guidance to match that repository. Follow its existing file patterns and conventions.
