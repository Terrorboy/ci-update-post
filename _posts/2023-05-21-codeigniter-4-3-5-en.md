---
layout: post
title: "CodeIgniter 4.3.5 Released: Validation Placeholder RCE Fix and Session::stop() Deprecation"
date: 2023-05-21
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.5 was released on May 21, 2023. This release fixes a Remote Code Execution vulnerability in Validation placeholders, and also includes changes to the `make:cell` command and View Cells, a deprecation notice for `Session::stop()`, and bug fixes for Validation and `make:cell`. It is not a large release, but because it contains a security fix, it is worth reviewing and applying to your projects without putting it off.

## Security Fixes

- **Remote Code Execution in Validation placeholders**: The Remote Code Execution Vulnerability in Validation Placeholders has been fixed. See the security advisory `GHSA-m6m8-6gq8-c9fj` for more information. If your application uses Validation, this item alone is a good reason to prioritize updating to 4.3.5.
- **`Session::stop()` did not destroy the session**: A bug where `Session::stop()` did not destroy the session has been fixed. This is listed under the security fixes, so if you have been calling this method expecting the session to be destroyed, check how the behavior changes after updating.

## Changes

- **Naming rules for the `make:cell` command**: When creating a new cell, the controller class name will always have `Cell` suffixed to it. For the view file, the final `_cell` is always removed. If you have scripts or documentation that assume particular generated class or file names, make sure they still line up with these rules.
- **View Cells backward compatibility**: For compatibility with previous versions, view filenames ending with `_cell` can still be located by the Cell. This applies as long as auto-detection of the view file is enabled, by setting the `$view` property to an empty string. If you are keeping existing view filenames, check that this condition holds in your code.

## Deprecations

- **`Session::stop()` is deprecated**: The `Session::stop()` method is now deprecated. Use `Session::destroy()` instead. Taken together with the session destruction bug fix above, it is a good time to search your codebase for `Session::stop()` and plan to replace it with `Session::destroy()`.

## Bug Fixes

- **Validation closure rule error**: A bug where a closure used in combination with the `permit_empty` or `if_exist` rules was causing an error has been fixed. If you write validation rules using that combination, test that they run correctly after updating.
- **`make:cell` view file generation**: Generating view files as classes with the `make:cell` command has been fixed.
- **`make:cell` single-word class input**: The treatment of single-word class input for case-insensitive operating systems has been fixed. If you use `make:cell` in such an environment, it is worth checking the generated result once.

Overall, this release tidies up several aspects of how the `make:cell` command generates files. If your project creates cells often, pay attention to the generated class names and view filenames after updating.

## How to Update and What to Check Afterwards

You can update with Composer as follows:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Review security advisory `GHSA-m6m8-6gq8-c9fj` and test that code using Validation still behaves as expected.
- Search your codebase for `Session::stop()` and consider replacing it with `Session::destroy()`. Also verify that flows which end a session work as intended.
- If you have Validation rules that combine a closure with `permit_empty` or `if_exist`, confirm they now run without errors.
- Generate a new cell with `make:cell` and confirm that the controller class name has the `Cell` suffix and that the final `_cell` is removed from the view filename.
- If you have existing view files ending in `_cell`, confirm they can still be located with the `$view` property set to an empty string so that auto-detection is enabled.
- On a case-insensitive operating system, if you pass a single-word class name to `make:cell`, confirm the generated result is correct.

See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## Sources

- [CodeIgniter 4.3.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.5.html)
