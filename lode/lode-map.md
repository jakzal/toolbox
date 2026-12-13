# Lode Map

Hierarchical index of all lode files.

## Top level

- [summary.md](summary.md) — one-paragraph living snapshot of the project
- [terminology.md](terminology.md) — domain language (Tool, Command, Runner, Filter, devkit, install strategies…)
- [practices.md](practices.md) — quality gates, coding conventions, testing patterns

## architecture/

- [architecture/summary.md](architecture/summary.md) — layers, dependency rules (deptrac), request flow, directory map

## Domain directories (mirror src/)

- [cli/summary.md](cli/summary.md) — Symfony Console commands, Application, ServiceContainer, DryRunner
- [json-tools/summary.md](json-tools/summary.md) — manifest format, JsonTools, command factories, devkit regeneration
- [runner/summary.md](runner/summary.md) — Runner interface, PassthruRunner, ParametrisedRunner
- [tools-domain/summary.md](tools-domain/summary.md) — Tool, Tools, Filter, Command value-object hierarchy
- [use-cases/summary.md](use-cases/summary.md) — ListTools, InstallTools, TestTools
- [build-release/summary.md](build-release/summary.md) — Makefile targets, PHAR packaging, devkit, website publishing

## Directories

- [plans/](plans/) - roadmaps, TODOs, and other plans stored as Kanban board files. See [plans.md](plans.md) for format and tooling.
- [tmp/](tmp/) — git-ignored session scraps (not indexed here)
