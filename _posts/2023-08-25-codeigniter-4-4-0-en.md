---
layout: post
title: "CodeIgniter 4.4.0 Released: Hot Reload and the New SiteURI"
date: 2023-08-25
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.0 was released on August 25, 2023. Its headline feature is Hot Reload in the Debug Toolbar, while under the hood a new `SiteURI` class now handles the site URI in many places. That internal cleanup comes with several behavior and signature changes, so it is worth reviewing them before you upgrade.

## Highlight: Debug Toolbar Hot Reload

- The Debug Toolbar now has a "Hot Reload" feature, contributed by lonnieezell, that automatically reloads the page when a file changes.
- View Routes are now also shown under `DEFINED ROUTES` on the toolbar's Routes tab.

## Breaking behavior changes

- **URI::setSegment()**: setting the last +2 segment now throws an exception. Previously, an exception was thrown only for +3 or more. The next segment (+1) can still be set as before.
- **Factories and namespaces**: `preferApp` now works only when you request a classname without a namespace. For example, `model(\Myth\Auth\Models\UserModel::class)` returns `Myth\Auth\Models\UserModel` even when `preferApp` is true (the default). To get `App\Models\UserModel` instead, define it first with `Factories::define('models', 'Myth\Auth\Models\UserModel', 'App\Models\UserModel')`.
- Mistyped classnames behave differently too. In an `App\Controllers` namespace, calling `config(Config\App::class)` without the leading `\` actually passes `App\Controllers\Config\App`; since that class does not exist, Factories now returns `null`.
- The `Factories::$basenames` property has been renamed to `$aliases`.
- **Autoloader**: it no longer strips `.php` from names passed to `loadClass()`. Pass the class name without a `.php` extension.
- **exit()**: `CodeIgniter::run()` no longer calls `exit(EXIT_SUCCESS)`; that call has moved to `public/index.php`.
- **SiteURI**: a new `SiteURI` class extending `URI` represents the site URI and is used in many places that need the current URI. In controllers, `$this->request->getUri()` returns a `SiteURI` instance, and `site_url()`, `base_url()`, and `current_url()` use it internally.
- **getPath()**: it now always returns the full URI path with a leading `/`. If your `baseURL` has sub-directories and you want the path relative to it, use the new `getRoutePath()`. With a `baseURL` of `http://localhost:8888/CodeIgniter4/` and a current URI of `http://localhost:8888/CodeIgniter4/foo/bar`, `getPath()` returns `/CodeIgniter4/foo/bar` while `getRoutePath()` returns `foo/bar`.
- `SiteURI` normalizes site URIs more strictly, so returned values may differ slightly. For example, `http://example.com/test/index.php?page=1` becomes `http://example.com/test/index.php/?page=1`, with a `/` added after `index.php`.

## Interface and signature changes

As long as you have not extended the relevant core classes or implemented these interfaces, these changes are backward compatible and require no intervention.

- `ValidationInterface` gained a `getValidated()` method.
- The first parameter of `Services::security()` and `Security::__construct()` changed from `Config\App` to `Config\Security`. The first parameter of `Services::session()`, the second parameter of `Session::__construct()`, and the first constructor parameter of the database `BaseHandler`, `DatabaseHandler`, `FileHandler`, `MemcachedHandler`, and `RedisHandler` changed to `Config\Session`.
- The `string` typehint on `Validation::check()`'s `$rule` parameter was removed, as were the `Request` typehints in `CodeIgniter::setRequest()`, `FeatureTestCase::populateGlobals()`, and `FeatureTestCase::setRequestBody()`; the latter also lost its `Request` return type.
- `RouteCollection::__construct()` gained a third parameter, `Routing $routing`.
- The `$request` and `$response` parameters were removed from `Services::exceptions()` and `CodeIgniter\Debug\Exceptions::__construct()`.
- `Autoloader::loadClass()` and `loadClassmap()` now return `void`, making them usable as callbacks for `spl_autoload_register` and `spl_autoload_unregister`.

## Enhancements

- **Commands and testing**: `spark routes` lets you specify the host in the request URL, and shows View Route view files in the Handler column, like `(View) pages/about`.
- **Database**: a `numberNative` attribute in the Database Config for MySQLi keeps variable types from SQL queries consistent with the types set in the database. SQLSRV field metadata now includes `nullable`.
- **Model and validation**: Entity gained a special getter/setter to avoid method name conflicts, and `Validation::getValidated()` returns the actual validated data.
- **Libraries**: the `$quality` option can compress WebP images, `UploadedFiles::getClientPath()` returns the `full_path` value for directory uploads, and `CURLRequest` gained a `proxy` request option.
- A new `array_group_by()` helper groups data values and supports dot-notation syntax. `force_https()` now throws a `RedirectException` instead of terminating the application.
- `DownloadResponse::inline()` sets the `Content-Disposition: inline` header to display a file in the browser, and `renderSection()` accepts an optional second `$saveData` parameter to prevent data from being automatically cleaned after display.
- **Auto Routing (Improved)** can now route to Modules. If a controller matches a URI segment but has no method for that segment, the default method is executed.
- Filter Arguments can be used with the `$filters` property, and `IncomingRequest::setValidLocales()` and `Table::setSyncRowsWithHeading()` were added.
- Custom Exception Handlers are now supported. `RedirectException` can take an object implementing `ResponseInterface` as its first argument and implements `ResponsableInterface`.
- Factories lets you define the classname that will actually be loaded, and Config Caching has been implemented.
- A `Core.invalidDirectory` error message was added and the `HTTP.invalidHTTPProtocol` message was improved.

## Other changes and deprecations

- The default WebP quality in `GDHandler` changed from 80 to 90.
- The deprecated Cookie, Session, and CSRF items were removed from `app/Config/App.php`, and routing settings moved to `app/Config/Routing.php`.
- `DownloadResponse` no longer replaces a previously specified `Content-Disposition` header when generating response headers.
- The autoloader's restriction on special characters in filenames was removed, so installing under a folder containing characters such as `(` or `)` now works. `Autoloader::loadClass()` and `loadClassmap()` are marked `@internal`.
- The array structure of `RouteCollection`'s protected `$routes` property was modified for performance.
- `force_https()` and `Config\App::$forceGlobalSecureRequests = true` now set status code 307, preserving the HTTP request method after the redirect, instead of 302.
- `Entity::setAttributes()` is deprecated in favor of `Entity::injectRawData()`. Many `CodeIgniter\Debug\Exceptions` methods and properties moved to `BaseExceptionHandler` or `ExceptionHandler` and are deprecated, as is `Autoloader::sanitizeFilename()`.
- `CodeIgniter::$returnResponse`, `$cacheTTL`, `cache()`, `cachePage()`, `generateCacheName()`, and `callExit()` are deprecated; use `ResponseCache` for the cache-related functionality.
- Use `\CodeIgniter\HTTP\Exceptions\RedirectException` instead of `\CodeIgniter\Router\Exceptions\RedirectException`. Several Session and Security properties are deprecated in favor of `$config`.
- `URI::$uriString`, `URI::$baseURL`, `URI::setSilent()`, `URI::setScheme()`, and `URI::setURI()` are deprecated; use `withScheme()` instead of `setScheme()`.
- `IncomingRequest::detectURI()`, `detectPath()`, `parseRequestURI()`, `parseQueryString()`, and `setPath()` are deprecated, with some moved to `SiteURIFactory`.

## Bug fixes

- In Auto Routing (Improved), when `$translateURIDashes` was true, both `foo-bar` and `foo_bar` mapped to a single controller method. That is fixed: the underscore URI `foo_bar` is no longer accessible.
- An output buffering bug was fixed.
- `ControllerTestTrait::withUri()` now creates a new Request instance with the URI, and sets a valid hostname if the one in the URI string is invalid for `Config\App`.

## How to update and what to check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check code that calls `getPath()` and switch to `getRoutePath()` where you need a path relative to `baseURL`. Review namespaced classnames passed through Factories, any `URI::setSegment()` calls, and `loadClass()` calls that include `.php`. Confirm the exit handling in `public/index.php`, the items removed from `app/Config/App.php`, and the routing settings now in `app/Config/Routing.php`, plus signature changes if you extend core classes. Finally, test Auto Routing URLs with underscores, the 307 HTTPS redirect, and any deprecated APIs you still use.

## Sources

- [CodeIgniter 4.4.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.0.html)
