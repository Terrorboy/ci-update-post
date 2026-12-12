---
layout: post
title: "CodeIgniter 4.5.0 Released: PHP 8.1, CORS Filter, and spark optimize"
date: 2024-04-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.0 was released on April 7, 2024. This version raises the minimum PHP requirement and adds notable features including a CORS filter and the `spark optimize` command for production environments. It also includes several compatibility-affecting changes, such as uppercase HTTP method names, a changed filter execution order, and the removal of deprecated items, so please review the details below before updating.

## Highlights

- The minimum PHP requirement has been updated to 8.1.
- The minimum PHPUnit requirement has been updated to 10.5.
- A Cross-Origin Resource Sharing (CORS) filter, contributed by kenjis, has been added.
- The `spark optimize` command, contributed by kenjis, has been added for performance improvement in the production environment.

## Required Filters and Routing

- New Required Filters have been introduced. They are special filters applied before and after other kinds of filters, and they are always applied even if a route does not exist.
- Force Global Secure Requests, Web Page Caching, PerformanceMetrics, and the Debug Toolbar have been reimplemented as Required Filters.
- The Benchmark Timers used by the Debug Toolbar now collect Required Before Filters and Required After Filters data. The benchmark points have also changed: `bootstrap` covers creating the Request and Response objects and the `pre_system` event; the new `required_before_filters` covers instantiating the Filters object and running Required Before Filters; and `routing` covers instantiating the RouteCollection object, loading Routes files, instantiating the Router object, and routing.
- AutoRouting Improved gained the `$translateUriToCamelCase` option, which allows CamelCase controller and method names.
- The `$multipleSegmentsOneParam` option has been added. When enabled, a placeholder matching multiple segments, such as `(:any)`, is passed directly as one parameter even if it contains multiple segments.
- The 404 controller method set in `$override404` now also receives a `PageNotFoundException` message as its first parameter.
- You can now use the `__invoke()` method as the default method.

## Commands and Testing

- `spark optimize` optimizes configuration for the production environment.
- `spark make:test` generates a skeleton test file.
- `spark config:check` checks Config values.
- `spark phpini:check` checks important PHP ini settings.
- `spark lang:find` updates translation keys.
- The `--dbgroup` option has been added to the `spark db:table` command.
- DomParser gained `seeXPath()` and `dontSeeXPath()`, allowing you to work directly with a `DOMXPath` object using complex expressions.
- The new `InputOutput` class was added, and using `MockInputOutput` makes writing tests for commands easier.
- Fabricator now has `setUnique()`, `setOptional()`, and `setValid()` methods to call Faker's modifiers on each field before faking its value.
- `TestResponse` no longer extends `PHPUnit\Framework\TestCase`, and its assertions now have native `void` return types.

## Database and Model

- A feature flag, `Feature::$limitZeroAsAll`, was added to fix the incorrect behavior of Query Builder's `limit(0)`. In SQL, `LIMIT 0` returns zero records, but the Query Builder previously generated no LIMIT clause and returned all records. Because this will be fixed in a future version, setting `$limitZeroAsAll` to `false` in `app/Config/Feature.php` is recommended.
- If you disable the flag, change code such as `findAll(0, $offset)` to `findAll(null, $offset)`.
- Database names containing dots (`.`) are now supported.
- Model Field Casting converts data retrieved from a database into the appropriate PHP type.
- The `$updateOnlyChanged` property controls whether only changed fields of an Entity are updated. Setting it to `false` prevents the DataException "There is no data to update" when updating an Entity whose values have not changed.
- You can now configure the date/time format used when saving `Time` instances.

## Libraries and Other Enhancements

- A CORS filter and class have been added.
- Validation gained the `field_exists` rule, which checks that a field exists in the data being validated. The `$dbGroup` parameter of `Validation::run()` now also accepts a database connection instance or an array of database settings, not only a database group name.
- Session's `RedisHandler` can now configure the lock retry interval (`$lockRetryInterval`) and maximum number of retries (`$lockMaxRetries`), and it supports Redis ACL with a username and password.
- The default for `Config\Security::$redirect` is now environment-specific: `true` in production and still `false` in other environments.
- The `CodeIgniter\Boot` class has been introduced, replacing `system/bootstrap.php`.
- Autoloading performance when using Composer has been improved. Adding the App namespace to the `autoload.psr-4` setting in `composer.json` may also improve your app's performance. FileLocator Caching has been implemented and `FileLocatorInterface` has been added.
- A pseudo-variable, `{memory_usage}`, can show memory usage in view files.
- The `pre_command` and `post_command` event points were added for Spark commands.
- `Message::addHeader()` adds another header with the same name.
- Web Page Caching's `ResponseCache` now includes the request HTTP method in the cache key, so the same URI is cached separately for different HTTP methods.
- `ContentSecurityPolicy::clearDirective()` clears existing CSP directives.
- The `CLI.generator.className.test` message and the `Validation.field_exists` error message were added.

## Breaking and Compatibility Changes

- The framework now uses correct uppercase HTTP method names such as `"GET"` and `"POST"` instead of lowercase `"get"` and `"post"`. `Request::getMethod()` returns uppercase methods, while `CURLRequest::request()` does not change accepted HTTP methods to uppercase.
- The execution order of Controller Filters has changed.
- Due to a bug fix, options passed to an outer `group()` are now merged with the options of an inner `group()` in nested route groups.
- In `API\ResponseTrait`, when the response format is JSON and you pass string data, the framework now returns a JSON response instead of an HTML response.
- `Factories` is now a final class.
- AutoRouting Legacy now throws a `PageNotFoundException` if the controller corresponding to the request URI does not exist.
- The `log_message()` function and logger methods in `CodeIgniter\Log\Logger` no longer return `bool`; their return types are fixed to `void` to follow the PSR-3 interface, and `$message` parameters now have `string|Stringable` types.
- The leading `\` prefix has been removed from the fully qualified class name returned by `FileLocator::findQualifiedNameFromPath()`.
- `BaseModel::getIdValue()` is now abstract.
- The 404 Override feature changes the Response status code to 404 by default.
- `system/bootstrap.php` can no longer be used; its code moved to the new `CodeIgniter\Boot` class.
- Several interface and method signatures changed. The third `$expire` parameter of `ResponseInterface::setCookie()`, `set_cookie()`, and `CodeIgniter\HTTP\Response::setCookie()` changed from `string` to `int`, with its default fixed from `''` to `0`. The `psr/log` package was upgraded to v3.0.0. The `?string` typehint was removed from `$dbGroup` in `ValidationInterface::run()` and `Validation::run()`. The first parameter of the RouteCollection constructor and the third parameter of the View constructor changed from `FileLocator` to `FileLocatorInterface`. The return type of `objectToRawArray()` in Model and BaseModel changed from `?array` to `array`. In Traditional Validation rule classes, the `?string` parameter type for values was removed; for example, `public function integer(?string $str = null): bool` became `public function integer($str = null): bool`. As long as you have not extended the relevant core classes or implemented these interfaces, the interface changes are backward compatible and require no intervention.

## Removed Deprecated Items

- Request: the `$upper` parameter in `getMethod()`, `isValidIP()`, `IncomingRequest::$enableCSRF`, `IncomingRequest::removeRelativeDirectory()`, and `Request::$proxyIPs` were removed; `IncomingRequest::$uri` and `$config` became protected.
- Filters: because Multiple Filters are always enabled, `Filters::enableFilter()`, `RouteCollection::getFilterForRoute()`, `Router::$filterInfo`, and `Router::getFilter()` were removed.
- Database and Model: `ModelFactory`, `BaseModel::idValue()`, `BaseModel::fillPlaceholders()`, `Model::idValue()`, and `Model::classToArray()` were removed.
- Response: `ResponseTrait::$CSP` became protected, and `$CSPEnabled`, `$cookiePrefix`, `$cookieDomain`, `$cookiePath`, `$cookieSecure`, `$cookieHTTPOnly`, `$cookieSameSite`, and `$cookies` were removed.
- Security: `SecurityInterface::isExpired()`, `Security::isExpired()`, `Security::CSRFVerify()`, `Security::getCSRFHash()`, `Security::getCSRFTokenName()`, `Security::sendCookie()`, and `Security::doSendCookie()` were removed.
- Also removed were CodeIgniter's `$path`, `$useSafeOutput`, `useSafeOutput()`, and `setPath()`; the test classes `CIDatabaseTestCase`, `ControllerResponse`, `ControllerTester`, `FeatureResponse`, `FeatureTestCase`, and `Mock\MockSecurityConfig`; the Spark commands `migrate:create` and `session:migration`; `CodeIgniter\Cache\Exceptions\ExceptionInterface`; `CodeIgniter\Config\Config`; `CodeIgniter\Config\BaseService::discoverServices()`; `Controller::loadHelpers()`; `CodeIgniter\Exceptions\CastException`; `CodeIgniter\Entity` (use `CodeIgniter\Entity\Entity` instead); and the `SPARKED` constant.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, first confirm that your environment runs PHP 8.1 or later and, if you use the test tooling, PHPUnit 10.5 or later. Check any code comparing `Request::getMethod()` against lowercase strings, code depending on Controller Filter execution order, nested route group options, string data passed to JSON responses, and the status code produced by your 404 Override. Make sure nothing uses `system/bootstrap.php` directly, references removed deprecated items, extends `Factories`, or relies on logger methods returning a value. Review overrides involving cookie expiry, Validation, and Logger signatures. Finally, set `Feature::$limitZeroAsAll` to `false`, update any `findAll(0, $offset)` calls, and confirm that the new production default for `Config\Security::$redirect` suits your application.

## Sources

- [CodeIgniter 4.5.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.0.html)
