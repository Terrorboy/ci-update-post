---
layout: post
title: "CodeIgniter 4.0.2 Released: Fix for appstarter Crashing from the cli"
date: 2020-02-25
categories: [codeigniter]
tags: [codeigniter, php, release, "4.0.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.0.2 was released on February 25, 2020. The release notes describe a bugfix for a crash affecting appstarter usage from the cli.

## Bug Fix

- Fixed the crash so that appstarter can be used from the cli.

## How to Update

Update an existing project with Composer:

```bash
composer update codeigniter4/framework
```

After updating, run appstarter from the cli in the way you normally would and confirm that it no longer crashes.

## Sources

- [CodeIgniter 4.0.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.0.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.0.2.html)
