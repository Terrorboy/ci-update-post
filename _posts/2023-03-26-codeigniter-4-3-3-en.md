---
layout: post
title: "CodeIgniter 4.3.3 Released"
date: 2023-03-26
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.3"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.3 was released on March 26, 2023. This release covers security items for Email and the Text Helper, along with bug fixes for Config and the UserGuide.

## Security

- **Email**: Added missing TLS 1.3 support.
- **Text Helper**: The `random_string()` types `alpha`, `alnum`, `numeric`, and `nozero` are now cryptographically secure.

## Bug fixes

- **Config**: Added the missing `Config\Encryption::$cipher`.
- **UserGuide**: Fixed the sample code for Configuration to Maintain Compatibility with CI3.
- **UserGuide**: Added a missing breaking change in `uri_string()` to the ChangeLog and the Upgrading Guide v4.3.2.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check your Email sending paths in relation to TLS 1.3, along with any code that calls `random_string()` with the `alpha`, `alnum`, `numeric`, or `nozero` types. If you use the encryption configuration, review `Config\Encryption::$cipher` as well. And if you rely on the CI3 compatibility configuration or are updating through v4.3.2, take another look at the corrected sample code and the `uri_string()` breaking change note.

## Sources

- [CodeIgniter 4.3.3 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.3)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.3.html)
