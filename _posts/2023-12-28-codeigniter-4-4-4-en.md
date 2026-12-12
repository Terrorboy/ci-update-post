---
layout: post
title: "CodeIgniter 4.4.4 Released — Full PHP 8.3 Support and Behavior Changes to Check"
date: 2023-12-28
categories: [codeigniter]
tags: [codeigniter, php, release, "4.4.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.4.4 was released on December 28, 2023. This release adds full support for PHP 8.3, along with changes affecting validation rules, `CURLRequest`, and the Filesystem Helper. Several items are classified as BREAKING in the release notes, so it is worth checking whether your application uses the affected features before simply bumping the version.

## Breaking changes to check first

The following items can change the behavior or return values of existing code. If you use any of these features, compare the behavior before and after updating.

- **Validation with dot array syntax:** A validation rule containing the wildcard `*` now validates only data in the correct dimensions according to "dot array syntax". If you use `*` rules against nested arrays, make sure each rule lines up with the dimension of the data you actually intend to validate. See the upgrading guidance for details.
- **The `matches` and `differs` validation rules:** Bugs have been fixed where `matches` and `differs` in the Strict and Traditional rules validate data of non-string types. If you compare non-string values with these rules, test those cases to make sure you were not relying on the previous buggy behavior.
- **The `ssl_key` option in `CURLRequest`:** The use of the undocumented `ssl_key` config option to define the CA bundle in `CURLRequest` has been removed. That behavior existed because of a bug, and it now works according to the documentation. If you need to define a CA bundle, use the `verify` option instead of `ssl_key`.
- **Filesystem Helper `get_filenames()`:** `get_filenames()` now follows symlink folders, which it previously just returned without following. If your code scans paths that contain symlinks, check both the returned list and any downstream logic that processes it against the new results.

## Enhancements

- **Full support for PHP 8.3:** PHP 8.3 is now fully supported in this release. If you have been planning a move to PHP 8.3, test your application on that version after updating.

## Message changes and deprecations

- The `HTTP.invalidJSON` error message has been added.
- The `HTTP.unsupportedJSONFormat` error message has been added.
- **Request:** The `CodeIgniter\HTTP\Request::getEnv()` method is deprecated. This method has not worked from the beginning, so use `env()` instead. It is a good idea to search your codebase for any remaining `getEnv()` calls.

## Bug fixes

- **CURLRequest:** Fixed a bug where the hostname was checked even if the `verify` option was set to `false`. If you use `CURLRequest` with this option set to `false`, confirm that those requests behave as intended after the update.
- See the repo's `CHANGELOG.md` for a complete list of bugs fixed.

## How to update and what to check afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, focus your checks on the following areas:

- Make sure validation rules using the wildcard `*` validate the correct dimension of your nested data.
- Test `matches` and `differs` with non-string values to confirm the validation results match your expectations.
- If you were defining a CA bundle through `ssl_key` in `CURLRequest`, move it to the `verify` option, and also review any requests where `verify` is set to `false`.
- Check how the list returned by `get_filenames()` changes for paths that contain symlink folders.
- Replace any calls to `CodeIgniter\HTTP\Request::getEnv()` with `env()`.
- If you plan to run PHP 8.3, run your full test suite on that version.

## Sources

- [CodeIgniter 4.4.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.4.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.4.4.html)
