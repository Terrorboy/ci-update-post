---
layout: post
title: "CodeIgniter 4.2.3 Released"
date: 2022-08-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.3 was released on August 6, 2022. This release includes an enhancement related to handling CSRF tokens, while the full list of bug fixes is available in the repository changelog.

## Enhancements

- `Security::generateHash()` is now public. When `Config\Security::$regenerate` is `false`, you can use it to regenerate the CSRF token manually.

With automatic regeneration turned off, your application needs to control when a new token is generated. This change lets you do that through a public method.

## Bugs Fixed

- See the repo's `CHANGELOG_4.2.md` for a complete list of bugs fixed.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, review the bug fixes listed in `CHANGELOG_4.2.md` and check that the affected behavior works as expected in your application. If you set `Config\Security::$regenerate` to `false`, also verify your manual CSRF token regeneration flow using `Security::generateHash()`.

## Sources

- [CodeIgniter 4.2.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.3.html)
