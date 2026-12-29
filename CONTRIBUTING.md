# Contributing

How to work on `laravel-ts-annotations` locally, open an issue and propose a change.

## Setup

You need PHP 8.2+ and Composer 2.

```bash
git clone https://github.com/BrunosCode/LaravelTsAnnotations.git
cd LaravelTsAnnotations
composer install
```

To try your copy in a Laravel app, add it to the `composer.json` of the app as a path repository, then run `composer update brunoscode/laravel-ts-annotations`:

```json
"repositories": [
    { "type": "path", "url": "../LaravelTsAnnotations" }
],
"require": {
    "brunoscode/laravel-ts-annotations": "@dev"
}
```

## How It Works

`ts:generate` runs three steps:

| Step | Class | What it does |
|------|-------|--------------|
| 1 | `Scanner\PhpFileScanner` | Finds the PHP files in the configured paths and reads the class names with the tokenizer, without loading the files |
| 2 | `Parser\AttributeParser` | Reads `#[TS]`, `#[TSEnum]` and `#[TSType]` through reflection and groups the TypeScript by output file |
| 3 | `Writer\TypeScriptFileWriter` | Writes the `.ts` file: replaces only the section between the markers, or appends it when there are none |

- `#[TS]` is written as given, from classes and from methods of any visibility.
- `#[TSEnum]` uses the backing values. The cases of a unit enum get their own name as the value.
- `#[TSType]` reads the public, non-static properties declared in the class, not the inherited ones. `Parser\PhpToTsTypeMapper` translates the PHP types.

## Tests

```bash
composer test

# One suite, or one test
vendor/bin/phpunit --testsuite Unit
vendor/bin/phpunit --filter test_name
```

To test against one Laravel version, as CI does (Testbench 10 for Laravel 12, 11 for Laravel 13):

```bash
composer require "laravel/framework:^12.0" "orchestra/testbench:^10.0" --no-update
composer update --prefer-stable
composer test
```

CI covers PHP 8.2 to 8.5 on Laravel 12, and PHP 8.3 to 8.5 on Laravel 13.

## Conventions

- Code style is Laravel Pint, applied by CI.
- One class per file, with descriptive names.
- No runtime dependencies besides `illuminate/console` and `illuminate/support`.
- New type mappings go in the `SCALARS` or `CLASS_OVERRIDES` constants of `PhpToTsTypeMapper`, not in `AttributeParser`.
- A change in behaviour comes with a test, and with the README and the Boost skill updated.

## Issues

For a bug, include the PHP and Laravel versions, the attribute or PHP type involved, and the actual and expected output. A minimal class that reproduces it helps most.

For a feature, describe the problem first, then how you would like to use it. Please open an issue before you work on a large change.

## Pull Requests

Open them against `main`, from a `feat/…` or `fix/…` branch. Say what changes and why, and point out any breaking change. CI must be green on every combination.
