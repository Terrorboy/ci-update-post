---
layout: post
title: "CodeIgniter 4.3.6 Released: Interface Changes and Validation and Auto-Routing Fixes"
date: 2023-06-17
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.6 was released on June 18, 2023. This version includes interface changes classified as BREAKING, but if you have not extended the relevant CodeIgniter core classes or implemented those interfaces yourself, all of the changes are backward compatible and require no intervention. A constructor parameter of `AutoRouterImproved` has also been deprecated, and bugs affecting Validation, Database, and AutoRouting Improved have been fixed.

## Interface and Method Signature Changes

If your codebase extends core classes or implements these interfaces, check the following signature changes before updating.

- **AutoRouterInterface**: `AutoRouterInterface::getRoute()` now has a new second parameter, `string $httpVerb`. If you have a class implementing this interface, you will need to bring its method signature in line with the new definition.
- **ValidationInterface::check()**: The second parameter has changed from `string $rule` to `$rules`, and an optional fourth parameter, `$dbGroup = null`, has been added.
- **Validation::check()**: The method signature has changed in the same way. The second parameter is now `$rules` instead of `string $rule`, and the optional fourth parameter `$dbGroup = null` has been added.

To reiterate, if you have not extended the relevant core classes or implemented these interfaces, the changes above are backward compatible and need no action on your part.

## Deprecations

- **AutoRouterImproved**: The constructor parameter `$httpVerb` is deprecated and is no longer used. If you have been passing this value in the expectation that it would affect behavior, be aware that this assumption no longer holds after updating.

## Bugs Fixed

- **Validation**: Fixed a bug where `$DBGroup` was ignored when checking the value of a placeholder.
- **Validation**: Fixed a bug where `check()` could not specify a non-default database group.
- **Database**: Fixed a bug where a semicolon character (`;`) in one of the Postgre connection parameters would break the DSN string.
- **AutoRouting Improved**: Fixed a bug where feature testing might not find the controller/method.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to Update and What to Check Afterwards

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, work through the following checks based on the changes in this release:

- Search your codebase for implementations of `AutoRouterInterface` or `ValidationInterface`, and for extensions of the relevant core classes, and make sure the `getRoute()` and `check()` signatures match the new definitions.
- Check whether you pass `$httpVerb` when constructing `AutoRouterImproved`, and whether any code still depends on that value, since the parameter is no longer used.
- If your validation relies on placeholder values or a non-default database group, test those paths to confirm they run against the intended database group.
- If any of your Postgre connection parameters contain a semicolon, verify that the database connection works as expected.
- If you use AutoRouting Improved, run your feature tests to confirm that controllers and methods are found correctly.

## Sources

- [CodeIgniter 4.3.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.6.html)
