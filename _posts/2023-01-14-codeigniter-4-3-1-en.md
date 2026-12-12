---
layout: post
title: "CodeIgniter 4.3.1 Released: Bug Fixes"
date: 2023-01-14
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.1 was released on January 14, 2023. The release notes focus on bug fixes, covering Email Config, Validation, `BaseBuilder::resetQuery()`, and the user guide.

## Bug Fixes

- **Email Config and `.env`**: Some environment variable (`.env`) values were not being reflected in Email Config. If you manage mail settings through your `.env` file, it is worth confirming after the update that those values are now applied as expected.
- **Validation `is_unique` and `is_not_unique`**: A `TypeError` in these two Validation rules has been fixed. If your forms or API inputs rely on either rule, retest those validation paths.
- **`BaseBuilder::resetQuery()`**: An accidental change to this method name has been reverted. If your code works with the query builder directly and calls this method, check that it behaves as expected under its restored name.
- **Float handling in Validation Strict Rules**: Handling of float values has been fixed in the `greater_than`, `greater_than_equal_to`, `less_than`, and `less_than_equal_to` rules. If you validate decimal values with these comparisons, test them including boundary cases.
- **`Config\Exceptions` in the user guide**: A missing instruction for `Config\Exceptions` on PHP 8.2 has been added to the user guide.

For a complete list of the bugs fixed, see the repo's `CHANGELOG.md`.

## How to Update and What to Check

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, verify that values set in `.env` are reflected in Email Config, that `is_unique` and `is_not_unique` validation runs without errors, and that Strict Rules comparisons involving float values return the expected results. Also check any code that uses `BaseBuilder::resetQuery()`, and if you are on PHP 8.2, review the added `Config\Exceptions` instruction in the user guide.

## Sources

- [CodeIgniter 4.3.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.1.html)
