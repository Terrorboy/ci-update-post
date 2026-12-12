---
layout: post
title: "CodeIgniter 4.1.7 Released: A Breaking Change in get_cookie() Output"
date: 2022-01-10
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.7 was released on January 9, 2022. The main point called out in the release notes is a change to the output of `get_cookie()`. Enhancements, Changes, and Deprecations are all listed as none, while the complete list of bugs fixed is in the repository's `CHANGELOG_4.1.md`.

## Breaking change: `get_cookie()` output

- Because `FILTER_SANITIZE_STRING` has been deprecated since PHP 8.1, the output of `get_cookie()` has changed when `$xssClean` is `true`, which is when it used that filter.
- It now uses `FILTER_SANITIZE_FULL_SPECIAL_CHARS` instead, so check any code that depends on the previous output.
- The release notes also warn that relying on XSS filtering is a bad practice, as it does not prevent XSS attacks perfectly.
- The recommended approach is to use `esc()` with the correct `$context` in your views.

## Everything else in this release

- **Enhancements:** None.
- **Changes:** None.
- **Deprecations:** None.
- **Bugs Fixed:** See the repo's `CHANGELOG_4.1.md` for the complete list.

## How to update and what to check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the following:

- Find calls to `get_cookie()` with `$xssClean` set to `true` and test whether the changed output affects your existing logic.
- Review anywhere you may be relying on XSS filtering alone, since the release notes note that it does not prevent XSS attacks perfectly.
- When outputting values in views, consider using `esc()` with the correct `$context`, as recommended in the release notes.
- Check `CHANGELOG_4.1.md` if you need the full list of bugs fixed.

## Sources

- [CodeIgniter 4.1.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.7.html)
