---
layout: post
title: "CodeIgniter 4.6.1 Released — Bug Fixes and Cache Deprecations"
date: 2025-05-02
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.6.1 was released on May 2, 2025. This release adds MIME types for the `stl` extension, deprecates four `FileHandler` methods in the Cache component, and fixes a series of bugs spanning HTTP requests, CORS handling, databases, logging, sessions, and the Debug Toolbar. If your application touches any of these areas, it is worth reviewing the items below before you update.

## Changes

- **Mimes**: The `model/stl` and `application/octet-stream` MIME types have been added for the `stl` extension in the `Config\Mimes` class. If you handle uploads or MIME type validation for `stl` files, check how these two newly added types fit into your existing validation flow.

## Deprecations

Four methods on the Cache component's `FileHandler` are now deprecated, each with a named replacement. If your code calls any of them directly, use the mapping below to plan the switch.

- `FileHandler::writeFile()` — use `write_file()` instead.
- `FileHandler::deleteFiles()` — use `delete_files()` instead.
- `FileHandler::getDirFileInfo()` — use `get_dir_file_info()` instead.
- `FileHandler::getFileInfo()` — use `get_file_info()` instead.

Searching your project for these method names now will give you a clear picture of how much code is affected before you move to a later version.

## Bugs Fixed

The following bugs are fixed in this release:

- **CURLRequest**: Fixed an issue where multiple header sections appeared in the CURL response body when the target server issued multiple redirects. If you call external servers that redirect repeatedly and then parse the response body, verify that the response comes back in the shape you expect after updating.
- **Cors**: Fixed a bug in the Cors filter that caused the appropriate headers to not be added when another filter returned a response object in the before filter. This is most relevant if you combine the Cors filter with another filter that returns a response during the before stage.
- **Database**: Fixed a bug in the Postgre and SQLite3 handlers where composite unique keys were not fully taken into account for upsert type queries. If your upserts rely on a composite unique key, it is worth re-checking that behavior.
- **Database**: Fixed a bug in the OCI8 and SQLSRV drivers where `getVersion()` returned an empty string when the database connection was not yet established.
- **Logger**: Fixed a bug where the `{line}` variable could not be used without also specifying the `{file}` variable when logging a message. A log format that uses `{line}` on its own should now work as intended.
- **Session**: Fixed a bug where `Session::markAsTempdata()` would give the wrong TTL when array data was supplied to `Session::setTempdata()`. Check any code that sets tempdata as an array and depends on when it expires.
- **Toolbar**: Fixed a bug where setting `maxHistory` to `0` produced a JavaScript error in the Debug Toolbar.
- **Toolbar**: Fixed a bug where setting `maxHistory` to `0` prevented log files from being properly cleared.

See the repo's `CHANGELOG.md` for the complete list of bugs fixed.

## Updating and What to Check Afterwards

You can update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, work through the checks that correspond to the changes above:

- Search your project for calls to `FileHandler::writeFile()`, `FileHandler::deleteFiles()`, `FileHandler::getDirFileInfo()`, and `FileHandler::getFileInfo()`, and plan to replace them with `write_file()`, `delete_files()`, `get_dir_file_info()`, and `get_file_info()` respectively.
- If you handle `stl` files, confirm how the added `model/stl` and `application/octet-stream` types affect your validation logic.
- If you make `CURLRequest` calls that follow multiple redirects, confirm the response body is returned correctly; likewise, on routes where another filter returns a response object in the before filter alongside the Cors filter, confirm the appropriate headers are now added.
- If you run upsert queries against composite unique keys on Postgre or SQLite3, or call `getVersion()` on OCI8 or SQLSRV before a connection is established, verify both behaviors.
- Check log formats that use `{line}` without `{file}`, and check the TTL when array data is passed to `Session::setTempdata()`.
- If you run the Debug Toolbar with `maxHistory` set to `0`, confirm it works without a JavaScript error and that log files are properly cleared.

Where any of these items apply to your application, test those paths first and then roll out the update.

## Sources

- [CodeIgniter 4.6.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.1.html)
