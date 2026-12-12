---
layout: post
title: "CodeIgniter 4.1.4 Released — Code Style Cleanup and Breaking Changes for PHP 8.1 Compatibility"
date: 2021-09-07
categories: [codeigniter]
tags: [codeigniter, php, release, "4.1.4"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
Released on September 6, 2021, CodeIgniter 4.1.4 focuses on code style. Apart from the breaking changes summarized below, all changes in this release are cosmetic, bringing the code in line with the new CodeIgniter Coding Standard, which is based on PSR-12. The breaking changes do affect method visibility and signatures, however, so they are worth checking against your application code and any subclasses before you update.

## Code style cleanup

- Code style is the main focus of this release.
- Except for the items explicitly noted as breaking, the changes are cosmetic adjustments to align the code with the new CodeIgniter Coding Standard, based on PSR-12.
- When reviewing the update, the practical priority is therefore compatibility with the visibility and signature changes listed below, rather than the style cleanup itself.

## Breaking changes: methods changed from `public` to `protected`

The following methods were changed from `public` to `protected` to match their parent class methods and better align with their uses. If your code calls any of them directly from outside the class, that will no longer work in the same way after updating.

### Database

- `CodeIgniter\Database\MySQLi\Connection::execute()`
- `CodeIgniter\Database\MySQLi\Connection::_fieldData()`
- `CodeIgniter\Database\MySQLi\Connection::_indexData()`
- `CodeIgniter\Database\MySQLi\Connection::_foreignKeyData()`
- `CodeIgniter\Database\Postgre\Builder::_like_statement()`
- `CodeIgniter\Database\Postgre\Connection::execute()`
- `CodeIgniter\Database\Postgre\Connection::_fieldData()`
- `CodeIgniter\Database\Postgre\Connection::_indexData()`
- `CodeIgniter\Database\Postgre\Connection::_foreignKeyData()`
- `CodeIgniter\Database\SQLSRV\Connection::execute()`
- `CodeIgniter\Database\SQLSRV\Connection::_fieldData()`
- `CodeIgniter\Database\SQLSRV\Connection::_indexData()`
- `CodeIgniter\Database\SQLSRV\Connection::_foreignKeyData()`
- `CodeIgniter\Database\SQLite3\Connection::execute()`
- `CodeIgniter\Database\SQLite3\Connection::_fieldData()`
- `CodeIgniter\Database\SQLite3\Connection::_indexData()`
- `CodeIgniter\Database\SQLite3\Connection::_foreignKeyData()`

### Image handlers

- `CodeIgniter\Images\Handlers\GDHandler::_flatten()`
- `CodeIgniter\Images\Handlers\GDHandler::_flip()`
- `CodeIgniter\Images\Handlers\ImageMagickHandler::_flatten()`
- `CodeIgniter\Images\Handlers\ImageMagickHandler::_flip()`

### Test mocks

- `CodeIgniter\Test\Mock\MockIncomingRequest::detectURI()`
- `CodeIgniter\Test\Mock\MockSecurity::sendCookie()`

## Breaking changes: return types added for PHP 8.1 compatibility

To be compatible with the strict inheritance checks of PHP 8.1, return types were added to the following method signatures to match their parent signatures whenever possible.

- `CodeIgniter\Cookie\Cookie::offsetExists()`
- `CodeIgniter\Cookie\Cookie::offsetSet()`
- `CodeIgniter\Cookie\Cookie::offsetUnset()`
- `CodeIgniter\Cookie\CookieStore::getIterator()`
- `CodeIgniter\I18n\Time::__wakeup()`
- `CodeIgniter\Test\Filters\CITestStreamFilter::filter()`

If you extend any of these classes and override the listed methods, check that your subclass signatures remain compatible with the parents.

## Breaking changes: session handler methods updated

Also related to the strict inheritance checks of PHP 8.1, the following session handlers implementing `SessionHandlerInterface` have had their public methods modified to match the interface.

- `CodeIgniter\Session\Handlers\ArrayHandler`
- `CodeIgniter\Session\Handlers\DatabaseHandler`
- `CodeIgniter\Session\Handlers\FileHandler`
- `CodeIgniter\Session\Handlers\MemcachedHandler`
- `CodeIgniter\Session\Handlers\RedisHandler`

If you extend any of these handlers or override the relevant methods, check signature compatibility there as well.

## How to update and what to check afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Search your codebase for direct external calls to the changed database connection, image handler, and test mock methods.
- If a subclass overrides any of the changed methods, confirm that its visibility and signature match the parent class.
- If you override any of the methods that gained return types, make sure your declarations do not conflict with the added types.
- If you extend any of the listed session handlers, confirm compatibility with the public methods modified to match `SessionHandlerInterface`.
- Run your tests, especially around database access, image handling, sessions, and test mocks.
- For a complete list of changes, see the `CHANGELOG_4.1.md` file in the repository.

## Sources

- [CodeIgniter 4.1.4 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.1.4)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.1.4.html)
