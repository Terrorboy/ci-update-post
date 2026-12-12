---
layout: post
title: "CodeIgniter 4.1.0 Released: PHP 7.2 Support Dropped"
date: 2021-02-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.0 was released on January 31, 2021. It is a small release, but it includes changes worth checking before you update, most notably the end of PHP 7.2 support and the removal of `Autoloader::loadLegacy()`.

## Breaking Changes

- Support for the `Autoloader::loadLegacy()` method has been removed as of 4.1.0. It was previously used when migrating non-namespaced classes during the transition to CodeIgniter v4. If your application still relies on it, you will need to address those usages before updating.

## Changes

- Support for PHP 7.2 has been dropped. If your application is still running on PHP 7.2, you will need to upgrade PHP before moving to 4.1.0.

## Deprecations

- The `Model::fillPlaceholders()` method is deprecated. Use `Validation::fillPlaceholders()` instead.

## Bug Fixes

- See the repository's `CHANGELOG_4.1.md` for the complete list of bugs fixed in this release.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Make sure your environment is no longer running PHP 7.2.
- Search your codebase for any remaining calls to `Autoloader::loadLegacy()`.
- Replace any uses of `Model::fillPlaceholders()` with `Validation::fillPlaceholders()`.
- Review `CHANGELOG_4.1.md` for the list of bug fixes and see whether any of them affect your application.

## Sources

- [CodeIgniter 4.1.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.0.html)
