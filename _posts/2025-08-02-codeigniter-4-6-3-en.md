---
layout: post
title: "CodeIgniter 4.6.3 Released: Email Bug Fixes"
date: 2025-08-02
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.6.3 was released on August 2, 2025. The release notes highlight two bug fixes in the Email component, so they are worth a look if your application builds email attachments or sends mail over SMTP.

## Bug Fixes

- **Email**: Fixed a bug with the CID check when building email attachments.
- **Email**: Fixed a bug with SMTP connection resource validation in the class destructor.

The release notes point to the repository's `CHANGELOG.md` for the complete list of bugs fixed.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check that emails with attachments are built and sent as expected. If you use SMTP, also confirm that sending completes without errors when the mail handling finishes.

## Sources

- [CodeIgniter 4.6.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.3.html)
