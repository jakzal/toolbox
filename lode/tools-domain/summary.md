# Tool Domain (src/Tool)

The domain model: tools, their collection, filtering, and the command objects that
encapsulate install/test actions.

```mermaid
classDiagram
    class Tool {
        +name: string
        +summary: string
        +website: string
        +command(): Command
        +testCommand(): Command
        +tags(): array
    }
    class Tools {
        +getIterator(): Collection
    }
    class Filter {
        +__invoke(Tools): Tools
    }
    class Command {
        <<interface>>
        +__toString(): string
    }
    Tool --> Command
    Tools --> "*" Tool
    Filter --> Tools
```

## Command hierarchy (`src/Tool/Command`)

All commands are value objects whose `__toString()` yields the final shell command string.

- `Command` (interface) — implementations:
  - `ShCommand` — generic shell command (created by `Json/Factory/ShCommandFactory`).
  - `PharDownloadCommand` — download a prebuilt PHAR (with optional phar-checksum/verify).
  - `PhiveInstallCommand` — install via phive with `alias`, `bin`, `sig`.
  - `FileDownloadCommand` — plain file download to target dir.
  - `ComposerInstallCommand` / `ComposerGlobalInstallCommand` / `ComposerGlobalMultiInstallCommand` — composer-based installs.
  - `ComposerBinPluginCommand` / `ComposerBinPluginLinkCommand` / `OptimisedComposerBinPluginCommand` — isolated `bamarni/composer-bin-plugin` installs + symlinks (the `links` map in JSON).
  - `BoxBuildCommand` — build a tool PHAR from source with box.
  - `MultiStepCommand` — chains several commands (run in order).
  - `TestCommand` — wraps a tool's `test` string.

## Invariants

- Commands are immutable value objects; all shell construction happens in the JSON factories, never in the domain model.
- `%target-dir%` placeholders are substituted by factories; commands handed to runners are final strings.
- Filtering: `Filter` applies `--tag` (include) and `--exclude-tag` (exclude) rules; `exclude-php:<version>` tags let `InstallCommand`/`TestCommand` skip tools broken on the current PHP version (`DefaultTag`/`DefaultTargetDir` supply CLI defaults).
