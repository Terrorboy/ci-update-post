---
layout: post
title: "CodeIgniter 4.7.7 Released: Thirteen Security Fixes and Behavior Changes to Check"
date: 2026-12-06
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.7.7 was released on December 6, 2026, and security is clearly the focus of this release. It addresses thirteen security advisories across the database, email, HTTP, routing, session, and validation components, and some fixes can change how existing applications behave. There are also many ordinary bug fixes, so it is worth reviewing the changes below before updating.

## Security fixes

- **Database — `deleteBatch()` (GHSA-844g-vp44-q5q7):** Fixed a SQL injection vulnerability when an inline WHERE value built with `$db->escape()` contained the internal `{: _table_:}` marker. Batch data now replaces only the builder's own marker, leaving escaped WHERE values intact. Ordinary bound conditions such as `where('col', $value)` were not affected. This addresses a remaining variant of GHSA-25rf-99hr-7pmr.
- **Database — positional bindings (GHSA-fwrw-3m6c-cwjh):** The shared binder could mistake a `?` inside a quoted SQL value for a placeholder and leave the intended placeholder untouched, allowing part of a bound value to become SQL syntax. This was reproduced on MySQL with a backslash-escaped apostrophe and on SQLite with double-quoted string literals enabled. Positional binds now handle quoted strings, quoted identifiers, and comments in the same SQL-aware way as named binds.
- **Email — SMTP command injection (GHSA-pvrx-9g2r-72cc):** Attacker-controlled To, Cc, or Bcc addresses containing carriage returns or line feeds could inject SMTP commands. `send()` now rejects such recipients before connecting, regardless of `$validate`, and `sendCommand()` also rejects line breaks in SMTP envelope addresses.
- **Email and Validation — IDN conversion (GHSA-9mvf-vfhw-368r):** Fixed a denial-of-service vulnerability in the IDN conversion used by `Email::isValidEmail()`, shell-safe sender validation, `valid_email`, and `valid_emails`. Addresses longer than 254 Unicode characters are rejected before conversion. The limit counts characters rather than bytes, so some internationalized addresses longer than 254 bytes remain valid.
- **HTTP — double decoding of URI paths (GHSA-r6ww-xrh2-fhv4):** A double-encoded path could bypass dot-segment normalization, reach a handler as `../`, or match a route that an earlier URL-based access rule did not recognize. Remaining percent signs are now encoded after URI normalization so the router cannot decode them into new path characters. The same protection applies when `Config\App::$uriProtocol` uses the already-decoded `PATH_INFO` value. Review any intentionally double-encoded route paths.
- **HTTP/Filters/Security — non-uppercase methods (GHSA-rfhq-c8m5-9pcq):** Routing already treated methods such as `post` as `POST`, but method-specific filters and CSRF verification compared the original method case-sensitively. Those checks now use the uppercase method. `IncomingRequest::is()` and automatic redirect status selection also recognize non-uppercase methods, and for non-JSON, non-multipart requests, `Validation::withRequest()` selects raw input for non-uppercase `PUT`, `PATCH`, and `DELETE`.
- **Request — client IP spoofing (GHSA-q5rv-ww9h-ff7h):** Fixed spoofing in `getIPAddress()` when a trusted reverse proxy appends to a client-supplied IP header. Comma-separated lists are now read from right to left, stopping at the first address that is not a proxy trusted for the same header. Invalid entries encountered during traversal cause the header to be ignored rather than exposing an attacker-supplied prefix.
- **Router — Auto Routing (Improved) bypasses (GHSA-pjqh-8mjx-prv5):** A controller used in defined routes is now protected from Auto Routing (Improved) even when its route is registered with `add()` or `map()`, limited to another hostname or subdomain, overwritten by another definition, declared in an `environment()` callback for another environment, or registered after the router was created. Loaded class aliases and named controller methods passed as closures, such as `$controller->index(...)` or `Closure::fromCallable()`, are also recognized.
- **Session — FileHandler race and session IDs (GHSA-364h-j8x6-x34x):** Fixed a race that could leave trailing data in a session file and, where applications store attacker-controlled input in sessions, allow session forgery. Built-in handlers now validate client-supplied session IDs, making the existing strict-mode setting effective.
- **URL Helper — `auto_link()` XSS (GHSA-v2qp-3j3v-5gm5):** Matched URLs are now escaped in both the link destination and displayed text, and the `javascript`, `vbscript`, and `data` schemes are no longer linked. HTML tags and comments are left unchanged, and e-mail replacement no longer processes generated URL links.
- **Validation — `numeric` and `decimal` rules (GHSA-xvgh-pg9q-6xg7):** Long digit strings followed by invalid input could cause excessive CPU usage through quadratic regex backtracking. That denial-of-service vulnerability is fixed.
- **Validation — wildcard rules (GHSA-c588-m3r4-fr4j):** Values under empty array keys, keys containing dots, and array-valued leaves are now validated before `getValidated()` includes them. Previously, one valid element could let a request pass while another element was returned unchecked, which matters for bulk endpoints that process every returned element. A top-level `*` rule now checks every input field. Wildcard error keys escape dots and backslashes within array keys, so check code that maps errors to form fields.
- **View Parser — escaping-context leak (GHSA-5pj5-5pv5-6237):** Reusing a Parser instance and replacing a value through `setData()` or `setVar()` without a context no longer inherits a previous raw context that could render untrusted data without HTML escaping. Raw contexts no longer leak to different values, same-named values inside loop rows, or temporary `$saveData = false` contexts, and `resetData()` clears stored contexts while preserving pending data.

## Breaking changes

- **Cache:** `FileHandler::validateKey()` now rejects `/`, backslashes, and null bytes in the cache item file name, independently of `Config\Cache::$reservedCharacters`. A cache key can therefore no longer point outside the cache directory when that setting is relaxed.
- **Request:** To recover the original client address behind multiple proxies, register every trusted intermediate proxy that maintains the selected header in `Config\App::$proxyIPs`. Otherwise, `getIPAddress()` stops at an unregistered proxy and returns its address.
- **Router:** With Auto Routing (Improved) enabled, `environment()` callbacks for other environments now run when controllers used in defined routes are collected—for example, when an automatically routed request is checked or `php spark routes` is run. Their routes are still not registered.
- **Session:** Built-in handlers now reject client-supplied session IDs that do not exist in their storage.

## Other changes and deprecations

- **Session:** Defensive escaping was added for session lock arguments in `PostgreHandler`, preserving the existing locking behavior.
- **Message Changes:** The `HTTP.invalidFileName` language string was added.
- **Filters:** `CodeIgniter\Filters\Filters::$modules` and the `$modules` constructor parameter are now marked as deprecated since v4.4.2, completing the deprecation of Filters auto-discovery. Only that feature uses them.
- **Modules:** The `filters` entry in `Config\Modules::$aliases` is likewise part of the Filters auto-discovery deprecated since v4.4.2 and is not needed once it is removed.

## Bug fixes

Notable fixes include the following:

- **API and Cache:** `ResponseTrait::paginate()` no longer returns HTTP 500 errors with a Query Builder and a very large page number or `$perPage = 0`. `PredisHandler::increment()` and `PredisHandler::decrement()` now update `'__ci_value'` instead of the unused `'data'` hash field, so `get()` no longer returns stale counter values.
- **CORS and Debug Toolbar:** `Cors::hasResponseHeaders()` no longer produces false positives by matching header substrings, and `History::setFiles()` no longer emits a PHP warning when a debugbar history file has already been removed.
- **Database:** `BaseConnection::prepare()` now resets pretend mode when its closure throws, and `Database\Config::cleanupForWorkerMode()` no longer loops indefinitely when `transRollback()` fails, throws, or does not change the transaction depth; a connection whose rollback fails is closed so its transaction cannot reach the next request. Identifier escaping was also fixed across Postgre, OCI8, SQLSRV, and SQLite3 Forge and connection code, and `MySQLi\Connection::error()` no longer returns another connection's connect error.
- **Helpers:** Fixes cover `array_flatten_with_dots()` renumbering numeric keys, edge cases in `ellipsize()` and `excerpt()`, escaping of the `$action` value in `form_open()`, and a trailing comma from `format_number()` with `$precision = 0` in locales using a comma decimal separator. `parse_subdomain()` now handles hostnames with ports more correctly, and `sanitize_filename()` and `CodeIgniter\Security\Security::sanitizeFilename()` no longer preserve leading forward slashes for relative paths. `plural()` and `singular()` also support more words ending in `ix` or `ex`, including `apex`, `appendix`, `codex`, `cortex`, `latex`, `murex`, and `vortex`.

## Updating and what to check

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check your proxy configuration first if you rely on client IP addresses: every trusted intermediate proxy should be present in `Config\App::$proxyIPs`. Test session flows that create or pass session IDs, cache keys that might contain directory separators, and email flows with unusual recipient or internationalized addresses. Also exercise wildcard validation and bulk endpoints, validation error-key mapping, double-encoded paths, filters and CSRF protection with non-uppercase methods, and Auto Routing (Improved) together with any side effects in `environment()` callbacks. Given the breadth of the security fixes, plan the update once those checks are done.

## Sources

- [CodeIgniter 4.7.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.7.html)
