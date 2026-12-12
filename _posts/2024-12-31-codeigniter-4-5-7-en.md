---
layout: post
title: "CodeIgniter 4.5.7 Released"
date: 2024-12-31
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.7 was released on December 31, 2024, with fixes for two bugs.

## Bugs Fixed

- **Common**: Fixed a bug where the `helper()` method could throw a `FileNotFoundException` for a valid namespaced helper.
- **Forge**: Fixed an issue where SQLite3's Forge always returned `false` when calling `dropColumn()`.

See the repository's `CHANGELOG.md` for the complete list of bugs fixed.

## How to Update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check any code that loads a namespaced helper through `helper()`. If you use SQLite3, also verify any code that relies on the return value of Forge's `dropColumn()`.

## Sources

- [CodeIgniter 4.5.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.7.html)
