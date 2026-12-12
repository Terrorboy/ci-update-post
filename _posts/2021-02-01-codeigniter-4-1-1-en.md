---
layout: post
title: "CodeIgniter 4.1.1 Released: Fix for a Framework Download Issue"
date: 2021-02-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.1 was released on February 1, 2021. This is a short release note with a single bug fix listed, related to downloading the framework.

## Bug Fixes

- Fixed an issue where `.gitattributes` was preventing framework downloads.
- This fix was also applied retroactively to 4.0.5 on the framework repo.

For the complete list of bugs fixed, see the repo's `CHANGELOG_4.1.md`.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check that the framework downloads without being blocked, especially if you had run into the `.gitattributes` issue. If you are referring to 4.0.5, note that the same fix was applied retroactively to that version on the framework repo.

## Sources

- [CodeIgniter 4.1.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.1.html)
