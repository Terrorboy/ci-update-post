---
layout: post
title: "CodeIgniter 4.1.8 Released: XSS Fix in API\\ResponseTrait"
date: 2022-01-24
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.8"]
lang: en
image: /assets/images/codeigniter-update.jpg
---

CodeIgniter 4.1.8 was released on January 24, 2022. The release notes list a single security fix, and it is one to check if your application uses `API\ResponseTrait`.

## Security Fix

- An XSS vulnerability in `API\ResponseTrait` has been fixed. See the Security advisory for more information.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, confirm that version 4.1.8 is installed and test the API endpoints that use `API\ResponseTrait` to make sure their responses still behave as expected. Since this release contains a security fix, it is worth applying promptly if you use that trait.

## Sources

- [CodeIgniter 4.1.8 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.8)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.8.html)
