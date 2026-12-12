---
layout: post
title: "CodeIgniter 4.4.5 Released — updateBatch() Bug Fixed on PostgreSQL"
date: 2024-01-27
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.5 was released on January 27, 2024. The release notes highlight a QueryBuilder bug fix for PostgreSQL environments.

## Bug Fixes

- **QueryBuilder**: Fixed a bug where the `updateBatch()` method did not work due to type errors on PostgreSQL.

If your application uses PostgreSQL and calls `updateBatch()`, this fix may be directly relevant to you. For the complete list of bugs fixed, see the repository's `CHANGELOG.md`.

## How to Update

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check that the code paths using `updateBatch()` work correctly against PostgreSQL. In particular, if you previously ran into type errors, rerun the same operation under the same conditions to verify the result.

## Sources

- [CodeIgniter 4.4.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.5.html)
