# Runner Layer (src/Runner)

Executes tool commands as shell strings. Interface:

```php
namespace Zalas\Toolbox\Runner;
public function run(string $command): int; // shell command string → exit code
```

```mermaid
flowchart LR
    UC["UseCase"] -->|"run(string)"| P["PassthruRunner"]
    UC --> PR["ParametrisedRunner"]
    P --> SHELL["passthru / live output"]
    PR --> PROC["process capture (printf-style params)"]
```

- **`PassthruRunner`** — streams output live (interactive installs); returns the process exit code.
- **`ParametrisedRunner`** — builds the command with placeholders before executing, capturing output (used for `test` runs); keeps runs quiet.
- **`Cli\Runner\DryRunner`** (in `src/Cli/Runner`) — CLI-level runner that prints the command instead of executing; exit code 0.

## Invariants

- Runners take the final shell string; JSON factories are responsible for substituting `%target-dir%` etc. before handing commands to the runner.
- Exit codes propagate unchanged — `InstallTools`/`TestTools` stop/aggregate based on them.
- Tests: `tests/Runner/PassthruRunnerTest.php`, `tests/Runner/ParametrisedRunnerTest.php` (must keep 100% mutation coverage).
