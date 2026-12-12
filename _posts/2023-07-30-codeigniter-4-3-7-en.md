---
layout: post
title: "CodeIgniter 4.3.7 Released: Breaking Changes and What to Check When Updating"
date: 2023-07-30
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.7 was released on July 30, 2023. This release includes several breaking changes, so it is worth checking the relevant parts of your application before updating. It also corrects the behavior of a number helper function and fixes an AutoRouting Legacy bug.

## Breaking Changes

- **RouteCollection**: A second parameter, `bool $includeWildcard = true`, has been added to the `RouteCollection::getRoutes()` method. If you call this method directly or have code that depends on its signature, review it against the new form.
- **AutoRouting Legacy**: The first parameter of `AutoRouter::__construct()` has been changed from `$protectedControllers` to `$cliRoutes`. If you construct `AutoRouter` directly, check what you are passing as the first argument.
- **FeatureTestTrait**: When using `withBodyFormat()`, the priority of the request body has changed. If your tests use this method, consult the Upgrading Guide for details and confirm that the expected request body has not changed.
- **Validation**: The return value of `Validation::loadRuleGroup()` has changed from a "rules array" to an "array of rules array and customErrors array" (`[rules, customErrors]`). Code that treated the return value as only the rules array will need to be updated for the new structure.

## Other Changes

- **Number helper**: The `number_to_amount()` function has been corrected. For example, when the number is exactly 1000, it previously returned `"1000"` but now returns `"1 thousand"`. Check any displayed output or test expectations that rely on this function's result.

## Bug Fixes

- **AutoRouting Legacy**: Fixed a bug where, when you added a route with `$routes->add()`, the controller's other methods were inaccessible from the web browser.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## Updating and What to Check Afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, focus your checks on the following:

- Confirm that calls to `RouteCollection::getRoutes()` and the first argument passed to `AutoRouter::__construct()` match the changed signatures.
- Run tests that use `withBodyFormat()` to make sure the changed request body priority does not alter their results.
- Verify that code using `Validation::loadRuleGroup()` now handles the `[rules, customErrors]` return structure.
- Look for tests or displayed output that expect a specific string from `number_to_amount()`, such as when passing 1000.
- If you use AutoRouting Legacy and add routes with `$routes->add()`, confirm that the controller's other methods are now accessible from the web browser as expected.

## Sources

- [CodeIgniter 4.3.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.7.html)
