---
layout: post
title: "CodeIgniter 4.2.8 Released: Bug Fixes and One Deprecation"
date: 2022-10-31
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.8"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.8 was released on October 30, 2022. The release notes cover one deprecation and four bug fixes. It is a small release, but the fixes touch request data retrieval, database handling, and error handler behavior, so projects using those areas will want to take a look.

## Deprecation

- **Third parameter of `CodeIgniter::handleRequest()`**: The `$returnResponse` parameter is now deprecated. If you call this method directly and pass a third argument, it is worth reviewing that usage now to prepare for future updates.

## Bug Fixes

- **Request data retrieval**: `CodeIgniter\HTTP\IncomingRequest::getPostGet()` and `CodeIgniter\HTTP\IncomingRequest::getGetPost()` did not return values from the other stream when `index` was set to `null`. This has been fixed, so if you call these methods without specifying an index, check that values from both streams now come through as expected.
- **Repeated Postgre `replace()` calls**: Binds were not cleaned up properly when `CodeIgniter\Database\Postgre::replace()` was called multiple times in the same context. Code that runs `replace()` repeatedly within a single process may be affected by this fix.
- **SQLSRV prepared query results**: `CodeIgniter\Database\SQLSRV\PreparedQuery::_getResult()` was returning a bool value instead of the resource. If your project uses SQLSRV, verify that prepared query results are handled correctly.
- **Error handler fallback**: When the callback could not process an error level, the error handler did not pass the error on to PHP's standard error handler. If you use a custom error handling callback, check that error levels it cannot process are now handed over to the standard handler.

For the complete list of bugs fixed, see the repo's `CHANGELOG_4.2.md`.

## How to Update

You can update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the following:

- Whether any `CodeIgniter::handleRequest()` calls pass the third `$returnResponse` argument.
- Code that calls `getPostGet()` or `getGetPost()` with `index` set to `null`, and the values those calls return.
- Flows that call Postgre `replace()` multiple times in the same context, if you use Postgre.
- Prepared query execution and result handling, if you use SQLSRV.
- Whether error levels your custom error handler callback cannot process are passed to PHP's standard error handler.

## Sources

- [CodeIgniter 4.2.8 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.8)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.8.html)
