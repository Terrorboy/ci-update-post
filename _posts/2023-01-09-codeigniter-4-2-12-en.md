---
layout: post
title: "CodeIgniter 4.2.12 Released"
date: 2023-01-09
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.12"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.12 was released on January 9, 2023. The release notes cover bug fixes involving the CLI, an HTML helper, migration status output, and saving models. If your application uses any of the areas below, it is worth checking them after updating.

## Bug Fixes

- **Error from `Request::getIPaddress()` on the CLI**: Calling `Request::getIPaddress()` in a CLI environment no longer triggers the reported error.
- **Missing RSS type in `link_tag()`**: `link_tag()` was missing `type="application/rss+xml"`; this has been fixed.
- **Incorrect filenames in `spark migrate:status`**: When the filename format was `Y_m_d_His_`, `spark migrate:status` showed incorrect filenames. That display bug is now fixed.
- **Error saving an object with `Model::save()`**: An error that occurred when `Model::save()` saved an object while `$useAutoIncrement` was `false` has been fixed.

For the complete list of bugs fixed, see the repository's `CHANGELOG_4.2.md`.

## How to Update

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the parts of your application related to these fixes:

- Run any CLI code that calls `Request::getIPaddress()` and confirm it completes without the error.
- Inspect the output of `link_tag()` and confirm it includes `type="application/rss+xml"` where expected.
- If you use the `Y_m_d_His_` format, run `spark migrate:status` and verify that the filenames are shown correctly.
- Test saving an object through `Model::save()` on a model where `$useAutoIncrement` is `false`.

## Sources

- [CodeIgniter 4.2.12 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.12)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.12.html)
