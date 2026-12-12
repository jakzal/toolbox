# Terminology

- **Tool** — an installable PHP utility described by a JSON entry: `name`, `summary`, `website`, `command`, `test`, `tags`. Modelled by `Zalas\Toolbox\Tool\Tool`.
- **Tools (collection)** — the full collection of tools loaded from `resources/tools.json` (and the per-category files it is generated from).
- **Command** — a shell action attached to a tool: either the install `command` or the `test` command. Modelled by `Zalas\Toolbox\Tool\Command` implementations.
- **Runner** — executes a command's shell string: `PassthruRunner` (live output) and `ParametrisedRunner` (quiet capture). CLI-level `DryRunner` prints instead of executing.
- **Use case** — application service orchestrating tools + runner: `ListTools`, `InstallTools`, `TestTools`.
- **Tag** — filter label on a tool, e.g. `featured`; also `exclude-php:<version>` used to skip tools incompatible with a PHP version.
- **Filter** — `Tool\Filter` combining tag inclusion/exclusion (e.g. `--exclude-tag exclude-php:8.3`) used by CLI commands.
- **Tools manifest** — `resources/*.json` files (one per category: architecture, checkstyle, compatibility, composer, deprecation, documentation, linting, metrics, phpcs, phpstan, psalm, refactoring, security, test) merged into `tools.json` by the devkit.
- **Devkit** — the second PHAR (`bin/devkit.php`, `box-devkit.json.dist`) that regenerates `resources/*.json` from remote sources and generates the website HTML.
- **PHAR install (phar-download)** — install strategy downloading a prebuilt PHAR to the target dir.
- **Phive install (phive-install)** — install strategy delegating to [phive](https://phar.io/) with a signature key.
- **Composer bin-plugin install (composer-bin-plugin)** — install strategy using `bamarni/composer-bin-plugin` into an isolated namespace, then symlinking binaries (`links`).
- **Composer global install (composer-global-install)** — install via `composer global require` into the target dir.
- **Target dir (`%target-dir%`)** — placeholder substituted at install time; tools' binaries are linked into it (CLI default via `DefaultTargetDir`).
- **PharBuild (box-build)** — build a tool from source with [box](https://github.com/humbug/box) (used by tools without prebuilt PHARs).
- **MSI** — Mutation Score Indicator from Infection; this repo requires 100%.
