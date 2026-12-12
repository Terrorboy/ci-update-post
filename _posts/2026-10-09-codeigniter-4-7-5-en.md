---
layout: post
title: "CodeIgniter 4.7.5 Released: Security Fixes and Notable Bug Fixes"
date: 2026-10-09
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.7.5 was released on October 9, 2026. Security work dominates this release: six advisories cover HTTP client reuse, file-upload validation, the View Parser, and view rendering. There is also a formatter type widening, new language strings, one deprecation, and a long list of bug fixes across the CLI, database, cookies, files, and helpers.

## Security fixes

- **CURLRequest (GHSA-9g9v-xgwj-697h):** When a request throws an exception and `shareOptions` is `false`, request-specific headers, body, and options are now cleared, so reusing the client cannot send credentials or private data from a failed request to a different destination. Options passed to the constructor remain available for subsequent requests. Per-request `baseURI` and `delay` values are also reset after successful and failed requests, preventing URI components from leaking into later requests. When retrying a failed request, pass its options again, or reapply settings made with `setAuth()`, `setBody()`, `setForm()`, or `setJSON()`.
- **Validation — upload filenames (GHSA-4hwf-v4mp-hf6c):** The `is_image` and `mime_in` rules now reject client filenames ending in dots, while continuing to accept genuinely extensionless uploads. These rules and `ext_in` also reject a PHP handler extension before the final extension, such as `shell.php.gif`, including extensions revealed by filename sanitization. Innocent filenames such as `logo.php.gif` are rejected as well. Previously, a GIF/PHP polyglot with one of these names could pass validation. If you save uploads with client-provided names in executable public directories, use a generated filename or disable script execution in the upload directory.
- **Validation — multiple uploads (GHSA-cwxp-v62r-xwx2):** File validation rules now check every non-empty file in an optional multiple upload. Previously, an entry with `UPLOAD_ERR_NO_FILE` could cause `max_size`, `is_image`, `mime_in`, `ext_in`, `max_dims`, and `min_dims` to accept the upload without checking later files. In addition, `max_dims` and `min_dims` return `false` for upload errors other than `UPLOAD_ERR_NO_FILE` before reading image dimensions.
- **View Parser — stored XSS (GHSA-vgrf-mv2j-gp8w):** A substituted value containing Parser syntax, such as `{text|raw}` or `{!text!}`, could previously be interpreted by a later substitution pass, allowing user-supplied data to bypass auto-escaping of other pseudo-variables. Substituted values are now treated strictly as data and are never parsed again. The same protection applies to output from built-in Parser plugins, including URLs and validation messages.
- **View Parser — restricted conditionals (GHSA-4q58-jw8x-8cm7):** Conditions in `{if ...}` and `{elseif ...}` tags are evaluated as PHP, and that remains the default behavior, so anyone who can edit Parser template source can execute PHP code. Restricted conditionals were added as an opt-in mitigation. Applications that let less-trusted users edit Parser templates must enable the new `Config\View::$restrictParserConditionals` setting or the `restrictConditionals` render option. The restriction only limits this execution path; it does not make every template feature safe for less-trusted authors. It also applies to nested renders on the same Parser instance.
- **Views — renderer variable override (GHSA-c29x-ffjj-8r7x):** View data keys could override renderer-local variables. Data named `template` in Parser or `view` in `View::renderString()` could replace the source evaluated as PHP, while data named `foundView` in view cells could replace the selected file path and cause unintended local file inclusion. These issues require an application to pass less-trusted data under the affected keys.

## Other changes

- **Response and formatters:** `setJSON()` and `setXML()`, and the `FormatterInterface::format()` contract implemented by `JSONFormatter` and `XMLFormatter`, now type their body/data parameter as `mixed` instead of `array|object|string`. This matches what they already accepted at runtime, such as scalars and `bool`.
- **Language strings:** Added `CLI.generator.undefinedDatabaseGroup`, `CLI.generator.unsupportedSessionDriver`, `Cookie.invalidCookieDomain`, `Cookie.invalidCookiePath`, `Cookie.invalidCookieValue`, and `View.restrictedConditional`.
- **Deprecation:** The unused `CodeIgniter\Debug\Toolbar\Collectors\Views::$views` property in the Debug Toolbar is now deprecated.

## Bug fixes

- **Autoloader:** `FileLocatorCached::deleteCache()` no longer leaves deleted data in memory, where it could be written back to the cache file on shutdown. `spark optimize` and `spark cache:clear` now clear the shared locator cache instead of a separate instance.
- **Model, cache, time, and logging:** Auto-generated `created_at` and `updated_at` timestamps no longer always render `.000000` for a `datetime` `$dateFormat` whose connection mask includes `.v` or `.u`; the real sub-second value is used. `MemcachedHandler::decrement()` now initializes a missing counter to `0` rather than the positive offset. `Timer::start()` no longer treats `0.0` as empty, and `Time::today()`, `Time::yesterday()`, and `Time::tomorrow()` now honor the specified `$timezone` and `setTestNow()`. Interpolating a log message with array or non-stringable context values no longer raises PHP warnings or errors.
- **CLI input:** Pressing backspace in `CLI::prompt()` no longer erases the prompt text when the readline extension is enabled; the prompt is passed to `readline()` so redraws repaint it, ANSI color codes are wrapped in non-printing markers under GNU readline, and on Windows the prompt is written to STDOUT first. `CLI::input()` and `CLI::prompt()` now return an empty string when STDIN reaches end-of-file instead of throwing a `TypeError`.
- **Running outside the CLI:** `CLI::error()` no longer throws an `Error` for the undefined `STDERR` constant when a command runs outside the CLI, for example through `command()` in a controller. `CLI::clearScreen()` on Windows and `SignalTrait::getProcessState()` no longer probe the standard streams outside the CLI either, and `CLIRequest::parseCommand()` no longer throws a `TypeError` when `argv` is missing.
- **Core and commands:** `gatherOutput()` can no longer be called twice when `startController()` returns a `ResponseInterface`. `make:migration --session` now reports an error and returns `EXIT_ERROR` when the database group driver is neither MySQLi nor Postgre, instead of silently generating a broken migration. Empty `Content-Security-Policy`, `Content-Security-Policy-Report-Only`, and `Reporting-Endpoints` headers are no longer generated when no values exist, and Honeypot bot detection now returns 403 instead of HTTP 500.
- **Cookie:** Cookie instances created with `raw: true` no longer allow invalid characters in values that `setrawcookie()` rejects, and invalid characters in path, domain, and prefix attributes rejected by `setcookie()` and `setrawcookie()` are no longer allowed.
- **Database:** Rebuilding a SQLite3 table with operations such as `Forge::dropColumn()`, `Forge::modifyColumn()`, `Forge::dropForeignKey()`, and `Forge::dropPrimaryKey()` no longer corrupts foreign-key table names when `DBPrefix` is set. Postgre query failures are no longer silently ignored when `DBDebug` is enabled and PHP warnings are disabled; a `DatabaseException` is now thrown. `getFieldData()` now works with schema-qualified table names on Postgre, SQLSRV, and SQLite3, and `protectIdentifiers()` no longer prefixes an already protected segment of a dotted identifier a second time. `updateBatch()` and `deleteBatch()` now cast `UNION ALL` subquery values to the column type, fixing failures on PostgreSQL and Oracle when rows supply different PHP types for the same column.
- **Files and helpers:** `File::move()` and `UploadedFile::move()` no longer set executable, overly permissive permissions (`0777 & ~umask()` instead of `0666 & ~umask()`), and `UploadedFile::move()` now targets the destination file rather than its parent directory for `chmod()`. `get_dir_file_info()` omits subdirectories and missing files instead of returning incomplete entries, and `word_wrap()` no longer loops forever when the character limit is below 2; over-length words are kept whole.
- **Validation and View Parser:** `valid_cc_number` now checks the number with `ctype_digit()`, so non-digit characters such as a decimal point no longer pass the Luhn check. Removing template comments can no longer assemble PHP tags that are then executed; PHP tags are escaped after comments are removed.

## How to update and what to check afterwards

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following areas in your application:

- If you retry failed `CURLRequest` calls, make sure the retry reapplies request-specific options, authentication, and body settings. Constructor options remain available, but per-request settings may have been cleared.
- Test file uploads with names such as `logo.php.gif`, which are now rejected, and confirm that every file in a multiple upload is validated. If you store uploads under client-provided names, move to generated filenames or disable script execution in the upload directory.
- Review Parser templates that relied on substituted values being parsed again; that no longer happens. If less-trusted users can edit Parser templates, enable restricted conditionals, and audit any code passing less-trusted data under the `template`, `view`, or `foundView` keys.
- If you implement `FormatterInterface` yourself, align the signature with the new `mixed` parameter. Also check existing cookie values and path, domain, and prefix attributes for invalid characters, watch for Postgre errors now surfacing as `DatabaseException`, and note that `make:migration --session` now errors on unsupported drivers. Finally, if any workflow depends on moved files being executable, recheck it, since moved files no longer receive those permissions.

## Sources

- [CodeIgniter 4.7.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.5.html)
