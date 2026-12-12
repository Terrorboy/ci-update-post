---
layout: post
title: "CodeIgniter 4.5.8 Released: Header Validation Security Fix and Bug Fixes"
date: 2025-01-19
categories: [codeigniter]
tags: [codeigniter, php, release, "4.5.8"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.5.8 was released on January 19, 2025. This release includes a security fix for the validation of header names and values, along with bug fixes related to the database layer and CSRF token validation.

## Security fix

- **Header:** Validation of the header name and value was fixed. See the security advisory GHSA-x5mq-jjr3-vmx6 for more information. If your application sets headers directly, it is worth reviewing that advisory first.

## Bug fixes

- **Database:** Fixed a bug where `Builder::affectedRows()` threw an error when the previous query call had failed in the Postgre and SQLSRV drivers.
- **Security:** Fixed a bug where CSRF token validation could fail on malformed input, causing a generic HTTP 500 status code instead of handling the input gracefully.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to update

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Review security advisory GHSA-x5mq-jjr3-vmx6 and make sure the header names and values your application sets pass the fixed validation.
- Confirm that requests containing a malformed CSRF token are handled gracefully rather than resulting in a generic HTTP 500 error.
- If you use the Postgre or SQLSRV driver, verify any code path that calls `Builder::affectedRows()` after a failed query call.

## Sources

- [CodeIgniter 4.5.8 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.5.8)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.5.8.html)
