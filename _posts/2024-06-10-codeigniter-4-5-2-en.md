---
layout: post
title: "CodeIgniter 4.5.2 Released"
date: 2024-06-10
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter4 4.5.2 was released on June 10, 2024. The release notes cover a message change and point readers to the full list of bug fixes.

## Message Changes

- Added the `Security.insecureCookie` message.

## Bug Fixes

- See the repository's `CHANGELOG.md` for the complete list of bugs fixed. The release notes do not list the individual fixes separately.

## Updating

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, review the bug fixes in `CHANGELOG.md` and test any areas of your application related to those changes. If the `Security.insecureCookie` message appears in any of your application's screens or flows, also check that the new message is displayed as intended.

## Sources

- [CodeIgniter 4.5.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.2.html)
