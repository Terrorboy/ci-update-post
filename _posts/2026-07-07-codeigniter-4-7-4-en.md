---
layout: post
title: "CodeIgniter 4.7.4 Released: Four Security Fixes and a Long List of Bug Fixes"
date: 2026-07-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.7.4 was released on July 7, 2026. This release centers on four security fixes alongside a broad set of bug fixes. The security changes touch areas that sit close to everyday application code — HTTPS detection behind proxies, the Query Builder's `deleteBatch()`, uploaded file names, and image upload validation — so if you run a CodeIgniter application in production, this is not an update to leave sitting in the backlog.

## Security fixes

- **HTTPS detection in IncomingRequest (GHSA-7wmf-pw8j-mc78)**: HTTPS detection based on client-supplied headers has been fixed. `IncomingRequest::isSecure()` now trusts the `X-Forwarded-Proto` and `Front-End-Https` headers only when the request comes from a trusted proxy configured in `Config\App::$proxyIPs`.
- **SQL injection in Query Builder `deleteBatch()` (GHSA-c9w5-rwh3-7pm9)**: When `deleteBatch()` was used together with `where()` conditions, the bound values from the WHERE clause were substituted into the generated SQL with their escape flag ignored, so they were never escaped or quoted. The WHERE binds are now escaped in the same way as a regular `delete()`.
- **UploadedFile filename sanitization (GHSA-hhmc-q9hp-r662)**: `UploadedFile::move()` now sanitizes the client-provided filename when called without a second argument. Previously, the unsanitized client filename was used as the default, allowing path traversal sequences such as `../../public/shell.php` to write the uploaded file outside the intended directory. Note that a name explicitly passed as the second argument is not sanitized and remains the caller's responsibility.
- **The `is_image` and `mime_in` upload validation rules (GHSA-mmj4-63m4-r6h5)**: Both rules now also verify non-empty client filename extensions. Previously, they classified an upload solely by its content-derived MIME type, so a file with a dangerous client extension — for example, a `.php` file prepended with image magic bytes — could pass validation while keeping its original extension on disk. The `is_image` rule now rejects uploads whose client filename extension is not an image extension, and `mime_in` rejects uploads whose extension does not match the detected file content, matching the same extension/content agreement used by `ext_in`. Files uploaded without any extension, such as JavaScript Blob uploads, are still accepted, since the rules validate the file content.

## Bug fixes

Beyond the security fixes, this release addresses bugs across many parts of the framework. See the repo's `CHANGELOG.md` for the complete list.

### API, commands, and common helpers

- **API**: In Transformers, the root request's `fields` and `include` query parameters no longer leak into nested transformers created inside `include*()` methods, which previously caused incorrect field filtering, unexpected includes, or infinite recursion.
- **Commands**: `make:model --return entity` now preserves sub-namespaces when generating the related Entity class.
- **Common**: `env()` no longer risks throwing a `TypeError` when non-string values are passed.
- **Common**: `esc()` now propagates encoding correctly and prevents reference leaks.
- **Commands**: `spark lang:find` no longer treats translation keys already provided by the framework or another namespace — such as `Errors.*` in `system/Language` — as new. Previously, such keys were listed under `--show-new`, and untranslated placeholders were written into `app/Language`, overriding the existing translations.
- **Config**: `BaseService::injectMock` now applies `strtolower` consistently, fixing inconsistent Service and Mock registration and resolution.

### Database, encryption, and sessions

- **Database**: Calling `updateBatch()` after Query Builder `where()` conditions, which is not supported, now throws a `DatabaseException`.
- **Database**: In `BaseUtils::getXMLFromResult()`, database values of `0` or `'0'` are no longer treated as empty and omitted from the generated XML export.
- **Encryption**: Several `SodiumHandler` issues were fixed: runtime `blockSize` overrides without a key were handled incorrectly, invalid key lengths could leak native Sodium errors, and mismatched decrypt `blockSize` values could throw a `SodiumException` instead of an `EncryptionException`.
- **Filters**: The `InvalidChars` filter now also checks array keys for invalid UTF-8 or control characters.
- **Security**: `CheckPhpIni` no longer raises a type error when `ini_get_all()` returns null for a configured directive value.
- **Session**: `RedisHandler` now respects the configured `$lockMaxRetries` and `$lockRetryInterval` values when acquiring session locks.

### HTTP, model, validation, and testing

- **HTTP**: `IncomingRequest::getPostGet()` and `IncomingRequest::getGetPost()` no longer throw a `TypeError` when passed an array of indexes.
- **HTTP**: The User Agent library now reports Safari's browser version from the `Version` token instead of its WebKit version.
- **Model**: `Model::objectToRawArray()` now honors its `$recursive` parameter instead of ignoring it.
- **Validation**: The `required_without` rule no longer exits early and ignores subsequent fields when array dot notation is used, and no longer triggers an Undefined array key warning for missing keys.
- **Testing**: Using `MockInputOutput` within a test that also uses `StreamFilterTrait` no longer tears down the trait's stream filters, so CLI output produced after the interaction — such as in `tearDown()` — is captured again instead of leaking to the console.

## How to update and what to check afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, it is worth checking the areas touched by these changes:

- **Proxy configuration**: If your application runs behind a reverse proxy and you rely on `isSecure()`, make sure your trusted proxies are configured in `Config\App::$proxyIPs`. The `X-Forwarded-Proto` and `Front-End-Https` headers are no longer trusted from any other source.
- **Upload handling**: Code that calls `UploadedFile::move()` without a second argument will now store files under a sanitized version of the client filename, while names you pass explicitly remain your responsibility to validate. If you use the `is_image` or `mime_in` rules, retest your upload flows: uploads whose extension disagrees with their content are now rejected, while extensionless uploads are still accepted.
- **Query Builder usage**: `deleteBatch()` combined with `where()` now escapes its binds properly. And if any code calls `updateBatch()` after `where()` conditions, it will now throw a `DatabaseException`, so search for that pattern and fix it.
- **Runtime behavior**: If you use Redis sessions, your `$lockMaxRetries` and `$lockRetryInterval` settings now actually take effect, so confirm they hold the values you intended. If you use `SodiumHandler`, check that your error handling is built around `EncryptionException`.
- **Regression tests**: Run the tests covering any of the fixed features you rely on — Transformer includes, `required_without` validation, `spark lang:find`, and so on — to confirm the behavior matches your expectations.

With four security fixes included, we recommend moving to 4.7.4 as soon as your tests pass.

## Sources

- [CodeIgniter 4.7.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.4.html)
