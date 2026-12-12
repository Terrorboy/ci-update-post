---
layout: post
title: "CodeIgniter 4.5.6 Released: Bug Fixes at a Glance"
date: 2024-12-28
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.6 was released on December 28, 2024. The release notes focus on bug fixes across several areas, including request handling, routing, validation, the database layer, models, and sessions. None of the items is large on its own, but many of them cover edge cases that real applications can run into, so it is worth checking whether any of the affected features appear in your codebase.

## Request, routing, and download response fixes

- **RequestTrait**: Fixed a bug in the `fetchGlobal()` method that did not allow data stored as a list to be handled by numeric key. If you access such data by numeric key, that code path should now behave as expected.
- **Routing**: Fixed a `TypeError` in `str_replace()` that occurred when `Routing::$translateURIDashes` was set to `true` and a route was defined using a closure. This one matters if you combine URI dash translation with closure-based routes.
- **DownloadResponse**: Fixed a bug that prevented custom cache headers from being set. The `setCache()` method can now also be used.
- **DownloadResponse**: Removed the erroneous `"Expires-Disposition"` header. If any of your code inspects download response headers or assumes a particular header is present, it is worth re-checking the response after updating.

## Validation and Parser fixes

- **Validation**: Fixed the `getValidated()` method, which did not return valid data when validation rules used multiple asterisks. If you validate with such rules and then retrieve the result through `getValidated()`, the returned data may change, so run the relevant tests.
- **Validation**: Fixed a bug where complex language strings were not properly handled. If your validation messages rely on complex language strings, check that they are rendered as intended.
- **Parser**: Fixed a bug that caused equal key names to be replaced by the key name defined first. If your templates involve keys with the same name, verify that the replacement output still matches what you expect.

## Database and Model fixes

- **Database**: Fixed the case insensitivity option in the `like()` method when dealing with accented characters. If you run case-insensitive searches over values containing accented characters, confirm that the results now match your expectations.
- **Database**: Fixed a bug that caused the `Postgre\Connection::reconnect()` method to throw an error when the connection had not yet been established. If your code can attempt a reconnect before a connection exists, test that path after updating.
- **Database**: Fixed prepared statements so that binary data is handled correctly. If you pass binary data through prepared statements, verify that values are stored and retrieved accurately.
- **Model**: Fixed a bug that caused `Model::getIdValue()` to not correctly recognize the primary key in an Entity object when a data mapping was used for the primary key. If you combine primary key mapping with entities, check how the primary key value is retrieved.

## Session and CURLRequest fixes

- **Session Library**: The session initialization debug message now uses the correct log type, `"debug"`, instead of `"info"`. If you filter log output by level, this message may now appear in a different place than before.
- **CURLRequest**: Added support for handling proxy responses that use HTTP versions other than 1.1. If your requests go through a proxy, confirm that proxy responses are handled correctly in your environment.

## How to update and what to check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, focus your checks on the areas touched by these fixes:

- Code that handles global data by numeric key, and routes that combine `Routing::$translateURIDashes` with closures.
- Download response cache headers, any use of `setCache()`, and whether anything depended on the removed `"Expires-Disposition"` header.
- The return value of `getValidated()` for rules using multiple asterisks, plus validation messages built from complex language strings.
- `like()` searches involving accented characters, prepared statements carrying binary data, and `Model::getIdValue()` for entities with a mapped primary key.
- Any flow that may call `Postgre\Connection::reconnect()` before a connection is established, and `CURLRequest` requests made through a proxy.
- Your log filtering, if you look for the session initialization message: it is now recorded with the `"debug"` type.

For the complete list of bugs fixed, see the repository's `CHANGELOG.md`.

## Sources

- [CodeIgniter 4.5.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.6.html)
