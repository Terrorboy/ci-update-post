---
layout: post
title: "CodeIgniter 4.1.2 Released: Cookie Classes, Entity Casting, and a current_url() Fix"
date: 2021-05-18
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.2 was released on May 16, 2021. This release introduces new HTTP classes, `Cookie` and `CookieStore`, for abstracting web cookies, along with custom type casting for Entity and a new routing `priority` option. It also includes a `current_url()` bug fix that can change existing behavior and a fairly long list of deprecations, so before updating it is worth checking any code that relies on `App::$indexPage`, cookies, Entity casting, or `.env` overrides.

## Breaking change: `current_url()` and `indexPage`

- A bug in `current_url()` that prevented configurations with an `indexPage` from including that value in the return value has been fixed.
- Any installation using `App::$indexPage` should expect altered values from `current_url()` and all of its dependencies, including Response Testing, Pager, Form Helper, and View Parser.
- Review your generated URLs and related test expectations after updating.

## Enhancements

- **`Cookie` and `CookieStore`**: New HTTP classes for abstracting web cookies.
- **`assertRedirectTo()`**: A new assertion available for HTTP tests.
- **`ErrorlogHandler`**: A new logger handler that writes to `error_log()`.
- **Entity custom type casting**: Custom type casting functionality has been added to Entity.
- **Routing `priority` option**: A new option in routing that lowers the priority of specific route processing.
- **Autoloader non-class files**: The Autoloader class can now load files which do not contain PHP classes. The non-class files are listed in the `$files` property of the `Config\Autoload` class.

## Changes to cookies, views, and models

- Layouts in views now support nested sections.
- `Response::getCookie` now returns a `Cookie` instance instead of an array of cookie attributes.
- `Response::getCookies` now returns an array of `Cookie` instances instead of an array of arrays of attributes.
- To eliminate warnings from modern browsers' consoles, empty samesite values will be defaulted to `Lax` on cookie dispatch.
- `Model::errors()` and `BaseModel::errors()` now always return an array; there was no definition change, but the docblock has been updated.

## Entity casting, configuration, and cache changes

- `Entity::castAs` has changed behavior. A new parameter, `$method`, has been added, and type casting has been moved to separate handlers.
- Entity timestamp casting now throws an exception when an invalid value is passed.
- `Entity::castAsJson` uses the external cast handler `JsonCast::get`.
- `Entity::mutateDate` uses the external cast handler `DatetimeCast::get`.
- In order for `Config\**` classes to get their respective properties' values from the `.env`, it is now necessary to namespace the property with the name of the class. Previously, the property names were enough, but this is now disallowed because it can get system environment variables, like `PATH`.
- The array helper `_array_search_dot` is now marked for `@internal` use. As it is used by `dot_array_search`, you should not use `_array_search_dot` directly in your code.
- `CacheInterface::getMetaData()` returns `null` for misses, or an array with at least the `"expires"` key set to the absolute epoch expiration, or `null` for "never expires". The File, Memcached, and Wincache handlers still return `false`, which will become `null` in a future release.

## Deprecations

- The `CodeIgniter\View\View::$currentSection` property is deprecated.
- Language strings and exceptions for invalid cookie samesite values are deprecated in favor of `CookieException`'s own exception message.
- `CodeIgniter\Entity` is deprecated in favor of `CodeIgniter\Entity\Entity`.
- The cookie-related properties of Response, Security, and Session are deprecated in order to use the `Cookie` class.
- `Security::isExpired()` is deprecated in favor of `Cookie`'s internal expiration status.
- `CIDatabaseTestCase` is deprecated in favor of `DatabaseTestTrait`, `FeatureTestCase` in favor of `FeatureTestTrait`, and `ControllerTester` in favor of `ControllerTestTrait`.
- `ControllerResponse` and `FeatureResponse` have been consolidated and deprecated in favor of `TestResponse`.
- `Time::instance()` is deprecated; use `Time::createFromInstance()` instead, which now accepts `DateTimeInterface`.
- `IncomingRequest::removeRelativeDirectory()` is deprecated; use `URI::removeDotSegments()` instead.
- `\API\ResponseTrait::failValidationError()` is deprecated; use `\API\ResponseTrait::failValidationErrors()` instead.

## Bug fixes

- `BaseConnection::query()` now returns `false` for failed queries, unless `DBDebug==true`, in which case an exception will be thrown. It also returns boolean values for write-type queries, as specified in the docs.
- See the repo's `CHANGELOG_4.1.md` for a complete list of bugs fixed.

## How to update and what to check afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, work through the following checks:

- If you use `App::$indexPage`, verify the output of `current_url()` and anything built on it in Response Testing, Pager, Form Helper, and View Parser.
- Check any code that treated the results of `Response::getCookie` or `Response::getCookies` as arrays, since they now return `Cookie` instances, and confirm that empty samesite values defaulting to `Lax` works for your cookies.
- If you override `Config\**` class properties through `.env`, update those entries so each property is namespaced with the class name.
- If you rely on Entity casting, review the changed behavior of `Entity::castAs` and make sure invalid timestamp values, which now throw an exception, are handled.
- Make sure code handling `CacheInterface::getMetaData()` copes with `null`, while remembering that the File, Memcached, and Wincache handlers still return `false` for now.
- Search your codebase for the deprecated items listed above, especially the testing classes and cookie-related properties, and plan your move to their replacements.

## Sources

- [CodeIgniter 4.1.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.2.html)
