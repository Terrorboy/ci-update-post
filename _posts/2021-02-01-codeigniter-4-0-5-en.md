---
layout: post
title: "CodeIgniter 4.0.5 Released: URL Helpers, SameSite Cookies, and a Long List of Deprecations"
date: 2021-02-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.0.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.0.5 was released on January 31, 2021. This version adds new helpers for working with URLs based on controllers, an option to provide your own model primary keys, and `SameSite` settings for Session and CSRF cookies. It also includes a security-related change to how uploaded file extensions are handled, a substantial list of deprecations, and several bug fixes. Because the deprecation list is long, it is worth checking your application code for the affected items after updating.

## Enhancements

- **New URL helper `url_to()`**: The new `url_to()` function creates absolute URLs based on controllers, giving you another way to build links that point at your controllers.
- **New Model option `$useAutoIncrement`**: Models now support the `$useAutoIncrement` option. When it is set to `false`, you can provide your own primary key for each record in the table. This is handy when you want to implement a 1:1 relation or use UUIDs for your model.
- **New URL helper `url_is()`**: The new `url_is()` function lets you check the current URL to see if it matches a given string, which can help when your interface needs to react to the page being viewed.
- **Strictly typehinted Services config parameters**: Services now have their config parameters strictly typehinted, ensuring that no one passes a different config instance. If you need to pass a new config with additional properties, you need to extend that particular config.
- **`SameSite` attribute on Session and CSRF cookies**: Support has been added for setting the `SameSite` attribute on Session and CSRF cookies. For security and compatibility with the latest browser versions, the default setting is `Lax`.
- **Guessing file extensions from MIME type**: In `Config\Mimes::guessExtensionFromType()`, guessing a file extension from a MIME type now only reverse searches the `$mimes` array if no extension is proposed — that is, usually not for uploaded files.
- **Different fallbacks for uploaded file extension getters**: The getter functions for file extensions of uploaded files now have different fallback values: `UploadedFile::getClientExtension()` for `UploadedFile::getExtension()`, and `''` for `UploadedFile::guessExtension()`. This is a security fix and makes the process less dependent on the client.
- **Cache FileHandler file permissions**: The Cache FileHandler now allows setting the file permissions mode via `Config\Cache`.

## A Change to Be Aware Of

- System messages defined in `system/Language/en/` are now strictly for internal framework use and are not covered by the backwards compatibility (BC) promise. You may still use these messages in your applications, but at your own risk. If your application depends on framework system messages, keep in mind that they may change without the protection of the BC promise.

## Deprecations

A number of items have been deprecated in this release, including several CSRF-related settings and methods. New code should use the replacements, and existing code is worth migrating over time.

- `BaseCommand::getPad()` in favor of `BaseCommand::setPad()`
- `CodeIgniter\Controller::loadHelpers()` in favor of the `helper()` function
- `Config\Format::getFormatter()` in favor of `CodeIgniter\Format\Format::getFormatter()`
- `CodeIgniter\Security\Security::CSRFVerify()` in favor of `CodeIgniter\Security\Security::verify()`
- `CodeIgniter\Security\Security::getCSRFHash()` in favor of `CodeIgniter\Security\Security::getHash()`
- `CodeIgniter\Security\Security::getCSRTokenName()` in favor of `CodeIgniter\Security\Security::getTokenName()`
- `Config\App::$CSRFTokenName` in favor of `Config\Security::$tokenName`
- `Config\App::$CSRFHeaderName` in favor of `Config\Security::$headerName`
- `Config\App::$CSRFCookieName` in favor of `Config\Security::$cookieName`
- `Config\App::$CSRFExpire` in favor of `Config\Security::$expire`
- `Config\App::$CSRFRegenerate` in favor of `Config\Security::$regenerate`
- `Config\App::$CSRFRedirect` in favor of `Config\Security::$redirect`
- `Config\App::$CSRFSameSite` in favor of `Config\Security::$samesite`
- The `migrate:create` command in favor of the `make:migration` command
- `CodeIgniter\Database\ModelFactory` in favor of `CodeIgniter\Config\Factories::models()`
- `CodeIgniter\Config\Config` in favor of `CodeIgniter\Config\Factories::config()`
- `CodeIgniter\HTTP\Message::getHeader()` in favor of `header()`, to prepare for PSR-7
- `CodeIgniter\HTTP\Message::getHeaders()` in favor of `headers()`, to prepare for PSR-7
- `Config\Cache::$storePath` in favor of `Config\Cache::$file['storePath']`

The CSRF settings moving from `Config\App` toward `Config\Security` are the most noticeable pattern here. If you have customized those settings, compare your project configuration against the list above.

## Bug Fixes

- **Entity data propagation**: A bug in the Entity class was fixed where declaring class parameters was preventing data propagation to the attributes array.
- **Environment variable `encryption.key` handling**: Handling of the `encryption.key` environment variable has changed. Previously, explicit function calls such as `getenv('encryption.key')` or `env('encryption.key')`, where the value has the special `hex2bin:` prefix, returned an automatically converted binary string. These calls now return the character string with the prefix. This change was due to incompatibility with handling binary strings in environment variables on Windows platforms. However, accessing `$key` using the Encryption class config remains unchanged and still returns a binary string.
- **`Config\Services` base class**: `Config\Services` in `app/Config/Services.php` now extends `CodeIgniter\Config\BaseService`, allowing proper discovery of third-party services.

See the repo's `CHANGELOG_4.0.md` for a complete list of bugs fixed.

## How to Update and What to Check Afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the following areas, based on the changes in this release:

- **Cookie behavior**: The `SameSite` default for Session and CSRF cookies is `Lax`. Confirm that sessions and CSRF-protected forms still behave as expected in your application.
- **File uploads**: The fallback values of the uploaded file extension getters have changed, so re-check any code that inspects uploaded file extensions or builds stored filenames from them.
- **Custom Services configs**: If you pass a different config instance to a service, the strict typehints may now reject it. Extend the particular config instead when you need additional properties.
- **Direct encryption key lookups**: If you call `getenv('encryption.key')` or `env('encryption.key')` directly, account for the returned string now including the `hex2bin:` prefix. Accessing `$key` through the Encryption class config is unchanged.
- **Deprecated items**: Search your codebase for the deprecated methods, config properties, and command listed above, and plan the move to their replacements. Projects that customized the CSRF settings or `Config\Cache::$storePath` should check their configuration locations first.
- **System messages**: If your application uses messages from `system/Language/en/`, remember that they are intended for internal framework use and are not covered by the BC promise.

## Sources

- [CodeIgniter 4.0.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.0.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.0.5.html)
