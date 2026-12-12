# Use Cases (src/UseCase)

Thin application services invoked as callables (used as PSR-11 container services).

```mermaid
flowchart LR
    LIST["ListTools"] --> TOOLS["JsonTools / Tools"]
    INST["InstallTools"] --> TOOLS
    INST --> RUN["Runner"]
    TEST["TestTools"] --> TOOLS
    TEST --> RUN
```

- **`ListTools`** — returns tool info for rendering by `ListCommand`.
- **`InstallTools`** — loads tools, applies `Tool\Filter`, then for each tool creates the install command and runs it via `Runner`; `pre-installation.json` commands run first (e.g. mkdir/curl setup). A failing exit code aborts.
- **`TestTools`** — for each (installed) tool runs its `test` command; used by `make test-integration` against the built PHAR.

## Contracts

- Each use case is `__invoke(...)` style; CLI commands only translate user input (filter, target dir) into arguments.
- No use case executes shell directly — always through `src/Runner` services.
