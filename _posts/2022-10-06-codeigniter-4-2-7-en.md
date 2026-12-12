---
layout: post
title: "CodeIgniter 4.2.7 Released: A Cookie Security Fix and Changes to Check"
date: 2022-10-06
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.7"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.7 was released on October 6, 2022. This release includes security fixes for cookies and CSP headers, along with changes that can affect existing code involving cookie settings, `Time::__toString()`, and a validation rule. It may look like a small patch release, but projects using any of these features should check their behavior carefully before and after updating.

## Security fixes

- A problem where the Secure or HttpOnly flag set in `Config\Cookie` was not reflected in issued cookies has been fixed. See security advisory `GHSA-745p-r637-7vvp` for more information. If you had already configured these cookie settings, verify after updating that issued cookies now reflect them as expected.
- A bug that prevented CSP headers from being sent when `Config\ContentSecurityPolicy::$autoNonce` is `false` has been fixed. Applications using that setting should confirm that CSP headers are now sent correctly.

## Breaking changes

The release notes classify the following items as breaking changes, so it is worth checking whether your project uses the affected code rather than treating them as internal fixes.

- The default parameter values in `set_cookie()` and `CodeIgniter\HTTP\Response::setCookie()` have been fixed. The defaults for `$secure` and `$httponly` are now `null`, and those values will be replaced with the values from `Config\Cookie`. Calls that omit these arguments will therefore follow your `Config\Cookie` configuration. It is a good idea to review calls that pass the values explicitly separately from calls that omit them.
- `Time::__toString()` is now locale-independent. It returns database-compatible strings such as `'2022-09-07 12:00:00'` in any locale. If your code stores or compares the string form of a time object, check that it does not depend on a previous locale-specific format.
- The parameters of `Validation\Rule::required_without()` and `Validation\StrictRules\Rule::required_without()` have changed, and the logic of both rules has also been fixed. If your validation code uses either rule, test both how it is called and the results it produces.

## Message changes

- Typos in some items in `Language/en/Email.php` have been fixed.
- The missing `valid_json` item has been added to `Language/en/Validation.php`.

If you maintain your own copies of the English language files, check that these changes do not conflict with your project's message setup.

## Bug fixes

For the complete list of bugs fixed, see the repository's `CHANGELOG_4.2.md`. Before updating, it is worth reviewing it for any additional fixes relevant to your project beyond the items covered here.

## How to update and what to check afterwards

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, pay particular attention to the following:

- Confirm that the Secure and HttpOnly settings in `Config\Cookie` are reflected in issued cookies. Also review calls to `set_cookie()` and `CodeIgniter\HTTP\Response::setCookie()` that omit `$secure` and `$httponly`.
- If `Config\ContentSecurityPolicy::$autoNonce` is set to `false`, confirm that CSP headers are being sent.
- Test code that uses the result of `Time::__toString()` to make sure it handles strings in the `'2022-09-07 12:00:00'` format correctly.
- Re-run validation cases that use `Validation\Rule::required_without()` or `Validation\StrictRules\Rule::required_without()` to confirm they behave as expected with the changed parameters and logic.
- Review the message changes in `Language/en/Email.php` and `Language/en/Validation.php`, especially the newly added `valid_json` item, against your project's language files.
- Check the complete bug-fix list in `CHANGELOG_4.2.md`.

Because this release combines security fixes with potentially breaking changes, verifying cookies, CSP headers, time strings, and validation rules after the update matters as much as the update itself. If your project uses any of these features, test those areas before deploying.

## Sources

- [CodeIgniter 4.2.7 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.7)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.7.html)
