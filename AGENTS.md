# Repository Guidelines

## Project Structure & Module Organization

`Dockerfile` builds the development image from `php:8.4-fpm-trixie`, installs utilities, and copies configuration and PHP tooling into `/root`. `Makefile` provides local build/run shortcuts. `configs/` holds Zsh, Vim, Screen, Midnight Commander, and fortune assets; preserve paths referenced by Docker `COPY` instructions.

`code/` contains the Composer project. PHP classes live in `code/src/` under the PSR-4 namespace `Ryanwhowe\Tools\`; `code/bin/console` is the entry point. Concrete Symfony commands named `*Command.php` under `src/Command/` are discovered automatically. `.github/workflows/` contains scheduled and release-triggered image publishing workflows.

## Build, Test, and Development Commands

- `make build`: build the local image tagged `ryanwhowe/debian-dev:test`.
- `make run`: open its default Zsh session with the repository mounted at `/root/mounted` and the configured timezone.
- `docker run --rm ryanwhowe/debian-dev:test php /root/code/bin/console list`: smoke-test console startup and command registration.
- From `code/`, run `composer install` to install dependencies for local PHP development; use PHP 8.4 to match the image.
- `php -l code/src/Command/SortFileCommand.php`: syntax-check a changed PHP file.

## Coding Style & Naming Conventions

Use four-space indentation in PHP and tab-indented Makefile recipes. Follow adjacent code for brace placement and configuration formatting. Use PascalCase class names matching filenames and camelCase methods and variables. Keep command names colon-separated, such as `util:file:sort`.

PHP CS Fixer and Rector are development dependencies. No repository-wide fixer configuration is present. `code/rector.php` targets `/root/mounted/`; review its scope and use a dry run before applying transformations.

## Testing Guidelines

PHPUnit is declared, but no test directory, PHPUnit configuration, coverage threshold, or Composer test script currently exists. Validate changes with PHP syntax checks, an image build, and relevant console smoke tests. For file-sorting checks, use temporary input and output files. Name future PHPUnit tests `*Test.php`.

## Commit & Pull Request Guidelines

History uses short, descriptive subjects such as `Add rector` and `Update cron schedule for Docker CI workflow`; no mandatory prefix convention is evident. Keep commits focused. Pull requests should explain the change, identify affected image/configuration behavior, link relevant issues, and record validation commands and results. Flag changes affecting supported architectures or image publication. Keep Docker Hub credentials in GitHub secrets (`DOCKER_USER`, `DOCKER_PASS`).
