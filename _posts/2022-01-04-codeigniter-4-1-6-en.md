---
layout: post
title: "CodeIgniter 4.1.6 Released: old() Security Fix, Full PHP 8.1 Support, and Validation Changes"
date: 2022-01-04
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.6 was released on January 3, 2022. This version includes a security fix for the `old()` function and full support for PHP 8.1. It also corrects how Validation handles array data and moves responsibility for sending cookies to the Response class. If your code depends on validation results or on the value of `BaseBuilder::$tableName`, take care to verify its behavior after updating.

## Security fix

- A Deserialization of Untrusted Data issue found in the `old()` function has been fixed. See the Security advisory for more information.

Because this release contains a security fix, it is worth moving the update up your schedule if you run an application in production. At the same time, the Validation and `BaseBuilder::$tableName` changes described below can affect existing code, so review those areas as part of applying the fix.

## Breaking changes

- Multiple table names will no longer be stored in `BaseBuilder::$tableName`; an empty string will be used instead. If you read this property to branch on or log queries involving multiple tables, check that your code handles the empty string you will now receive.

### Validation handling of arrays

The previous version of Validation could not handle an array item properly. Because of this bug fix, validation results may differ from before, or validation may raise a `TypeError`. That said, the previous version's results were probably incorrect.

The key point is that validating multiple fields and validating a single field are now separate processes.

- Validation of multiple fields, such as `contacts.*.name`, is handled separately from validation of a single field.
- When a single field contained array data, the previous version validated each element of the array, and the validation rule received an individual element as its parameter.
- The current version passes the array to the validation rule as a whole.

So if you pass an array to a single field and assumed your rule would be called once per element, behavior may change. In particular, a rule written on the assumption that it receives an individual value rather than an array could produce different results or raise a `TypeError` after the update, so cover this with tests. If you use a pattern like `contacts.*.name`, check that case separately from the single-field case.

## Enhancements

- **Full PHP 8.1 support**: PHP 8.1 is now fully supported. If you are considering a move to PHP 8.1 or are already running it, retest your application as a whole on this version.
- **Debug toolbar Database pane**: The Database pane now displays the location where a query was called from, along with the full backtrace. That makes it much easier to trace which code path executed a query.
- **QueryBuilder subqueries**: Subqueries in QueryBuilder can now be an instance of the `BaseBuilder` class.
- **Kint update**: Kint has been updated from `^3.3` to `^4.0`. Make sure this version change resolves cleanly when you update your dependencies.

## Cookie sending changes and deprecations

The process of sending cookies has been moved to the Response class. The Security and CookieStore classes no longer send cookies themselves; instead, they set them on the Response. If your code deals directly with the cookie-sending flow, verify that it still behaves as expected under this shift in responsibility.

The following items are now deprecated:

- `Seeder::faker()` and `Seeder::$faker`
- `BaseBuilder::cleanClone()`
- `CookieStore::dispatch()`
- `CookieStore::setRawCookie()`
- `CookieStore::setCookie()`
- `Security::sendCookie()`
- `Security::doSendCookie()`

The cookie-related methods were deprecated alongside the move of cookie sending to Response, so search your application code for direct calls to them. It is also worth locating any uses of `Seeder::faker()`, `Seeder::$faker`, and `BaseBuilder::cleanClone()` so you are ready for future changes.

## Bugs fixed

See the repo's `CHANGELOG_4.1.md` for a complete list of bugs fixed.

## How to update and what to check

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- **Validation tests**: Test both passing array data to a single field and validating multiple fields such as `contacts.*.name`. If results change or a `TypeError` is raised, check whether your rules match the current behavior of receiving the array as a whole, keeping in mind that the previous results were probably incorrect.
- **Uses of `BaseBuilder::$tableName`**: Confirm that code dealing with multiple table names can handle receiving an empty string.
- **Cookie behavior**: Since Security and CookieStore now set cookies on the Response instead of sending them directly, verify that cookies still go out as expected in actual responses, and look for direct calls to the deprecated cookie methods.
- **Deprecated items**: Locate uses of `Seeder::faker()`, `Seeder::$faker`, and `BaseBuilder::cleanClone()`.
- **Environment and tooling**: If you use PHP 8.1, test your application broadly; confirm that the debug toolbar's Database pane shows the query call location and full backtrace; and make sure the move to Kint `^4.0` causes no problems during dependency resolution.

With a security fix for the `old()` function included, applying this update sooner rather than later is advisable — just run through the checks above first, since the Validation and cookie-sending changes can affect existing behavior.

## Sources

- [CodeIgniter 4.1.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.6.html)
