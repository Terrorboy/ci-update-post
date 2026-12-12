---
layout: post
title: "CodeIgniter 4.5.5 Released: auto_link() Regex Fix in the URL Helper"
date: 2024-09-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.5 was released on September 7, 2024. The release notes cover bug fixes, including an item for the URL Helper. For the complete list of bugs fixed, see the repository's `CHANGELOG.md`.

## Bug Fixes

- **URL Helper**: Fixed a bug where the regular expression used in `auto_link()` was outdated. As a result of this fix, the same regular expression as in CodeIgniter 3 is now used.

## How to Update

You can update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the following:

- Review any screens or features that use `auto_link()` and confirm that the converted links still look as expected.
- Since the regular expression now matches the one in CodeIgniter 3, check whether any conversion results differ from before the update.
- If you need the full list of bugs fixed, check the repository's `CHANGELOG.md` as well.

## Sources

- [CodeIgniter 4.5.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.5.html)
