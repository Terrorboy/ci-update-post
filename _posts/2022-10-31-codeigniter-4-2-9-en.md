---
layout: post
title: "CodeIgniter 4.2.9 Hotfix Release: PHPUnit Error Fixed"
date: 2022-10-31
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.9"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.9 was released on October 30, 2022. This is a hotfix release to fix PHPUnit errors in 4.2.8, with no other content changes.

## Bugs Fixed

- Fixed a bug that caused `PHP Fatal error: Trait "Nexus\PHPUnit\Extension\Expeditable" not found` when running PHPUnit.

See the repo's `CHANGELOG_4.2.md` for a complete list of bugs fixed.

## How to Update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, run PHPUnit again and confirm that the fatal error above no longer occurs. Since this release contains no other content changes, that PHPUnit check is the main thing to verify.

## Sources

- [CodeIgniter 4.2.9 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.9)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.9.html)
