---
layout: post
title: "CodeIgniter 4.6.0 Released: Redesigned Exceptions and Important Behavior Changes"
date: 2025-01-19
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.6.0 was released on January 19, 2025. The headline change is a redesigned exception system, but this version also changes behavior in filters, `Time`, session IDs, and response headers, so it is worth checking your application before updating. It also adds new commands and improvements to routing, databases, and validation.

## Behavior changes to check first

- **Exceptions:** `Validation::setRule()` now throws `CodeIgniter\Exceptions\InvalidArgumentException` instead of `TypeError`. `CriticalError` and `DatabaseException` now extend `CodeIgniter\Exceptions\RuntimeException` instead of `Error`; `ConfigException` extends `CodeIgniter\Exceptions\RuntimeException` instead of `CodeIgniter\Exceptions\CriticalError`; and `TestException` extends `CodeIgniter\Exceptions\LogicException` instead of `CodeIgniter\Exceptions\CriticalError`. Review any code that catches these exceptions.
- **Filters and Registrars:** The `Filters` class now allows the same filter to run multiple times with different arguments in `before` or `after`. A check also prevents Auto-Discovery of Registrars from running twice; if it does, an exception is thrown.
- **Time:** If you do not explicitly pass `$timezone` to `Time::createFromTimestamp()`, the instance now uses UTC rather than the currently set default timezone. Bugs that caused some `Time` methods to lose microseconds have been fixed, as has the behavior of `Time::setTimestamp()`.
- **Error display and sessions:** For requests that do not accept HTML, error details were previously shown only in the development and testing environments. They are now shown when `display_errors` is enabled in the PHP ini settings, so HTML and non-HTML requests follow the same condition. The Session library also now forces the PHP default 32-character session IDs (SIDs), with 4 bits of entropy per character.
- **Headers:** Headers set through the `Response` class now replace headers that can be set with PHP's `header()` function. Previously, a new header could be added alongside one set automatically by the session, producing duplicates such as two `Expires` headers.

```php
$response -> removeHeader ( 'Expires' ); // has no effect
return $response -> setHeader ( 'Expires' , 'Sun, 17 Nov 2024 14:17:37 GMT' );
```

With this change, the `Expires` header set above overrides the earlier one instead of leaving the browser to choose between conflicting directives.

## Interface and signature changes, and removed items

If you have not extended the relevant CodeIgniter core classes or implemented these interfaces, the interface changes are backward compatible and require no intervention.

- `RouteCollectionInterface` gains `getDefaultNamespace()`, `getRoutesOptions()`, `setHTTPVerb()`, `isFiltered()`, and `getFiltersForRoute()`.
- The `DefinedRouteCollector` constructor typehint changed from `RouteCollection` to `RouteCollectionInterface`. View's `renderSection()` now returns `string` and no longer calls `echo`. The first parameter of `Time::createFromTimestamp()` changed from `int` to `int|float`, with a `static` return type. Parameter names for `character_limiter()` were also updated, so update calls that use named arguments.
- In the database layer, the `string` type was removed from the first parameter of `BaseConnection::escapeIdentifier()`, `BaseConnection::getFieldNames()` and `SQLite3\Connection::getFieldNames()`, and `BaseConnection::_listColumns()` together with `MySQLi\Connection::_listColumns()`, `OCI8\Connection::_listColumns()`, `Postgre\Connection::_listColumns()`, `SQLSRV\Connection::_listColumns()`, and `SQLite3\Connection::_listColumns()`.
- Several deprecated items were removed. Use `failValidationErrors()` instead of `failValidationError()`, and `getReasonPhrase()` instead of `getReason()`. `CodeIgniter\Log\Logger::cleanFilenames()` and `CodeIgniter\Test\TestLogger::cleanup()` give way to the `clean_path()` function, while `CodeIgniter\Router\Exceptions\RedirectException` is replaced by `CodeIgniter\HTTP\Exceptions\RedirectException`.
- The `EVENT_PRIORITY_*` constants were replaced by `CodeIgniter\Events\Events::PRIORITY_LOW`, `CodeIgniter\Events\Events::PRIORITY_NORMAL`, and `CodeIgniter\Events\Events::PRIORITY_HIGH`. `CodeIgniter\View\View::$currentSection` and `Config\Security::$samesite` were removed; use `Config\Cookie::$samesite` for the latter. Likewise, use `Config\Cache::$file['storePath']` instead of `Config\Cache::$storePath`, and `CodeIgniter\Format\Format::getFormatter()` instead of `Config\Format::getFormatter()`. The `dispatch()`, `setRawCookie()`, and `setCookie()` methods were removed from `CodeIgniter\Cookie\CookieStore` and are now part of `CodeIgniter\HTTP\ResponseTrait`.

## Enhancements

- **Exceptions:** New classes include `CodeIgniter\Exceptions\LogicException`, `CodeIgniter\Exceptions\RuntimeException`, `CodeIgniter\Exceptions\BadFunctionCallException`, `CodeIgniter\Exceptions\BadMethodCallException`, and `CodeIgniter\Exceptions\InvalidArgumentException`. New interfaces include `CodeIgniter\Files\Exceptions\ExceptionInterface`, `CodeIgniter\HTTP\Exceptions\ExceptionInterface`, and `CodeIgniter\Router\Exceptions\ExceptionInterface`.
- **Commands and routing:** `spark routes` and `spark filter:check` now display filter arguments, and `spark filter:check` also displays filter classnames. The new `spark lang:sync` command synchronizes translation files, while `spark phpini:check` accepts an optional `opcache` argument to display opcache settings. You can also specify multiple hostnames when restricting routes.
- **Publisher:** `Publisher::discover()` now accepts a second parameter, `namespace`, specifying where publishers should be searched.
- **Negotiator and Pagination:** The `Feature::$strictLocaleNegotiation` flag enables strict locale comparison. Setting it to `true` compares regional codes as well as language codes, so a request with `Accept-language: en-US,en-GB;q=0.9` can match the exact `en-US` or `en-GB` instead of returning the first allowed language, `en`. Pagination can now provide the total number of items and the range of item numbers on the current page.
- **Database:** MySQLi gains a `foundRows` configuration option for using `MYSQLI_CLIENT_FOUND_ROWS`, and `BaseConnection::resetTransStatus()` resets transaction status. SQLite3 gains a `synchronous` configuration item that adjusts how strict SQLite is about flushing to disk during transactions, which can be useful with journal mode set to WAL.
- **Libraries and validation:** The `File` class gains `getSizeByBinaryUnit()` and `getSizeByMetricUnit()`, and `FileCollection` gains `retainMultiplePatterns()`. `FileRules` gains the `min_dims` validation rule, while `is_unique` and `is_not_unique` now accept an optional `dbGroup` as part of the first parameter.
- **Other additions:** `BaseService::resetServicesCache()` resets the services cache, there is a default error page for "400 Bad Request", and the `Validation.min_dims`, `Errors.badRequest`, and `Errors.sorryBadRequest` messages were added.

## Other changes, deprecations, and bug fixes

- The `deleteMatching()` method in Cache Handler classes now throws `CodeIgniter\Exceptions\BadMethodCallException` instead of `Exception`, and `Cache\ResponseCache::get()` throws `CodeIgniter\Exceptions\RuntimeException` instead of `Exception`. Classes that previously threw `RuntimeException`, `InvalidArgumentException`, `LogicException`, `BadMethodCallException`, or `BadFunctionCallException` now throw the corresponding `CodeIgniter\Exceptions` classes.
- `RedirectException` now extends `CodeIgniter\Exceptions\RuntimeException` instead of `Exception`, and `PageNotFoundException` extends `CodeIgniter\Exceptions\RuntimeException` instead of `OutOfBoundsException`.
- The `Filters` properties `$arguments` and `$argumentsClass`, along with `Filters::getArguments()`, are deprecated and no longer used. `File::getSizeByUnit()` is also deprecated; use `getSizeByBinaryUnit()` or `getSizeByMetricUnit()` instead.
- Among the bug fixes, headers set using the `Response` class are now prioritized and replace headers set manually with PHP's `header()` function. Both `View::excerpt()` and the `excerpt()` helper now support multibyte strings.

## How to update and what to check afterward

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, pay particular attention to the following:

- Check code that catches or extends exceptions against the new exception classes and changed parent classes.
- Review configurations that run the same filter more than once, make sure Registrars Auto-Discovery does not run twice, and search for removed deprecated methods, constants, and properties.
- Check `Time::createFromTimestamp()` calls that omit the timezone, code that depends on microseconds or `Time::setTimestamp()`, and anything that assumes a particular session ID format.
- If you implement `RouteCollectionInterface`, rely on `renderSection()` echoing output, or use named arguments with `character_limiter()`, update that code.
- Confirm that error details for non-HTML responses follow your `display_errors` setting, and that `Response` headers replace headers set through `header()` as intended.

## Sources

- [CodeIgniter 4.6.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.0.html)
