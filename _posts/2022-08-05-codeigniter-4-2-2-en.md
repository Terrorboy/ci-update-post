---
layout: post
title: "CodeIgniter 4.2.2 Released: Signature Changes and Bug Fixes"
date: 2022-08-05
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.2 was released on August 6, 2022. The list of changes is not long, but it deserves a careful look before you update: it includes several breaking changes to method signatures and return types, a page-caching fix that can change what gets stored in the cache, and a stricter check in `random_string()`. There are also smaller fixes and a few new deprecations to plan for.

## Breaking changes to check first

The following items are listed as BREAKING, so check them in your application code before deploying the update.

- **Return value of `Services::request()`:** It now returns `IncomingRequest` or `CLIRequest`. If your code assumes only one of those types, review your type checks and branching logic, and make sure anywhere you treat the return value as a specific type still works in both cases.
- **The `Exceptions` constructor:** The method signature of `CodeIgniter\Debug\Exceptions::__construct()` has changed, and the `IncomingRequest` typehint on the `$request` parameter was removed. If you extend this class, remove the typehint in your subclass as well so as not to break LSP.
- **`BaseBuilder` `insert()` and `update()`:** The method signatures of `BaseBuilder.php::insert()` and `BaseBuilder.php::update()` have changed, and the `?array` typehint on the `$set` parameter was removed. If you override either method, check that your declaration still matches the parent class.
- **Page caching and `after` filters:** A bug that caused pages to be cached before `after` filters were executed when using page caching has been fixed. Adding response headers or changing the response body in `after` filters now caches them correctly, so check that anything your `after` filters add is appropriate to cache and that cached responses look as intended.
- **The `crypto` option in `random_string()`:** Due to a bug fix, `random_string()` with the first parameter `'crypto'` now throws `InvalidArgumentException` if the second parameter `$len` is an odd number. Check both fixed lengths and any length you compute dynamically to make sure they are even.

## Fixes and other changes

- **`BaseBuilder::increment()` and `BaseBuilder::decrement()`:** The problem where these methods did not reset the `BaseBuilder` state after a query has been fixed. If you run further queries with the same builder, verify that the behavior is still what you expect.
- **Wildcard field validation:** Validation of fields with a leading asterisk (wildcard) has been fixed. If you validate such fields, retest the relevant validation rules.
- **Return values of `isCLI()`:** `CLIRequest::isCLI()` now always returns `true`, and `IncomingRequest::isCLI()` now always returns `false`. If your code branches on this value, confirm that it still behaves as intended.
- **Message fix:** The `invalidRoute` message in `Language/en/HTTP.php` has been fixed. If any tests depend on the exact wording of that message, check them as well.
- **`Vagrantfile.dist` moved:** `Vagrantfile.dist` has been moved to CodeIgniter DevKit. If you were looking for it in its previous location, check CodeIgniter DevKit instead.

See the repo's `CHANGELOG_4.2.md` for a complete list of bugs fixed.

## Deprecations

The following items are deprecated in this release. Even if you do not change your code right away, it is worth finding where you use them so that future updates are easier to prepare for.

- The parameters of `Services::request()` are deprecated. Review how you call it alongside the return-value change described above.
- The first parameter `$cacheConfig` of `CodeIgniter::gatherOutput()` is deprecated.
- The second parameter `$ifNotExists` of `Forge::_createTable()` is deprecated.

## Updating and what to verify afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, work through the following checks:

- Confirm that classes extending `CodeIgniter\Debug\Exceptions`, and any overrides of `BaseBuilder.php::insert()` or `BaseBuilder.php::update()`, match the new signatures.
- Make sure code using `Services::request()` can handle both `IncomingRequest` and `CLIRequest`, and check whether you are passing any of its deprecated parameters.
- Verify that every call passing `'crypto'` to `random_string()` uses an even `$len`.
- If you use page caching, test that headers and body changes made in `after` filters are reflected correctly in the cached response.
- Check validation of fields with a leading asterisk, builder state after `increment()` and `decrement()`, and any branching based on `isCLI()`.

Because the request-object and `isCLI()` changes touch both web requests and CLI execution, test both paths before deploying.

## Sources

- [CodeIgniter 4.2.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.2.html)
