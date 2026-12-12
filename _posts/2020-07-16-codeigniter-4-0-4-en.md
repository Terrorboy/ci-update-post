---
layout: post
title: "CodeIgniter 4.0.4 Released: A FilterInterface Change and Plenty of Improvements"
date: 2020-07-16
categories: [codeigniter]
tags: [codeigniter, php, release, "4.0.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.0.4 was released on July 15, 2020. This release includes one breaking change that needs your attention, a useful set of enhancements focused largely on the CLI and testing, and a broad collection of bug fixes. If you have written your own filters or use SQLite3, it is worth reviewing those changes before you update.

## Breaking change

- An `$arguments` parameter has been added to `after()` and `before()` in `FilterInterface`. This is a breaking change, so all code implementing `FilterInterface` must be updated.
- A related bug where filter arguments were not passed to `after()` has also been fixed. If you plan to use filter arguments, check both your method signatures and the arguments your filters actually receive.

## Enhancements

### CLI and developer tools

- A new CLI command, `cache:clear`, destroys all data within the current cache engine.
- The new `command()` helper function lets you run your CLI commands programmatically, which is useful for testing and cron jobs.
- The new `make:seeder` command generates a Database Seed class skeleton file.
- Colors are now available on the CLI within Windows, along with other Windows-related CLI improvements.
- The default `.htaccess` file has been updated to work better with extended characters.
- A few small performance increases have been included. Every ounce matters.

### Testing

- The new Fabricator testing feature makes creating mock classes simple and repeatable in your tests.
- Model class callbacks can now be overridden at runtime, which is useful for testing.
- Feature Tests have received a number of improvements in general.
- Thanks to samsonasik, several libraries have been brought up to 100% test coverage.

### Application development

- The SQLite3 database will now be located by default in a `writable/` folder instead of the `public/` folder.
- `getFieldData()` in the database results class now returns column type and length.
- The new `mb_url_title()` helper functions like `url_title()`, but automatically escapes any extended URL characters.
- The Image library now supports webp images.
- `withResource()` has been implemented in Image, so you can use method chaining instead of the provided `getResource()` (used in tests) to just compress your image.
- Unicode support has been added for regular expressions in the Router.
- The `delete_files()` helper now supports removing hidden folders.
- `fetchGlobal()` in the Request class now supports applying filters to arrays of data, not just the first item.
- File validation now works with arrays of files.
- The URI class now supports a `setSilent()` method that disables the throwing of Exceptions.
- A new argument to `URI::getSegment()` allows you to change the default value returned if nothing exists.
- Cookies and headers can be copied from the global Response object when doing a redirect by using the new `withCookies()` and `withHeaders()` methods.
- Support has been added for the special `"hex2bin:"` prefix, which can be used with the `$key` parameter in the Encryption class or in the `.env` file.

## Bug fixes

### Database, models, and entities

- The escape character in the SQLite database has been fixed.
- Inserts on Postgres and Entities have been fixed when the primary key was null.
- Full outer join support has been added for Postgres.
- Result object handling in the Model class has been fixed.
- Some cast items in the Entity, such as array and json, were not being set correctly during a `fill()` process; this has been fixed.
- Unicode characters are no longer escaped when saving JSON from Entities.
- `is_unique` / `is_not_unique` validation called on POST/PUT via API in PostgreSQL has been fixed.
- Setting validation errors within a config file should now work.

### HTTP, images, CLI, and more

- A bug where `force_https()` could add `https://` a second time has been fixed.
- A CurlRequest bug that could result in incorrect "100 Continue" headers has been fixed.
- CURLRequest now properly sets the content length with multipart data.
- Redirecting with a custom HTTP code should now work correctly.
- An `Image::save()` bug has been fixed when the `$target` parameter was null.
- A bug in the Image GD handler that would try to compress images twice in certain cases has been fixed.
- The ImageMagick handler has received miscellaneous stability improvements.
- `set_checkbox()` and `set_radio()` have been fixed when the `$default` parameter is set to true.
- CLI scripts can now correctly recognize dashes within arguments.
- `Time::setTimezone()` now works correctly.
- The translation output logic has been ensured to work on the selected locale, dashed locale, and fallback "en".

See the repo's `CHANGELOG_4.0.md` for a complete list of bugs fixed.

## How to update and what to check afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, first find every class implementing `FilterInterface` and make sure `after()` and `before()` include the new `$arguments` parameter. If you use SQLite3, also check your existing database file and application configuration, since the default location is now the `writable/` folder rather than `public/`.

Next, exercise the parts of your application touched by this release: redirects with custom HTTP codes, image saving and compression, Postgres inserts and joins, Entity casts and JSON saving, validation of file arrays, and CLI arguments containing dashes. You can then adopt the new `cache:clear` and `make:seeder` commands, the `command()` helper, and Fabricator where they fit your development and testing workflow. Finally, run your full test suite to confirm that the filter and database changes have not affected existing behavior.

## Sources

- [CodeIgniter 4.0.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.0.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.0.4.html)
