---
layout: post
title: "CodeIgniter 4.5.4 Released: Routing Filter and CURLRequest Bug Fixes"
date: 2024-07-27
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.4 was released on July 27, 2024. The release notes focus on bug fixes, covering how routing filters are merged and a configuration issue in `CURLRequest`.

## Bug Fixes

- **Routing**: Fixed a bug where filters passed to `$routes->group()` were not merged into the filters passed to the routes inside the group. If you combine group-level filters with filters on individual routes, both sets should now be applied together.
- **CURLRequest**: Fixed a bug that prevented using a string for `version` in the config array when making requests. This affected code that specifies `version` as a string.

For the complete list of bugs fixed, see the repository's `CHANGELOG.md`.

## Updating and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the areas touched by these fixes:

- Routes defined inside a `$routes->group()` call where both the group and the inner routes specify filters, to confirm they behave as expected.
- Any `CURLRequest` calls that pass `version` as a string in the config array, to confirm those requests work as intended.

## Sources

- [CodeIgniter 4.5.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.4.html)
