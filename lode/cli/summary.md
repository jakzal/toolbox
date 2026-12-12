# CLI Layer (src/Cli)

Entry points: `bin/toolbox.php` (main PHAR) and `bin/devkit.php` (devkit PHAR).

```mermaid
flowchart TD
    APP["Application (Symfony Console)"] --> LIST["ListCommand"]
    APP --> INST["InstallCommand"]
    APP --> TEST["TestCommand"]
    SC["ServiceContainer (PSR-11)"] --> APP
    SC --> LC["LazyRunner"]
    INST --> UC["UseCase\InstallTools"]
    TEST --> UC2["UseCase\TestTools"]
    LIST --> UC3["UseCase\ListTools"]
```

## Components

- **`Application`** (`src/Cli/Application.php`) — registers the three commands; version injected as `'dev'` and rewritten to `$TOOLBOX_VERSION` at packaging time (see `Makefile` `package` target sed).
- **`InstallCommand`** — options: `--target-dir` (default from `DefaultTargetDir`, a static helper), `--tag`, `--exclude-tag`, `--exclude`… Builds a `Tool\Filter` and delegates to `InstallTools`.
- **`TestCommand`** — runs each tool's `test` command (after installing) with the same filtering options; delegates to `TestTools`.
- **`ListCommand`** — prints available tools; delegates to `ListTools`.
- **`Cli\Runner\DryRunner`** — CLI-level runner that returns commands without executing (prints them); used to support dry behaviour in tests/CLI.
- **`ServiceContainer`** (`src/Cli/ServiceContainer.php`) — PSR-11 container (`psr/container`) wiring use cases with `JsonTools` and runners. `LazyRunner` + `RunnerFactory` resolve the concrete runner lazily (so expensive wiring only happens on first use).

## Contracts / invariants

- Commands never execute shell directly — always via a `Runner` (keeps commands testable; covered by `tests/Cli/Command/*Test.php` with dry runners).
- `tests/Cli/Command/ToolboxCommandTestCase.php` is the shared base for command tests.
