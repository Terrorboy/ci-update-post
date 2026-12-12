---
layout: post
title: "CodeIgniter 4.1.3 Released: New File Helper Functions and Key Bug Fixes"
date: 2021-06-05
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.3 was released on June 6, 2021. This release adds new functions to the File Helper and tooling for identifying slow tests, improves environment detection, and fixes bugs affecting `CURLRequest`, CLI detection, Cookie construction, and SQLite3's Forge class.

## Enhancements

- **New File Helper functions:** The File Helper now includes `directory_mirror()` and `same_file()`. If you already rely on the File Helper for file-related work, these two functions are now available to you.
- **Slow test identification:** NexusPHP's Tachycardia has been implemented to help identify slow tests, which should make it easier to track down what is making a test run take longer.
- **New `$ttl` Cache option:** A new `$ttl` option has been added to the Cache config for future use. Since the release notes describe it as being for future use, treat it as preparation for upcoming changes rather than assuming it changes current behavior.

## Changes

- **MySQL 8.0 in the test matrix:** MySQL 8.0 has been added to the test matrix.
- **Improved environment detection:** Environment detection from `$_SERVER` has been improved. If your setup depends on server variables to determine the running environment, it is worth confirming that detection still gives the expected result after updating.
- **Code quality improvements:** Numerous sweeping code improvements were made via Rector and analysis.

## Bugs Fixed

- **`CURLRequest` URI handling:** Fixed a bug where `CURLRequest` would try to use a project URI instead of its base.
- **CLI detection under cgi-fcgi:** Fixed a bug where CLI mode was not detected under cgi-fcgi.
- **Cookie construction:** Fixed a logic bug in Cookie construction.
- **SQLite3 Forge:** Fixed numerous issues in SQLite3's Forge class related to an incorrect attribute name.

See the repo's `CHANGELOG_4.1.md` for a complete list of bugs fixed.

## How to Update and What to Check

You can update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the areas touched by this release:

- If you use `CURLRequest`, confirm that requests are built from the intended base URI.
- If you run under cgi-fcgi, verify that CLI mode is now detected correctly.
- Review code that constructs Cookies to make sure it behaves as intended.
- If you use SQLite3's Forge class, confirm that the related operations work as expected.
- If your configuration relies on environment detection from `$_SERVER`, check that the detected environment is correct in each of your setups.

## Sources

- [CodeIgniter 4.1.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.3.html)
