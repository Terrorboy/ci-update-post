---
layout: post
title: "CodeIgniter 4.4.7 Released: Security Fixes and URI Security"
date: 2024-03-29
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.7 was released on March 29, 2024. This release fixes a DoS vulnerability in the Language class, adds a URI Security check, and corrects URL decoding for URI paths processed by Filters. It also fixes `Time::difference()` behavior around Daylight Saving Time (DST), so applications that compare dates should verify their results after updating.

## Security Fixes

- **Language:** A DoS vulnerability in the Language class has been fixed. See security advisory GHSA-39fp-mqmm-gxj6 for more information.
- **URI Security:** A feature has been added to check that URIs do not contain disallowed strings. This check is equivalent to the URI Security found in CodeIgniter 3. It is enabled by default, but users who are upgrading need to add a setting to enable it.
- **Filters:** A bug where URI paths processed by Filters were not URL-decoded has been fixed.

URI Security deserves particular attention during an upgrade: updating the framework alone is not enough for existing applications, because the setting needed to enable the check must also be added.

## Breaking Change

- **Time::difference():** In previous versions, comparing dates with `Time::difference()` could return unexpected results if the comparison included a day whose length differed from 24 hours because of DST. This bug has been fixed.

As a result, date comparisons spanning a DST transition may now produce different results from earlier versions. If your application relies on `Time::difference()` in those cases, review the relevant tests and any displayed or calculated values.

## Bug Fixes

For the complete list of bugs fixed in this release, see the repository's CHANGELOG.md.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- If you upgraded from an earlier version, confirm that you have added the setting required to enable URI Security.
- Test that valid URIs continue to work and that URIs containing disallowed strings are checked as intended.
- If your Filters handle URL-encoded paths, verify that those paths are now processed after URL decoding.
- Review any use of `Time::difference()` involving days affected by DST, where the day is not 24 hours long.
- Read CHANGELOG.md for the full list of bug fixes and check whether any of them affect your application.

## Sources

- [CodeIgniter 4.4.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.7.html)
