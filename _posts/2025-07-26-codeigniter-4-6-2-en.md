---
layout: post
title: "CodeIgniter 4.6.2 Released — ImageMagick Handler Security Fix and Bug Fixes"
date: 2025-07-26
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.6.2 was released on July 26, 2025. This release fixes a command injection vulnerability in the ImageMagick Handler, extends the Security helper's `sanitize_filename()` function, deprecates two related methods, and addresses bugs across Cache, Commands, CURLRequest, Database, DownloadResponse, Email, Security, Session, SiteURI, and URI. If you maintain an application on the 4.6 line, the items below will help you decide what to review and test after updating.

## Security fix

- **ImageMagick Handler:** A command injection vulnerability in the ImageMagick Handler has been fixed. See the security advisory GHSA-9952-gv64-x94c for more information. If your application uses this handler, make this the first item you verify when moving to 4.6.2, and read the advisory to understand whether your usage is affected.

## Changes

- **Security:** The `sanitize_filename()` function from the Security helper now supports a second parameter to control whether relative paths are allowed. If your code sanitizes filenames that may contain relative paths, review your existing calls and decide explicitly which behavior your application needs, rather than relying on assumptions about how such paths are handled.

## Deprecations

- **Security:** The `Security::sanitizeFilename()` method is deprecated. Use `sanitize_filename()` instead. It is worth searching your codebase for calls to the old method and planning their replacement as part of your update work.
- **Security:** The `SecurityInterface::sanitizeFilename()` method is also deprecated. If your code calls this method through the interface, or implements it, note it alongside the change above when you review your filename-sanitizing code.

## Bug fixes

This release fixes the following bugs. For a complete list of bugs fixed, see the repo's CHANGELOG.md.

- **Cache:** Fixed a bug where a corrupted or unreadable cache file could cause an unhandled exception in `FileHandler::getItem()`. Applications using the file cache should no longer hit that unhandled exception in this situation.
- **Commands:** Fixed a bug in `make:test` where it would always error on Windows. Windows developers generating tests with this command should now be able to run it without that error.
- **Commands:** Fixed a bug in `make:test` where the generated test file would not end with `Test.php`. Generated files now carry the expected suffix.
- **Commands:** Fixed a bug in `make:test` where the input prompt would display three times after not entering a class name.
- **CURLRequest:** Fixed a bug where intermediate HTTP responses were not properly removed from the response chain in certain scenarios, causing incorrect status codes and headers to be returned instead of the final response. If you have seen unexpected status codes or headers from `CURLRequest`, this fix may be relevant to your case.
- **Database:** Fixed a bug where `when()` and `whenNot()` in `ConditionalTrait` incorrectly evaluated certain falsy values, such as `[]`, `0`, `0.0`, and `'0'`, as truthy, causing callbacks to be executed unexpectedly. These methods now cast the condition to a boolean using `(bool)`, ensuring consistent behavior with PHP's native truthiness. Check any conditional query logic that passes such values, since callbacks may now run, or not run, differently than before.
- **Database:** Fixed an encapsulation violation in `BasePreparedQuery` when accessing the protected `BaseConnection::transStatus` property.
- **DownloadResponse:** Fixed a bug where filename parameters were missing from `Content-Disposition` headers when using inline disposition, causing browsers to use the last URL segment for filenames instead of the intended filename. Inline downloads should now present the intended filename.
- **Email:** Fixed a bug where `Email::getHostname()` failed to use `$_SERVER['SERVER_ADDR']` when `$_SERVER['SERVER_NAME']` was not set.
- **Security:** Fixed a bug where the `sanitize_filename()` function from the Security helper would throw an error when used in CLI requests. Together with the new second parameter mentioned above, this makes the helper function the one to use in both web and CLI contexts.
- **Session:** Fixed a bug where using the `DatabaseHandler` with an unsupported database driver, such as SQLSRV, OCI8, or SQLite3, did not throw an appropriate error. Misconfiguration in this area should now surface as an error instead of passing silently.
- **SiteURI:** Fixed a bug in `SiteURIFactory::parseRequestURI()` where serving the app from a subfolder using `mod_rewrite` while preserving the `index.php` file would cause incorrect route path detection.
- **SiteURI:** Fixed a bug in `SiteURIFactory::parseRequestURI()` where folder names containing multibyte (non-ASCII) characters were not correctly resolved when the application was served from a subfolder. If your deployment uses a subfolder, especially one with non-ASCII characters in its name, retest your routing after updating.
- **URI:** Fixed a bug in `URI::getAuthority()` where schemes without defined default ports, like `rtsp://`, would cause issues due to missing array key handling.

## How to update and what to check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, we recommend checking the following, based on the changes in this release:

- If you use the ImageMagick Handler, confirm the update is in place and review advisory GHSA-9952-gv64-x94c.
- Search for `Security::sanitizeFilename()` and `SecurityInterface::sanitizeFilename()` usage, move to `sanitize_filename()` where directed, and test it in CLI requests as well as with relative paths if they matter to your application.
- Retest conditional query logic using `when()` and `whenNot()` with falsy values such as `[]`, `0`, `0.0`, and `'0'`.
- On Windows, run `make:test` and confirm the generated file ends with `Test.php`; also check `CURLRequest` status codes and headers, inline `DownloadResponse` filenames, and email hostname behavior when `$_SERVER['SERVER_NAME']` is not set.
- If you use the session `DatabaseHandler`, confirm your database driver is supported, since unsupported drivers such as SQLSRV, OCI8, and SQLite3 now produce an appropriate error. If you serve the app from a subfolder, retest route detection, and if you build authorities for schemes like `rtsp://`, verify `URI::getAuthority()` behaves as expected.

## Sources

- [CodeIgniter 4.6.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.2.html)
