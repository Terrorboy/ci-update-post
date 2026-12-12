---
layout: post
title: "CodeIgniter 4.0.1 Released: Fix for the Kint Version Issue"
date: 2020-02-24
categories: [codeigniter]
tags: [codeigniter, php, release, "4.0.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.0.1 was released on February 24, 2020. This is a bugfix release.

## Bug fix

This release fixes an issue where the correct version of Kint was not being included in repository releases.

- Fixed the issue with `/appstarter` repository releases not getting the correct version of Kint.
- Fixed the same Kint version issue in `/framework` repository releases.

## How to update

You can update an existing project with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check that the correct version of Kint is installed in your project. This is especially worth verifying if your project was set up from an `/appstarter` or `/framework` release.

## Sources

- [CodeIgniter 4.0.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.0.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.0.1.html)
