---
layout: post
title: "CodeIgniter 4.4.8 Released: Exception Handler Error View Bug Fixed"
date: 2024-04-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.8"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.8 was released on April 7, 2024. The main change highlighted in this release fixes a bug in which the exception handler displayed the wrong error view file for an exception code, and the change is classified as `BREAKING`.

## Breaking change

- A bug that caused the exception handler to display an incorrect error view file corresponding to the exception code has been fixed.
- To support this fix, a third parameter, `int $statusCode = 500`, has been added to `CodeIgniter\Debug\ExceptionHandler::determineView()`.

## Bug fixes

- See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to update and what to check

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- If your code overrides or directly calls `determineView()`, make sure its signature includes the third parameter, `int $statusCode = 500`.
- Verify that the correct error view file is displayed for the exception codes used by your application.

## Sources

- [CodeIgniter 4.4.8 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.8)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.8.html)
