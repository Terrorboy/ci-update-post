---
layout: post
title: "CodeIgniter 4.3.8 Released: Controller Filters except Behavior Fixed"
date: 2023-08-25
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.8"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.8 was released on August 25, 2023. The bug fix highlighted in this release concerns how Controller Filters interpret the `except` option. For the complete list of bugs fixed, see the repo's `CHANGELOG.md`.

## Bug Fixes

- **Controller Filters:** In previous versions, both `['except' => []]` and `['except' => '']` meant "except all". That bug has been fixed, and the two values now behave differently:
  - `['except' => []]` means to exclude nothing.
  - `['except' => '']` means to exclude the `baseURL` only.

In other words, an empty array and an empty string are no longer treated as the same thing. If you use either setting, the scope of the exclusion may change after updating.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, please check the following:

- Search your project configuration for `['except' => []]` or `['except' => '']`.
- If you were relying on the old "except all" behavior, review whether the corrected behavior still matches the exclusion you intended.
- Since an empty array now excludes nothing and an empty string excludes only the `baseURL`, verify that your filters apply where they should and are excluded where they should be.

## Sources

- [CodeIgniter 4.3.8 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.8)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.8.html)
