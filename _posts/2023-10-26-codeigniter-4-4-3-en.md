---
layout: post
title: "CodeIgniter 4.4.3 Released: Security Fix for Detailed Error Reports in Production"
date: 2023-10-26
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.3 was released on October 26, 2023. The release notes cover a security fix for detailed error reports being displayed in a production environment, along with a correction to the event documentation in the UserGuide.

## Security Fix

- An issue where a detailed error report was displayed in a production environment has been fixed. See the security advisory `GHSA-hwxf-qxj7-7rfj` for more information.

## Bug Fixes

- **UserGuide**: The descriptions of `pre_system` and `post_system` in Event Points have been fixed.
- See the repository's `CHANGELOG.md` for the complete list of bugs fixed.

## How to Update and What to Check Afterwards

Because this release includes a security fix, it is worth applying it to production applications as soon as practical.

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Confirm that detailed error reports are not displayed in your production environment.
- Review the security advisory `GHSA-hwxf-qxj7-7rfj`.
- If you use `pre_system` or `post_system`, re-check the corrected Event Points descriptions in the UserGuide.
- Consult the repository's `CHANGELOG.md` for the complete list of bug fixes.

## Sources

- [CodeIgniter 4.4.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.3.html)
