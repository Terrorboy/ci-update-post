---
layout: post
title: "CodeIgniter 4.4.6 Released"
date: 2024-02-24
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.6 was released on February 24, 2024. This version includes a breaking change to how `Time::createFromTimestamp()` handles timezones, along with bug fixes for the Redis session handler, SQLite3 Forge, and CSP.

## Breaking Change to Check

- **`Time::createFromTimestamp()`**: A bug that caused this method to return a `Time` instance with a timezone of UTC has been fixed. Starting with this version, when you do not specify a timezone, a `Time` instance with the app's timezone is returned by default. If any of your code assumed UTC, its behavior may change, so it is worth reviewing those calls.

## Bug Fixes

- **Session**: Fixed a bug in the Redis session handler that caused locking to fail and the session data to be cleared.
- **DB Forge**: Fixed a bug in SQLite3 Forge that caused `Forge::modifyColumn()` to incorrectly modify table definitions.
- **CSP**: Fixed a bug where CSP blocked some elements in the Debug Toolbar.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to Update and What to Check

Update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Look for calls to `Time::createFromTimestamp()` that do not specify a timezone, and confirm they behave correctly with the app's timezone rather than UTC.
- If you use the Redis session handler, confirm that session locking works and session data is no longer cleared.
- If you use `Forge::modifyColumn()` with SQLite3, confirm that table definitions are modified as intended.
- If you use CSP together with the Debug Toolbar, confirm that elements in the toolbar are no longer blocked.

## Sources

- [CodeIgniter 4.4.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.6.html)
