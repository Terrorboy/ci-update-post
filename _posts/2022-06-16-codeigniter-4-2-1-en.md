---
layout: post
title: "CodeIgniter 4.2.1 Released: MIME Extension Guessing and get_cookie() Behavior Changes"
date: 2022-06-16
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.1"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter4 4.2.1 was released on June 16, 2022. The key points in these release notes are the two behavior changes listed under BREAKING. Both file extension guessing and the way `get_cookie()` selects a cookie have changed, so if you rely on either, it is worth checking the results before and after updating.

## Behavior Changes

- **Guessing the file extension from the MIME type:** Handling has changed when the proposed extension is not valid. Previously, guessing would terminate early and return `null`. Now, if a proposed extension is given and is invalid, MIME guessing continues checking using the mapping of extensions to MIME types.
- **`get_cookie()` with prefixed cookies:** If there is a cookie with a prefixed name and a cookie with the same name without a prefix, the previous `get_cookie()` had the tricky behavior of returning the cookie without the prefix. This has now been fixed as a bug. See the Upgrading guide for details.

## Bugs Fixed

- For a complete list of bugs fixed, see the repo's `CHANGELOG_4.2.md`.

## How to Update and What to Check

You can update with the following command:

```bash
composer update codeigniter4/framework
```

After updating, please check the following:

- If your code passes an invalid proposed extension, verify that guessing no longer returns `null` immediately but continues using the extension-to-MIME-type mapping, and that the result matches what your application expects.
- If prefixed and unprefixed cookies with the same name can coexist, verify the value returned by `get_cookie()` and review the details in the Upgrading guide.

## Sources

- [CodeIgniter 4.2.1 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.1)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.1.html)
