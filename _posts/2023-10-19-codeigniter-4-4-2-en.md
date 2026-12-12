---
layout: post
title: "CodeIgniter 4.4.2 Released: Broader CSRF Checks, Deprecations, and Bug Fixes"
date: 2023-10-19
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.2 was released on October 19, 2023. This release broadens CSRF token checking for PUT, PATCH, and DELETE requests, removes a database migration option that never worked, deprecates several APIs, and fixes bugs affecting CodeIgniter, Spark, Forge, and Routing. The scope is fairly focused, but applications that depend on how request bodies are handled or on the command-line tools should verify their behavior carefully after updating.

## Security and Key Changes

- **Security — broader CSRF token checks:** For PUT, PATCH, and DELETE requests, the presence of the CSRF token is now also checked in the raw body when it is not in JSON format. If you have clients or forms that send a raw body with these methods, confirm that the token is included and that those requests still work as expected after the update.
- **Database Migrations — the `-g` option has been removed:** The `-g` option for the `spark migrate:rollback` command was removed because it did not work from the beginning. The rollback command returns the database(s) to the state of a specified batch number; it cannot target only a specific database group. If the option still appears in operational scripts or internal documentation, clean those references up as part of the update.
- **Message Changes — a new error message:** The `Language.invalidMessageFormat` error message has been added. If you maintain language messages yourself, check whether this entry needs to be reflected in your project's language files.

## Deprecations

The following items are now deprecated. Finding where your project uses them will make future upgrades easier to plan.

- **Filters:** The Auto-Discovery for Filters and `Filters::discoverFilters()` are deprecated. Use Registrars instead, and see Filters for details.
- **CLI:** The public properties `CLI::$readline_support` and `CLI::$wait_msg` are deprecated and will become protected. If your application code accesses either property directly, consider how to reduce that dependency.
- **CodeIgniter:** The `$config` parameter for the `displayCache()` method is deprecated. It was not used, so review any calls that pass a value and plan to remove that argument.

## Bug Fixes

- **CodeIgniter:** Fixed a bug that returned a "200 OK" response status code on Page Not Found. If tests or monitoring depend on that status code, re-check their expectations after updating.
- **Spark:** Fixed a bug that could cause Spark not to display exceptions in production mode, or to display a backtrace in JSON when an exception occurred. If your operational procedures rely on Spark's error output in production, include that in your checks.
- **Forge:** Fixed a bug where adding a Primary Key to an existing table was ignored if no other Keys were added at the same time. If your migrations use that pattern, verify the resulting table structure after updating.
- **Routing:** Fixed a bug where `spark routes` could show incorrect route names. If you use route names for debugging or audits, review the command output again after the update.

For the complete list of bugs fixed, see the repository's `CHANGELOG.md`.

## Updating and What to Check Afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, focus your checks on the following areas:

- Test PUT, PATCH, and DELETE requests that use a non-JSON raw body to make sure the CSRF token is present.
- Remove the deleted `-g` option from scripts and documentation that use `spark migrate:rollback`, and make sure your procedures reflect that rollback cannot specify only a specific database group.
- Search your codebase for `Filters::discoverFilters()`, `CLI::$readline_support`, `CLI::$wait_msg`, and `displayCache()` calls that pass `$config`, then plan how to address each deprecation.
- Run regression checks for the Page Not Found response, Spark exception display in production mode, Forge migrations that add a Primary Key to an existing table, and the route names shown by `spark routes`.

This release is less about new functionality than about correcting existing behavior and preparing for future changes. The CSRF check and the migration command change are the items most likely to affect day-to-day operations, so it is worth exercising the relevant requests and commands directly once the update is in place.

## Sources

- [CodeIgniter 4.4.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.2.html)
