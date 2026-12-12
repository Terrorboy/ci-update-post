---
layout: post
title: "CodeIgniter 4.7.6 Released: Four Security Fixes and a Breaking Change to Model replace()"
date: 2026-11-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.7.6 was released on November 1, 2026. It is mainly a security and bug-fix release, with fixes for four vulnerabilities, a breaking tightening of the Model `replace()` method, and corrections across HTTP, CLI, database, formatting, and internationalization. A few small additions and one deprecation round out the release, so most of your review time will likely go to the security-related behavior changes below.

## Security fixes

- **Cache (GHSA-9hf2-g3w9-pfmp):** `FileHandler::deleteMatching()` now matches its pattern against cache file names only. Previously, a pattern such as `../*` could delete files outside the cache directory. Patterns also no longer match files in subdirectories of the cache directory, so those files are no longer deleted, and special characters in the cache path, such as `[`, are no longer interpreted as part of the pattern.
- **Model (GHSA-jv74-fx4h-m63x):** A mass assignment vulnerability in `replace()` has been fixed. When field protection is enabled, the method now discards fields that are not listed in `$allowedFields`, while retaining a supplied primary key. If filtering empties the input or leaves only the primary key, it now throws a `DataException`. Previously, applications that passed untrusted input to `replace()` could write protected columns.
- **Security Helper (GHSA-9j59-qcxw-q7qm):** A path traversal vulnerability in `sanitize_filename()` has been fixed, and the same fix applies to `Security::sanitizeFilename()`. Backslashes are now removed during filtering and `stripslashes()` is no longer called. Previously, with `$relativePath` set to true, input such as `.\./` could become `../` on all platforms; in both modes, repeated backslashes could survive as Windows path separators, and `\0` could become a NUL byte. Forward slashes are still preserved when `$relativePath` is true.
- **Database (GHSA-25rf-99hr-7pmr):** A SQL injection vulnerability in named query bindings has been fixed. When named binds such as `:name:` were combined with a value that had already been escaped and rendered into the SQL, a placeholder inside that value could be replaced by the bind of the same name and break out of the string literal. Examples include a subquery passed to `where()`, `union()`, `fromSubquery()`, or `selectSubquery()`, a custom `where()` string built with `$db->escape()`, the WHERE binds of `deleteBatch()`, and a manually escaped fragment in `$db->query()`. Placeholders are now ignored inside quoted strings, quoted identifiers, and SQL comments, and the WHERE binds of `deleteBatch()` are substituted only after the batch data has been rendered. Plain `where()`, `like()`, `insert()`, and `update()` calls were not affected.

## Breaking change

The Model change above is also listed as breaking: `replace()` now applies field protection and rejects input that filtering has emptied. If your code relies on writing fields outside `$allowedFields` through `replace()`, or passes data that may be reduced to only a primary key, expect different results after updating, including a `DataException`. Code that expected `deleteMatching()` to remove files in subdirectories, or that relied on the previous backslash handling in filename sanitization, is also worth reviewing.

## Enhancements and other changes

- **Cache:** `FileVarExportHandler::__construct()` accepts an optional `$path` parameter, so its cache files can be stored in a custom directory.
- **HTTP:** `ContentSecurityPolicy::addDefaultSrc()` lets you append sources to the `default-src` directive.
- **Language strings:** `CLI.inputEnded` and `Format.invalidXMLValue` have been added, which is worth noting if you maintain your own language files.
- **Deprecation:** `BaseBuilder::convertWhereBindsForBatch()` is deprecated and no longer used. Batch query binds are now substituted by `BaseBuilder::compileBatchBinds()` after the batch data has been rendered into the query.

## Bug fixes

- **CLI:** `CLI::promptByMultipleKeys()` no longer accepts a key missing from the options in some positions, rejects a valid key when the options are out of key order, or offers `0` as the default when the first key is not `0`. Prompts also no longer ask forever when piped or redirected input runs out before a valid answer, specifically `CLI::prompt()` and `CLI::promptByKey()` when the default fails the validation rules, and `CLI::promptByMultipleKeys()` with string-key options. They now throw a `CLIException`; the new `InputOutput::isAtEnd()` distinguishes end of input from an empty line, while pressing Ctrl+D at a terminal still asks again.
- **Database:** When `ping()` reports a lost connection, `reconnect()` no longer keeps the transaction that died with the old connection: `transDepth` is cleared and the transaction status is failed before the new connection opens, OCI8 commit mode returns to autocommit, and `transComplete()` does not report success. PostgreSQL is not covered because `pg_ping()` reconnects a broken connection itself. After MySQLi errno 1213 (`ER_LOCK_DEADLOCK`), the next write through `query()`, `simpleQuery()`, or the Query Builder on the victim connection no longer autocommits, and `transCommit()` rolls back and returns false. Prepared queries and errno 1205 are unchanged.
- **HTTP and Content Security Policy:** Several `ContentSecurityPolicy` issues are fixed, including a `TypeError` for a numeric source such as `'0'`, a space-separated directive string in `Config\ContentSecurityPolicy` being emitted as one unquoted source, `reportOnly()` not applying to array sources from the config (a regression in v4.7.0), and `setDefaultSrc()` producing an invalid `'Array'` directive when passed an array of URIs.
- **HTTP requests and negotiation:** `CURLRequest` no longer throws a `TypeError` when `decode_content` is enabled without custom request headers. `IncomingRequest` now reads the request body when `post_max_size` is `0` or `-1`, and `IncomingRequest::isSecure()` recognizes `https` in the `X-Forwarded-Proto` header from a trusted proxy despite uppercase letters, surrounding whitespace, or a single-element array value. `Negotiate::media()` ignores Accept values without a subtype, and `Negotiate` no longer selects a value excluded with `q=0` through a wildcard or broader range unless a more specific range accepts it, so `Accept-Encoding: gzip;q=0, *` no longer selects gzip. Stale `$_REQUEST` values after `SiteURIFactory` normalizes GET parameters are also fixed, so `Validation::withRequest()` reads the normalized values.
- **Format, helpers, and i18n:** `XMLFormatter` uses the fallback tag name `item` when an array key becomes empty after sanitization instead of triggering a `ValueError`, and values that cannot be converted to a string now throw a `FormatException` instead of a fatal `Error`. The v4.7.5 regression in `set_value()` with a default that was neither a string nor an array, such as an integer, a float, null, or a `Stringable` object, is fixed. `Time` and `TimeLegacy` no longer lose their timezone, locale, and `__toString()` format after `unserialize()`, a regression from v4.7.1.
- **Commands, routing, and CSRF:** Generator commands now sort the imports of templates with CRLF line endings. The PHPDoc callback type of `RouteCollection::group()` preserves the concrete collection type, so callbacks typed to a `RouteCollection` subclass pass static analysis. A valid JSON request body that is not an object, such as a JSON array, is no longer corrupted after CSRF verification when the token is sent via the `X-CSRF-TOKEN` header.

## Updating and what to check afterwards

Update with Composer:

```bash
composer update codeigniter4/framework
```

Because this release contains four security fixes, it is worth scheduling the update promptly rather than treating it as routine maintenance. Afterwards, check in particular:

- Every `replace()` call: confirm that the fields you intend to write are in `$allowedFields`, and handle the `DataException` thrown when filtering empties the input or leaves only the primary key.
- Cache cleanup code using `deleteMatching()`: files in subdirectories of the cache directory are no longer deleted.
- Filename handling through `sanitize_filename()` or `Security::sanitizeFilename()`, especially backslashes and relative paths.
- Queries that combine named binds with subqueries, escaped fragments, or `deleteBatch()`, plus any direct use of the deprecated `BaseBuilder::convertWhereBindsForBatch()`.
- CLI scripts that rely on piped input, your Content Security Policy configuration, and, if you maintain translations, the two new language strings.

## Sources

- [CodeIgniter 4.7.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.6.html)
