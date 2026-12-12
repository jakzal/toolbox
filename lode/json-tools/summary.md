# JSON Tools & Factories (src/Json)

Reads the tool manifests from `resources/*.json` and turns raw JSON command definitions
into `Tool\Command` objects.

## Manifest format (`resources/*.json`)

```json
{
  "tools": [
    {
      "name": "phan",
      "summary": "Static Analysis Tool",
      "website": "https://github.com/phan/phan",
      "command": { "composer-bin-plugin": { "package": "phan/phan", "namespace": "phan", "links": {"%target-dir%/phan": "phan"} } },
      "test": "phan -v",
      "tags": ["featured"]
    }
  ]
}
```

Files: `tools.json` (full, generated) plus category files — `architecture`, `checkstyle`,
`compatibility`, `composer`, `deprecation`, `documentation`, `linting`, `metrics`, `phpcs`,
`phpstan`, `psalm`, `refactoring`, `security`, `test`, and `pre-installation.json`
(commands run once before any tool install).

The **devkit** (`make update-phars` → `bin/devkit.php update:phars`) regenerates these files
by querying remote sources (latest releases), then commits on a `tools-update` branch when
`resources/` changed.

```mermaid
flowchart LR
    RES["resources/*.json"] --> JT["JsonTools"]
    JT -->|"Tools"| UC["UseCase"]
    subgraph Factories (src/Json/Factory)
        TF["ToolFactory"] --> SH["ShCommandFactory"]
        TF --> PD["PharDownloadCommandFactory"]
        TF --> PH["PhiveInstallCommandFactory"]
        TF --> FD["FileDownloadCommandFactory"]
        TF --> CI["ComposerInstallCommandFactory"]
        TF --> CG["ComposerGlobalInstallCommandFactory"]
        TF --> CB["ComposerBinPluginCommandFactory"]
        TF --> BX["BoxBuildCommandFactory"]
        A["Assert"] --> TF
    end
    JT --> TF
```

## Contracts

- **`JsonTools`** — reads `resources/tools.json`, returns a `Tool\Tools` collection.
- **`ToolFactory`** — dispatches on the single key of the `command` object to the matching factory; each factory validates with `Assert` and substitutes `%target-dir%`.
- **`Assert`** — throws on malformed definitions (fail fast on bad manifests; test fixtures `tests/resources/invalid*.json` cover this).
- Test resources: `tests/resources/tools.json`, `pre-installation.json`, `no-tools.json`, `invalid.json`, `invalid-tools.json`.

## Invariants

- The `command` object must have exactly one strategy key; unknown keys are errors.
- Every install strategy has exactly one factory class; adding a strategy = new command VO (see [tools-domain/summary.md](../tools-domain/summary.md)) + new factory.
- Manifests are data, not code — never edit generated `tools.json` by hand; update the category files via the devkit.
