---
layout: post
title: "CodeIgniter 4.2.10 Released: Session PHPDoc Types Fixed"
date: 2022-11-05
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.10"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.10 was released on November 5, 2022. The bug fix called out in the release notes concerns the PHPDoc types in Session.

## Bug Fixes

- Incorrect PHPDoc types in Session have been fixed.

For the complete list of bugs fixed, see the repo's `CHANGELOG_4.2.md`.

## How to Update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, take a look at the code in your application that works with Session. If your editor or static analysis tooling relies on PHPDoc types, check that the type information shown for Session-related code now looks correct, and run your usual application tests as well.

## Sources

- [CodeIgniter 4.2.10 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.10)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.10.html)
