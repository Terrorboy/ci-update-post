---
layout: post
title: "CodeIgniter 4.2.5 Released: Method Signature Changes to Check Before Updating"
date: 2022-08-29
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.5 was released on August 28, 2022. This release changes several method signatures, so if you extend the affected classes or override any of these methods, it is worth reviewing them before you update. It also includes a Kint update and a fix for a subquery-related bug.

## Breaking changes: method signatures

- The signature of `BaseConnection::tableExists()` has changed. A second optional parameter, `$cached`, has been added to control whether cached data is used. It defaults to `true`, meaning cached data is used.
- The signature of the abstract method `BaseConnection::_listTables()` has changed. A second optional parameter, `$tableName`, has been added; providing a table name generates SQL that lists only that table.
- The signatures of `Validation::processRules()` and `Validation::getErrorMessage()` have changed. Both methods now have a new `$originalField` parameter.

If your application or any package you use overrides these methods, update those declarations to match the new signatures. Pay particular attention to classes implementing `BaseConnection::_listTables()`, since it is an abstract method.

## Enhancements

- Kint has been updated to 4.2.0.

## Bug fixes

- A bug involving prefixes being added to the table alias when subqueries are used in the main query has been fixed.

For the complete list of bugs fixed, see the repository's `CHANGELOG_4.2.md`.

## How to update and what to check afterwards

You can update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Search your codebase for overrides of `tableExists()`, `_listTables()`, `processRules()`, and `getErrorMessage()`, and make sure they match the new signatures.
- Test database code that checks whether a table exists or lists tables, particularly where the use of cached data or listing a single table matters.
- Confirm that validation rule processing and error messages still behave as expected.
- Run queries that use subqueries in the main query and verify that table-alias prefixes are handled as you expect.
- Review `CHANGELOG_4.2.md` for the complete list of bug fixes.

## Sources

- [CodeIgniter 4.2.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.5.html)
