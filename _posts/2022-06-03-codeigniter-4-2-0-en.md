---
layout: post
title: "CodeIgniter 4.2.0 Released: PHP 7.4, Improved Auto Routing, and an OCI8 Driver"
date: 2022-06-03
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.0 was released on June 3, 2022. This version raises the minimum PHP requirement to 7.4, disables auto-routing by default to make the default configuration more secure, and adds an OCI8 driver for Oracle Database together with a new, opt-in Improved Auto Routing. Query Builder subqueries and UNION support are also included, and there are several breaking changes worth reviewing before you upgrade.

## Highlights

- The minimum PHP requirement is now 7.4.
- Auto-routing is disabled by default to make the default configuration more secure.
- A new OCI8 driver for Oracle Database, contributed by ytetsuro.
- New Improved Auto Routing (opt-in), contributed by kenjis.
- Query Builder subqueries and UNION support, contributed by Andrey Pyzhikov.

## Breaking changes

### Method signature changes

- The signatures of `CodeIgniter\Database\BaseBuilder::join()` and `CodeIgniter\Database\*\Builder::join()` have changed.
- The `string` typehint on the `$rules` parameter of `Validation::setRule()` was removed. Extending classes should likewise remove the typehint so as not to break LSP.
- The signature of `CodeIgniter\CLI\CommandRunner::_remap()` changed to fix a bug.
- The default parameter values for `Service::reset()` and `CIUnitTestCase::resetServices()` changed from `false` to `true`, eliminating unexpected problems during testing such as `lang()` not getting translated messages.

### Behavior changes

- The `CodeIgniter\CodeIgniter` class has a new `$context` property, and it must have the correct context at runtime. The `public/index.php` and `spark` files have been changed accordingly.
- `system/bootstrap.php` was modified to make Preloading easier to implement. Returning a `CodeIgniter` instance and loading the `.env` file moved to `index.php` and `spark`.
- `CodeIgniter\Autoloader\Autoloader::initialize()` changed to fix a bug: it used to use the Composer classmap only when `$modules->discoverInComposer` was `true`; now it always uses the Composer classmap if Composer is available.
- The color code output by `CLI::color()` changed to fix a bug.
- To prevent unexpected access from the web browser, if a controller is added to a CLI route (`$routes->cli()`), all methods of that controller are no longer accessible via auto-routing.
- There is a possible backward compatibility break for users extending the History Collector, who should probably update the `History::setFiles()` method.
- The unexpected behavior of `dot_array_search()` was fixed: `dot_array_search('foo.bar.baz', ['foo' => ['bar' => 23]])` now returns `null`, where previous versions returned `23`.
- `CodeIgniter::storePreviousURL()` now stores only URLs whose `Content-Type` was `text/html`, which also affects `previous_url()` and `redirect()->back()`.

## Improved Auto Routing

A new, optional, more secure auto router was added. Compared with legacy auto-routing:

- A controller method needs an HTTP verb prefix like `getIndex()` or `postCreate()`. Developers always know the HTTP method, so requests using an unexpected HTTP method do not pass.
- The Default Controller (`Home` by default) and Default Method (`index` by default) must be omitted in the URI, enforcing a one-to-one correspondence between controller methods and URIs. By default you can access `/`, but `/home` and `/home/index` will be 404.
- It checks the method parameter count: more parameters in the URI than the method accepts results in a 404.
- It does not support the `_remap()` method.
- It cannot access controllers in Defined Routes, completely separating controllers accessible via Auto Routes from those accessible via Defined Routes.

## Database enhancements

- The new OCI8 database driver can access Oracle Database and supports SQL and PL/SQL statements.
- Query Builder gained subqueries in the FROM section and in the SELECT section. `BaseBuilder::buildSubquery()` can take an optional third argument, `string $alias`.
- Union queries are now supported.
- The new `CodeIgniter\Database\RawSql` class expresses raw SQL strings, and `select()`, `where()`, `like()`, and `join()` accept a `CodeIgniter\Database\RawSql` instance.
- `DBForge::addField()` supports raw SQL strings as default values.
- SQLite3 has a new `foreignKeys` config item that enables foreign key constraints.

## Helpers, commands, and other enhancements

- The HTML helper `script_tag()` now uses `null` values to write boolean attributes in minimized form: `<script src="..." defer />`
- `get_filenames()` gained a fourth parameter, `$includeDir`.
- Exception information logged through `log_message()` now includes the file and line where the exception originated, and the message is no longer truncated. The log format also changed to `"<1-based count> <cleaned filepath>(<line>): <class><function><args>"`, so check anything that depends on the old format.
- The new `spark db:table` command lists tables with `spark db:table --show`, shows field names and records with `spark db:table my_table`, and shows metadata such as column type and max length with `spark db:table my_table --metadata`. Options can be combined, for example `spark db:table my_table --limit-rows 50 --limit-field-value 20 --desc`.
- The `spark routes` command now shows closure routes, auto routes, and filters.
- Controllers gained `$this->validateData()`.
- Content Security Policy (CSP) was enhanced: `Config\ContentSecurityPolicy` gained `$scriptNonceTag` and `$styleNonceTag` to customize the CSP placeholders (`{csp-script-nonce}` and `{csp-style-nonce}`), plus `$autoNonce` to disable placeholder replacement. The new `csp_script_nonce()` and `csp_style_nonce()` functions return nonce attributes.
- New View Decorators allow modifying the generated HTML prior to caching.
- Validation Strict Rules were added, and support for webp files was added to `app/Config/Mimes.php`.
- `RouteCollection::addRedirect()` can now use placeholders.
- The Debug Toolbar now uses `microtime()` instead of `time()`, and a sample `preload.php` file for Preloading was added.

## Other changes, deprecations, and bug fixes

- Validation error generation for fields with a wildcard (`*`) changed so the error key contains the full path, and `Validation::getError()` with a wildcard returns all errors matching the mask as a string.
- CSP now outputs one nonce for script and one for style tags; the previous version output one nonce for each tag.
- Sending cookies moved to the Response class: the Session class no longer sends cookies, but sets them on the Response.
- Deprecated items include `CodeIgniter\Database\SQLSRV\Connection::getError()` (use `error()` instead), `CodeIgniter\Debug\Exceptions::cleanPath()` and `CodeIgniter\Debug\Toolbar\Collectors\BaseCollector::cleanPath()` (use the `clean_path()` function), `CodeIgniter\Log\Logger::cleanFilenames()` and `CodeIgniter\Test\TestLogger::cleanup()` (use `clean_path()`), `CodeIgniter\Router\Router::setDefaultController()`, the `SPARKED` constant in `spark` (use the `$context` property in `CodeIgniter\CodeIgniter`), `CodeIgniter\Autoloader\Autoloader::discoverComposerNamespaces()`, which is no longer used, and the `EVENT_PRIORITY_LOW`, `EVENT_PRIORITY_NORMAL`, and `EVENT_PRIORITY_HIGH` constants (use `CodeIgniter\Events\Events::PRIORITY_LOW`, `CodeIgniter\Events\Events::PRIORITY_NORMAL`, and `CodeIgniter\Events\Events::PRIORITY_HIGH`).
- A bug where the SQLSRV driver ignored the port value from the config was fixed. See the repo's `CHANGELOG_4.2.md` for a complete list of bugs fixed.

## How to update and what to check afterwards

Update with Composer:

```bash
composer update codeigniter4/framework
```

The release notes do not say this update is urgent for security reasons, but because defaults such as auto-routing changed, it is worth checking the following after updating:

- Confirm your environment runs PHP 7.4 or later.
- If your app relied on auto-routing, verify those routes still work now that it is disabled by default. If you adopt Improved Auto Routing, check the HTTP verb prefixes and the rule that the default controller and method are omitted from the URI.
- If you customized `public/index.php`, `spark`, or `system/bootstrap.php`, reconcile those files with the new `$context` property and the moved `.env` loading.
- Update any code extending or overriding `join()`, `Validation::setRule()`, or `CommandRunner::_remap()` to match the new signatures.
- Test the areas whose behavior changed — `dot_array_search()`, `previous_url()` and `redirect()->back()`, wildcard validation errors, CSP nonce output — and look for uses of the deprecated APIs listed above.

## Sources

- [CodeIgniter 4.2.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.0.html)
