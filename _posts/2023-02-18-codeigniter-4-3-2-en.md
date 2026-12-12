---
layout: post
title: "CodeIgniter 4.3.2 Released: base_url() and uri_string() Behavior Changes and Bug Fixes"
date: 2023-02-18
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.2 was released on February 18, 2023. The changes to check first in this release are the behavior changes to `base_url()` and `uri_string()`. Both fix earlier bugs and bring the behavior in line with CodeIgniter 3, but the release notes mark them as BREAKING. The release also fixes bugs related to QueryBuilder, Session, Autoloader, and Parser.

## Behavior Changes

- **`base_url()`**: The return value when called without an argument has changed. In previous versions, a bug caused it to return the `baseURL` without a trailing slash (`/`), for example `http://localhost:8080`. It now returns the `baseURL` with a trailing slash, matching the behavior of `base_url()` in CodeIgniter 3.
- **`uri_string()`**: The `$relative` parameter has been removed. Due to a bug, the function always returned a path relative to the `baseURL`. In addition, when the `baseURL` itself is accessed, it now returns an empty string (`''`) instead of `/` as in previous versions. This also matches the behavior of `uri_string()` in CodeIgniter 3.

## Bugs Fixed

- **QueryBuilder**: Fixed `where()` generating incorrect SQL when using `RawSql`.
- **QueryBuilder**: Fixed `RawSql` passed to `set()` disappearing without an error.
- **Session**: Fixed being unable to connect to Redis with `RedisHandler` over TLS.
- **Autoloader**: Fixed an issue where a Composer package's namespaces might not be added.
- **Parser**: Fixed `!` not working when the delimiters are changed.
- **UserGuide**: Added missing items to the ChangeLog and the Upgrading Guide v4.3.0.

See the repository's `CHANGELOG.md` for the complete list of bugs fixed.

## Updating and What to Check

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the following in particular:

- Look for code that appends `/` directly to the return value of `base_url()`, or compares it against a string without a trailing slash. The returned value now includes the slash, so it may be duplicated in some places.
- Make sure no calls still pass the `$relative` parameter to `uri_string()`, and check for comparisons that expect `/` when the `baseURL` is accessed. An empty string (`''`) is now returned instead.
- If you use QueryBuilder queries with `RawSql`, Redis sessions over TLS, Composer package namespaces, or Parser with changed delimiters, verify that those parts of your application behave as expected.

## Sources

- [CodeIgniter 4.3.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.2.html)
