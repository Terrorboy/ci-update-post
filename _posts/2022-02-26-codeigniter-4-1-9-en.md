---
layout: post
title: "CodeIgniter 4.1.9 Released: Two Security Fixes"
date: 2022-02-26
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.9"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.1.9 was released on February 25, 2022. The release notes cover two security fixes, with a security advisory referenced for each one.

## Security Fixes

- The **Remote CLI Command Execution Vulnerability** was fixed. See the security advisory GHSA-xjp4-6w75-qrj7 for more information.
- The **Cross-Site Request Forgery (CSRF) Protection Bypass Vulnerability** was fixed. See the security advisory GHSA-4v37-24gm-h554 for more information.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, start by reviewing the two advisories, GHSA-xjp4-6w75-qrj7 and GHSA-4v37-24gm-h554. Then test the parts of your application related to these fixes, particularly forms and state-changing requests covered by CSRF protection, as well as any CLI-related workflows. Since this release contains security fixes, verify it in a test environment before deploying it to production.

## Sources

- [CodeIgniter 4.1.9 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.9)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.9.html)
