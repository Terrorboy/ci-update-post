---
layout: post
title: "CodeIgniter 4.6.4 Released: Database, Cache, and Model Bug Fixes"
date: 2025-12-12
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.6.4 was released on December 12, 2025. This release adds Honeypot messages, introduces a configuration change for SQLite3, and deprecates a method that was never used. It also fixes bugs across the cache, database, model, validation, and Debug Toolbar components.

## Message and configuration changes

- **New Honeypot messages:** The `Honeypot.noTemplate`, `Honeypot.noNameField`, and `Honeypot.theClientIsABot` messages have been added. If you use the Honeypot feature or maintain related messages yourself, check whether your project needs these new keys.
- **SQLite3 test configuration:** The `synchronous` key has been added for `Config\Database::$tests`. This change applies to the SQLite3 driver only, so it is worth reviewing if your test environment uses SQLite3.

## Deprecation

- **Honeypot exception method:** The `CodeIgniter\Honeypot\Exceptions\HoneypotException::forNoHiddenValue()` method has been deprecated. According to the release notes, it was never used. Even so, it is worth searching your codebase to make sure nothing references it directly.

## Bug fixes

### Cache

- **Predis:** Fixed a bug in `PredisHandler::deleteMatching()` that caused a Redis error when no keys matched the pattern.
- **Redis:** Fixed a bug in `RedisHandler::deleteMatching()` that returned `false` instead of `int` when no keys matched the pattern. If your code branches on this return value, re-check the no-match case after updating.

### Database, Forge, and migrations

- **Shared connections:** Fixed a bug in `Database::connect()` that caused non-shared connection instances to be stored in the shared cache.
- **Field data:** Fixed a bug in `Connection::getFieldData()` for SQLSRV and OCI8 where extra characters specific to those handlers were returned in column default values, instead of following the convention used by other drivers.
- **ORDER BY compilation:** Fixed a bug in `BaseBuilder::compileOrderBy()` where the method could overwrite `QBOrderBy` with a string instead of keeping it as an array. This could cause type errors and prevent additional `ORDER BY` clauses from being appended.
- **SQLite3 password:** Fixed a bug in SQLite3 where the password parameter was ignored unless it was an empty string. If you connect to SQLite3 with a password, verify the connection behavior after updating.
- **Forge column changes:** Fixed a bug in Postgre and SQLSRV where changing a column's default value using `Forge::modifyColumn()` produced incorrect SQL syntax.
- **Session migration template:** Fixed a bug in the session table migration template where the `timestamp` field name conflicted with reserved keywords in MySQL/MariaDB.

### Model and validation

- **Model::replace():** Fixed a bug where the `created_at` field, when available, was not set correctly by `Model::replace()`.
- **Batch inserts and updates:** Fixed a bug in `Model::insertBatch()` and `Model::updateBatch()` where casts were not applied to inserted or updated values. If you rely on casts in batch operations, confirm that stored values now have the format you expect.
- **Base64 validation:** Fixed a bug in the `FormatRules::valid_base64()` validation rule that caused a `TypeError` when checking invalid base64 strings.

### Debug and toolbar

- **Exception handling:** Fixed a bug in `ExceptionHandler` where JSON encoding would fail when exception traces contained resources such as database connections, closures, or circular references.
- **Logs tab:** Fixed bugs in `Collectors\Logs` that were preventing the "Logs" tab from appearing on the Debug Toolbar.
- **Toolbar script:** Fixed bugs in `toolbar.js` that caused "Uncaught TypeError" in some scenarios.

## How to update and what to check

If you use Composer, you can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check the areas that apply to your application:

- Test calling `deleteMatching()` with a pattern that matches no keys in the Redis and Predis cache handlers.
- Verify SQLite3 password handling, column default values from SQLSRV and OCI8, and Forge default-value changes on Postgre and SQLSRV.
- Check queries that append multiple `ORDER BY` clauses, the `created_at` value set by `Model::replace()`, and cast handling in batch inserts and updates.
- Confirm validation of invalid base64 input, the "Logs" tab on the Debug Toolbar, and the browser console for toolbar errors.
- Search for any direct references to `HoneypotException::forNoHiddenValue()`.

The release notes do not say that this update is urgent for security reasons. However, several fixes touch core application behavior, including database connections, model batch operations, and cache deletion, so if you use those features, it is worth applying the update after running your tests.

## Sources

- [CodeIgniter 4.6.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.4.html)
