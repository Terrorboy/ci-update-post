---
layout: post
title: "CodeIgniter 4.4.1 Released: Fixes for Auto Routing Legacy and FeatureTest"
date: 2023-09-05
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.1 was released on September 5, 2023. The release notes cover bug fixes for Auto Routing Legacy and FeatureTest.

## Bug Fixes

- **AutoRouting Legacy:** Fixed a bug where Auto Routing Legacy did not work.
- **FeatureTest:** Fixed a bug where FeatureTest could cause risky tests.
- **FeatureTest:** Fixed a bug where FeatureTest failed when `forceGlobalSecureRequests` was `true`.

For a complete list of the bugs fixed, see the repository's `CHANGELOG.md`.

## How to Update

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, check that routes relying on Auto Routing Legacy work as expected. It is also worth re-running your FeatureTest suite to confirm that it no longer produces risky tests, and that tests pass with `forceGlobalSecureRequests` set to `true` if you use that setting.

## Sources

- [CodeIgniter 4.4.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.1.html)
