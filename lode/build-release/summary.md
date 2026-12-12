# Build, Release & Devkit

Everything about packaging PHARs, tool updates, and the website lives in the Makefile,
`bin/`, and `box*.json.dist`.

## Makefile targets

```mermaid
flowchart TD
    BUILD["make build"] --> INSTALL["composer install"]
    BUILD --> TEST["make test"]
    TEST --> CS["php-cs-fixer (dry-run)"]
    TEST --> DEPTRAC["deptrac (layer rules)"]
    TEST --> PHPUNIT["phpunit"]
    TEST --> INFECTION["infection --min-msi=100"]
    PKG["make package"] --> BOX["box compile (box.json.dist)"]
    PKG --> PHAR["build/toolbox.phar"]
    DEVKIT["make package-devkit"] --> DKPHAR["build/devkit.phar (box-devkit.json.dist)"]
    INTEG["make test-integration"] --> PHAR
    INTEG --> INST2["phar install --target-dir build/tools + phar test"]
    UPD["make update-phars"] --> DKRUN["php bin/devkit.php update:phars"]
    UPD --> BRANCH["commit resources/*.json on tools-update branch"]
    WEB["make publish-website"] --> DKGEN["devkit generate:html"]
    WEB --> GH["push to gh-pages"]
```

## Details

- **`make package`** — copies `resources src LICENSE composer.json scoper.inc.php` into
  `build/phar`, rewrites the app version from `dev` to `$TOOLBOX_VERSION`, pins
  `platform.php 8.3.0`, compiles with box → `build/toolbox.phar`.
- **`make package-devkit`** — same but only `src/Json src/Runner src/Tool` (devkit doesn't
  need Cli/UseCase) → `build/devkit.phar`.
- **`make test-integration`** — installs all tools with the built PHAR into `build/tools`
  and runs their test commands, excluding tools tagged `exclude-php:$(PHP_VERSION)`.
- **`make update-phars`** — devkit refreshes `resources/*.json` (latest tool versions);
  changes are committed to a `tools-update` branch.
- **`make website` / `publish-website`** — devkit `generate:html` → static site pushed to
  `gh-pages`.
- **`scoper.inc.php`** — PHP-Scoper config to avoid symbol collisions inside the PHARs.

## Tool PHARs for dev tooling

`tools/` directory holds PHARs/symlinks used by the Makefile itself: `tools/phpunit`,
`tools/php-cs-fixer` (downloaded), `tools/deptrac` (symlink to vendor), `tools/box`.

## Invariants

- The shipped PHAR must work with PHP 8.3 (`platform.php 8.3.0` pinned at package time).
- Don't hand-edit `resources/tools.json` — it is generated (see [json-tools/summary.md](json-tools/summary.md)).
