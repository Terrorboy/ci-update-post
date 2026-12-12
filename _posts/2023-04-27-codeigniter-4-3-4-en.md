---
layout: post
title: "CodeIgniter 4.3.4 Released — Redirect Status Codes and Forge::modifyColumn() Behavior Changes"
date: 2023-04-27
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.4 was released on April 27, 2023. This version changes how redirect status codes and `Forge::modifyColumn()` behave, so it is worth checking how your application uses both before updating. It also deprecates some `random_string()` types in the Text Helper and fixes a bug in `CURLRequest`.

## Behavior Changes to Watch

### Redirect status codes

In previous versions, a bug could change the status code of the actual redirect response when HTTP/1.1 or later was used, even if you had specified a status code.

- For example, on a GET request, 302 could change to 307.
- On a POST request, 307 and 302 could change to 303.
- Starting with 4.3.4, if you specify a status code in `redirect`, that code will always be used in the response.
- The default code for GET requests over HTTP/1.1 or later has been corrected from 307 to 302.
- The default code for HEAD and OPTIONS requests over HTTP/1.1 or later has been corrected from 303 to 307.
- `$routes->addRedirect()` specifies 302 by default, so 302 will now always be used when you do not specify a status code. In previous versions, that 302 might have been changed.

If your tests or clients were written around the previously transformed codes, their expectations may need updating. Pay particular attention to redirects with explicit status codes and to routes defined with `$routes->addRedirect()`.

### Forge::modifyColumn()

`$forge->modifyColumn()` has also been fixed. In previous versions, a bug could cause SQLite3/Postgres/SQLSRV to change `NULL` / `NOT NULL` unpredictably.

- The OCI8 driver previously did not change `NULL` / `NOT NULL` when you did not specify the `null` key.
- Now, in all database drivers, `$forge->modifyColumn()` always sets `NULL` when you do not specify the `null` key.
- Because the resulting `NULL` / `NOT NULL` change may still be unexpected, specifying the `null` key every time is recommended.

If your migrations modify columns, making the intended constraint explicit in code with the `null` key is the safer approach.

## Deprecations

- The `basic`, `md5`, and `sha1` types of the Text Helper's `random_string()` are deprecated.
- These types are not cryptographically secure.

Search your codebase for uses of these types and plan to replace them with an approach appropriate for how the generated strings are used.

## Bug Fixes

- `CURLRequest`: Fixed a bug where the response class was shared between requests.

See the repo's `CHANGELOG.md` for the complete list of bugs fixed.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- **Redirects:** Confirm that redirects with an explicit status code return exactly that code. Also verify the corrected defaults: 302 for GET requests and 307 for HEAD and OPTIONS requests over HTTP/1.1 or later.
- **Route redirects:** Confirm that `$routes->addRedirect()` uses 302 when no status code is specified.
- **Migrations:** Make sure every migration using `$forge->modifyColumn()` specifies the `null` key, and verify that the resulting schema has the intended `NULL` / `NOT NULL` constraint.
- **Deprecated types:** Find any uses of the `basic`, `md5`, and `sha1` types of `random_string()` and plan their replacement.
- **CURLRequest:** If your code makes multiple requests, test that each request's response is handled independently.

The focus of this release is correcting existing behavior rather than adding new features. Because the changes affect redirects and column modification directly, run the relevant tests after updating to confirm that status codes and your schema match what you expect.

## Sources

- [CodeIgniter 4.3.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.4.html)
