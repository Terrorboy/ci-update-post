---
layout: post
title: "CodeIgniter 4.2.6 Released: A Deprecation and Bug Fixes"
date: 2022-09-05
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.6"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.6 was released on September 4, 2022. The release notes are brief, covering one deprecated cookie method and a set of bug fixes.

## Deprecations

- `CodeIgniter\Cookie\Cookie::withNeverExpiring()` is deprecated.

If your application calls this method, it is worth locating those usages as part of your update.

## Bug Fixes

Many bugs were fixed in this release. The fix highlighted in the release notes is:

- An `AssertionError` that occurred when using Validation in CLI (#6452).

For the complete list of bugs fixed, see the repository's `CHANGELOG_4.2.md`.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Whether your code uses `CodeIgniter\Cookie\Cookie::withNeverExpiring()`.
- Any CLI commands or code paths that use Validation, to confirm the `AssertionError` no longer occurs.
- The full list of bug fixes in `CHANGELOG_4.2.md` for anything relevant to your application.

## Sources

- [CodeIgniter 4.2.6 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.6)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.6.html)
