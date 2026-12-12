# Summary

**zalas/toolbox** helps discover and install PHP QA/development tools. It originated as the
`tools.php` script in the [phpqa project](https://github.com/jakzal/phpqa) and was
extracted into a standalone project. Its main goal is still installing a curated set of
tools while building the phpqa environment.

The system reads JSON manifests from `resources/*.json` describing tools (name, summary,
website, install command, test command, tags). The Symfony Console CLI exposes three
commands — `list`, `install`, `test` — that map to use cases (`ListTools`, `InstallTools`,
`TestTools`) in `src/UseCase`. Install commands are built by factories in `src/Json/Factory`
from JSON definitions into `Tool\Command` objects (phar download, phive install, composer
bin-plugin, composer global, file download, sh, box build). Commands are executed through
a `Runner` (`src/Runner`).

The project is packaged as a PHAR (`toolbox.phar`) plus a separate "devkit" PHAR used to
regenerate `resources/*.json` (updating PHAR versions) and the project website. Tool
definitions are updated via `bin/devkit.php update:phars` (Makefile target `update-phars`).

Key stack facts: PHP `~8.3 || ~8.4 || ~8.5 || ~8.6`, `symfony/console ^7.4 || ^8.0`,
`psr/container` for the service container. Quality gates: PHPUnit, Infection with
**100% MSI**, deptrac (enforced layer rules), php-cs-fixer.

See `lode-map.md` for the file index, `architecture/` topics for each layer.
