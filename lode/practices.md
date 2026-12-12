# Practices

Patterns and conventions specific to this project.

## Quality gates (all enforced in `make test`)

1. **php-cs-fixer** — `.php-cs-fixer.dist.php`; run `make cs-fix` before committing.
2. **deptrac** — `deptrac.yaml` enforces layering; `make deptrac` must pass.
3. **phpunit** — `tools/phpunit` (symlink to vendor bin).
4. **infection** — **100% MSI and 100% covered MSI required** (`infection.json.dist`). New
   code needs mutation-covering tests or the build fails.

## Conventions

- **PSR-4**: `Zalas\Toolbox\` → `src/`, `Zalas\Toolbox\Tests\` → `tests/`.
- **Use cases are callables** and live in the PSR-11 container (`src/Cli/ServiceContainer.php`); CLI commands resolve dependencies from it.
- **Immutability**: domain objects (`Tool`, `Command` implementations, `Filter`) are value objects; shell strings only materialise via `__toString()`.
- **Adding a new install strategy**: JSON manifest key → new `Tool\Command` VO → new `Json\Factory\*CommandFactory` → covered by unit tests (fixture JSON in `tests/resources/`).
- **Tool manifest updates are automated**: never hand-edit `resources/tools.json`; use `make update-phars` (devkit).
- **PHP version compatibility** of tools is expressed with `exclude-php:<version>` tags in the manifests and filtered at runtime — no code branching per PHP version. After adding or changing such a tag, run `php bin/devkit.php update:readme` so the "Available tools" table in `README.md` (✅/❌ per PHP version) stays in sync — it is generated from the manifests, never hand-edited.

## Adding a new PHP version (checklist, verified against PRs #507 and #543)

1. `composer.json` — append `|| ~8.X.0` to the `php` constraint. Do **not** commit a regenerated `composer.lock`; CI runs `make update` (this is the established practice — neither #507 nor #543 touched the lock).
2. `bin/devkit.php` — append the version to `$versions` (drives both the README table and the website). Still hardcoded despite a suggestion in #507 to extract it from composer.json.
3. `.github/workflows/build.yml` — add the version to **both** matrices (`tests` and `integration-tests`). Keep `deps: low` pinned to the oldest supported version.
4. `README.md` — regenerate with `php bin/devkit.php update:readme`; commit the result.
5. Nothing else: no `src/`, Makefile, or PHAR packaging changes (`platform.php 8.3.0` is intentionally pinned in `make package`/`package-devkit` so the PHAR builds on any host).
6. Tools incompatible with the new version get `exclude-php:8.X` tags in `resources/<category>.json` — either pre-tagged when known upfront, or added in follow-ups as CI surfaces failures.

## Local testing gotcha

`tools/phpunit` runs **zero tests** ("No tests executed!") if no coverage driver (pcov/xdebug) is available, because `phpunit.xml.dist` configures coverage reports. Locally use `tools/phpunit --no-coverage` (works: 191 tests, all pass); CI enables pcov so the plain invocation works there.

## Testing patterns

- Shared command test base: `tests/Cli/Command/ToolboxCommandTestCase.php`.
- CLI tests use `Cli\Runner\DryRunner` so no shell runs in unit tests.
- Fixtures under `tests/resources/*.json` cover valid, invalid, and empty manifests.
- `zalas/phpunit-globals` is used in tests (env/config helpers).
