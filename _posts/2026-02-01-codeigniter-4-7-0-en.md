---
layout: post
title: "CodeIgniter 4.7.0 Released: PHP 8.2 Required and Experimental FrankenPHP Worker Mode"
date: 2026-02-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---

CodeIgniter 4.7.0 was released on February 1, 2026. The headline changes are a higher minimum PHP version and experimental FrankenPHP Worker Mode support, but the release also changes behavior in models, entities, and encryption in ways that can affect existing applications. It is worth reviewing the breaking changes and removed deprecated items below before updating.

## Highlights

- **PHP 8.2 is now the minimum required version.** If your application still runs on PHP 8.1 or earlier, upgrade the runtime first.
- **Experimental FrankenPHP Worker Mode support has been added** for improved performance. Because it is explicitly experimental, test it thoroughly before relying on it in production.

## Behavior changes to watch

- **Placeholders in the `regex_match` validation rule now require double curly braces.** Change `regex_match[/^{placeholder}$/]` to `regex_match[/^{% raw %}{{{% endraw %}placeholder}}$/]`. This avoids ambiguity with regular expression quantifiers such as `{1,3}`.
- **`BaseModel::insertBatch()` and `updateBatch()` now honor model settings** such as `updateOnlyChanged` and `allowEmptyInserts`. Batch operations are therefore handled consistently with other insert and update operations, which may change results if your code relied on those settings being ignored.
- **Primary keys are validated before database queries run.** This applies to `insert()`, to `insertBatch()` when auto-increment is disabled, and to `update()` and `delete()`. Invalid values now throw `InvalidArgumentException` with a specific message instead of a generic `DatabaseException`. Rejected values include `null` for inserts with auto-increment disabled, `0`, `'0'`, `''`, `true`, `false`, `[]`, nested arrays, and arrays containing any of those values. `RawSql` objects are still allowed, and you can override `validateID()` in your model if some of these values must be accepted. Timing matters too: `update()` and `delete()` validate before the `beforeUpdate` and `beforeDelete` events, while `insert()` and `insertBatch()` with auto-increment disabled validate after `beforeInsert`.
- **`Entity::hasChanged()` and `Entity::syncOriginal()` now perform deep comparison.** Objects and arrays are JSON-encoded and normalized, so changes inside nested structures are detected. The comparison handles `BackedEnum` and `UnitEnum`, `DateTimeInterface` values using their ISO 8601 representation including timezone, `Traversable` collections such as `ArrayObject` and `ArrayIterator`, nested entities, and `JsonSerializable` objects. Previously, changing an object property might not have registered as a change because only references were compared.
- **`Entity::toRawArray()` now converts arrays of entities** when `$recursive` is `true`. Code that depended on arrays being left unconverted may need adjustment.
- **`DataCaster` is created on demand.** When type casting is not configured, with an empty `$casts = []`, `$dataCaster` may now be `null`; its type has changed from `DataCaster` to `?DataCaster`. Typical usage should be unaffected, but code accessing the property directly should handle null.
- **Encryption handlers no longer keep a key passed through `$params`.** In `OpenSSLHandler` and `SodiumHandler`, a key passed to `encrypt()` or `decrypt()` is now temporary and does not modify the handler's `$key` property. If you passed a key once and expected later calls to reuse it, configure the key through `Config\Encryption` or create a handler with a custom config instead. In addition, `SodiumHandler::encrypt()` no longer calls `sodium_memzero($this->key)`, which previously destroyed the key after first use and prevented handler reuse.

## Interface and signature changes

- `CacheInterface` now includes `deleteMatching()` and `remember()`. Built-in cache handlers inherit `remember()` through `BaseHandler`, but custom implementations need the new methods.
- `QueryInterface` now includes `getOriginalQuery()`, and `ImageHandlerInterface` now includes `clearMetadata()`. Custom implementations of either interface must be updated.
- The `$row` parameter of `BaseModel::cleanValidationRules()` changed from `?array $row = null` to `array $row`.
- The `PageCache` filter constructor now accepts an optional `__construct(?Cache $config = null)` parameter, allowing dependency injection for testing. Most users are unaffected because it has a default value, but check subclasses that define their own constructor.
- The `SensitiveParameter` attribute was added to encryption methods, `CURLRequest::setAuth()`, `URI::setUserInfo()`, and `Security::derandomize()` to keep sensitive information out of stack traces.
- Native types were added to methods on `CacheInterface`, `QueryInterface`, and `CodeIgniter\Debug\Toolbar`, and methods that previously used `#[ReturnTypeWillChange]` now declare native return types.

## Enhancements

- **API Transformers** provide a structured way to transform data for API responses.
- A new **SignalTrait** provides unified handling of operating system signals in CLI commands.
- Caching gains an **APCu driver**, `async` and `persistent` config items for the Predis handler, and a `persistent` config item for the Redis handler.
- `ResponseCache` now supports HTTP status codes, and `Config\Cache::$cacheStatusCodes` controls which status codes the PageCache filter may cache. The default `[]` allows all status codes for backward compatibility; `[200]` is recommended if only successful responses should be cached.
- `CURLRequest` adds a `shareConnection` config item, a `dns_cache_timeout` option, and a `fresh_connect` option for enabling or disabling a fresh connection.
- An **EnumCast** caster was added to `DataConverter` for database and entity use.
- The SMTP authorization method can now be selected through `Config\Email::$SMTPAuthMethod`.
- `Config\Encryption::$previousKeys` supports encryption key rotation. If decryption with the current key fails, the system automatically falls back to previous keys, so old encrypted data remains readable while you rotate keys.
- `ImageMagickHandler` was rewritten to rely solely on the PHP imagick extension, so make sure that extension is available if you use this handler.

## Removed deprecated items

- `BaseModel::transformDataRowToArray()`, `CodeIgniter\CodeIgniter::resolvePlatformExtensions()`, and `Entity::setAttributes()` were removed. Use `injectRawData()` instead of `setAttributes()` on entities.
- The deprecated `false` return type of `CacheInterface::getMetaData()` was replaced with `null`.
- `IncomingRequest::detectURI()`, `detectPath()`, `parseRequestURI()`, and `parseQueryString()` were removed. The deprecated `$config` parameter was removed from `setPath()`, whose visibility changed from public to private.
- Deprecated properties on `Session` and the `Session::stop()` method were removed.
- The `basic`, `md5`, and `sha1` types were removed from the `random_string()` function.

## How to update and what to check

First confirm that your project runs on PHP 8.2 or later, then update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, work through these checks:

- Search for single-brace placeholders in `regex_match` rules and convert them to double braces.
- Add the new methods to any custom implementations of `CacheInterface`, `QueryInterface`, or `ImageHandlerInterface`.
- Search for the removed deprecated methods and properties, including the removed `random_string()` types.
- Test paths that may pass invalid primary keys, since they now raise `InvalidArgumentException`, and confirm that `insertBatch()` and `updateBatch()` respecting model settings matches your expectations.
- Verify entity change detection where object or array attributes are modified, and check any direct `$dataCaster` access for null handling.
- Replace any reliance on an encryption key passed once through `$params` with proper `Config\Encryption` configuration or a custom config.
- If you use PageCache, consider setting `$cacheStatusCodes` to `[200]`; if you use `ImageMagickHandler`, confirm the PHP imagick extension is installed.
- Treat FrankenPHP Worker Mode as experimental and validate it in a separate environment before adopting it.

## Sources

- [CodeIgniter 4.7.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.0.html)
