---
layout: post
title: "CodeIgniter 4.7.3 released: an ext_in security fix and a round of bug fixes"
date: 2026-05-22
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.7.3 was released on May 22, 2026. The headline item is a security fix for the `ext_in` file upload validation rule. The release also renames an option on the `routes` command, adds a message string, and fixes bugs across the CLI, database layer, validation, debug tooling, and worker mode. If your application accepts file uploads, start with the security fix and how it changes validation behavior, then scan the remaining items for the features you use.

## Security fix: stricter `ext_in` validation

- **Validation (`ext_in`)**: The rule now validates the client filename extension and verifies that it matches the detected MIME type. Previously, `ext_in` only checked the MIME-derived guessed extension, so a file whose client extension did not match its MIME type could still pass validation. See the security advisory GHSA-2gr4-ppc7-7mhx for more information.

In practical terms, an upload whose filename extension disagrees with the MIME type detected from its contents can now fail validation. It is worth checking both directions after updating: legitimate uploads should still pass, and files with a mismatched extension and MIME type should be rejected as intended.

## Changes to note

- **Commands (`routes`)**: The `-h` option for the `routes` command has been renamed to `--sort-by-handler`, avoiding a conflict with the common use of `-h` as a shortcut for `--help`. The old `-h` option will continue to work until v4.8.0, at which point it will be removed and repurposed as a shortcut for `--help`. Using the old option now displays a warning encouraging you to switch.
- **Message Changes**: The `Cache.invalidHandler` message string was added.

If you call `routes -h` from scripts, documentation, or shell aliases, this is a good time to switch to `--sort-by-handler`. If the warning appears, it means an old-style invocation is still around somewhere.

## Bug fixes

The release notes list the following fixes. See the repo's CHANGELOG.md for a complete list of bugs fixed.

### CLI and commands

- **CLI**: `CLI::generateDimensions()` no longer leaks stty error output, such as `stty: 'standard input': Inappropriate ioctl for device`, to stderr when stdin is not a TTY.
- **CLI**: `CLI::generateDimensions()` no longer leaks tput error output, `tput: No value for $TERM and no -T specified`, to stderr when the stty fallback is reached and the `TERM` environment variable is not set.
- **Commands (`env`)**: Passing options only to the `env` command no longer throws a `TypeError` instead of showing the current environment.
- **Commands (`key:generate`)**: The regex used to locate the `encryption.key` line is no longer fooled by a comment containing that substring, which previously caused it to silently write nothing, and DotEnv's `export encryption.key = ...` syntax is now handled.
- **Commands (`serve`)**: The `--host` option is no longer concatenated into the `passthru()` call without `escapeshellarg()`, which previously let shell metacharacters in the locally supplied argument be interpreted by `/bin/sh`.

### Database and configuration

- **Database**: `BaseConnection::listTables()` could return a sparse array when using cached table names after a table was dropped; this has been fixed.
- **Database (PostgreSQL)**: The PostgreSQL driver's `increment()` and `decrement()` methods now work for numeric columns.
- **Database (SQLSRV)**: The SQLSRV driver's decrement method was adding instead of subtracting the decrement value when `$castTextToInt` was false; this has been fixed.
- **Config**: The app starter's `zlib.output_compression` guard no longer rejects the valid disabled value `Off`.

### Core behavior and validation

- **Autoloader**: `Autoloader::unregister()`, used during tests, silently failed to remove handlers from the SPL autoload stack, causing closures to accumulate permanently. This has been fixed.
- **Common**: The `command()` helper now properly cleans up output buffers, which could previously lead to risky tests when exceptions were thrown.
- **Entity**: `Entity::normalizeValue()` now handles `UnitEnum` before checking for `toArray()`, so enums implementing `toArray()` are no longer incorrectly normalized as generic objects instead of enums.
- **Language**: `Language::getLine()` returned the literal dot-notation key instead of the nested array value when the requested key resolved to an intermediate array three or more levels deep; this has been fixed.
- **Time**: `Time::createFromTimestamp()` could fail for microsecond timestamps when `LC_NUMERIC` used a comma decimal separator; this has been fixed.
- **Validation**: `Validation::getValidated()` no longer drops fields whose validated value is explicitly null.

### Debug tooling and worker mode

- **Kint**: Stale Content Security Policy nonces were reused in worker mode, causing browser CSP violations for Debug Toolbar assets. This has been fixed.
- **Toolbar**: The Logs collector no longer raises an undefined property error when a third-party PSR-3 logger is used.
- **Worker Mode**: The `frankenphp-worker.php` template caused a `Cannot redeclare class Config\Paths` fatal error when FrankenPHP's watcher re-executed the worker script after a watched file changed. This has been fixed.

## Updating and what to check afterwards

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the areas touched by this release:

- **`ext_in` upload validation**: Confirm that legitimate uploads still pass and that files whose client filename extension does not match the detected MIME type are rejected. Upload flows that previously passed may be affected.
- **The `routes` option**: Replace any `-h` usage with `--sort-by-handler` and confirm the warning no longer appears.
- **Command behavior**: Try `env` with options only, `key:generate` where a comment mentions `encryption.key` or the `export encryption.key = ...` syntax is used, and `serve` with the `--host` option.
- **Database operations**: Check `increment()` and `decrement()` on PostgreSQL numeric columns, SQLSRV decrement with `$castTextToInt` set to false, and `listTables()` results from cached table names after dropping a table.
- **Value handling**: Review how your code deals with null fields now retained by `Validation::getValidated()`, normalization of `UnitEnum` values that implement `toArray()`, language keys nested three or more levels deep, and microsecond timestamps under a comma decimal separator locale.
- **Worker mode and debug tooling**: Exercise FrankenPHP's watcher re-executing the worker after a file change, Debug Toolbar assets under CSP, and the Logs collector with a third-party PSR-3 logger.
- **CLI and test environments**: In non-TTY contexts or where `TERM` is unset, confirm stty and tput errors no longer reach stderr, and check the `command()` helper around exceptions and `Autoloader::unregister()` during tests.

## Sources

- [CodeIgniter 4.7.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.3.html)
