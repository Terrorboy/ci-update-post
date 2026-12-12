---
layout: post
title: "CodeIgniter 4.3.0 Released: Query Builder Upserts, Forge Indexes, and Stricter Defaults"
date: 2023-01-10
categories: [codeigniter]
tags: [codeigniter, php, release, "4.3.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.3.0 was released on January 10, 2023. This release adds new Query Builder and Database Forge features and changes the default Validation Rules to make the default configuration more secure. It also changes when exceptions are thrown for database errors and which exception classes can be thrown, so review the behavior changes before updating.

## Highlights

- Query Builder now supports `upsert()`, `upsertBatch()`, and `deleteBatch()`, and the `*batch()` methods can set data from a query. This was contributed by sclubricants.
- Database Forge now supports adding indexes to existing tables and naming indexes, also contributed by sclubricants.
- The default Validation Rules have been changed to Strict Rules to make the default configuration more secure.
- The conditions under which an exception is thrown when a database error occurs, and the exception classes that can be thrown, have changed.

## Behavior changes to check first

### Database exceptions and DBDebug

- Exceptions thrown by the database connection classes have been unified into `CodeIgniter\Database\Exceptions\DatabaseException`. Previously, different database drivers threw different exception classes.
- The `execute()` method of Prepared Queries now also throws `DatabaseException`. Previously, different drivers might throw different exception classes or not throw exceptions at all.
- For consistent behavior regardless of environment, `Config\Database::$default['DBDebug']` and `Config\Database::$tests['DBDebug']` are now `true` by default; previously they were `false` only in the production environment. The default value of `BaseConnection::$DBDebug` is also now `true`.
- `BaseBuilder` now throws `DatabaseException` if `$DBDebug` is `true`, rather than if `CI_DEBUG` is `true`. `DBDebug` now means whether or not to throw an exception when an error occurs; although it is unrelated to debugging, the name has not been changed.
- During transactions, exceptions are not thrown by default even if `DBDebug` is `true`. Previously, a query error would roll back all the queries and throw an exception, so managing errors or running transactions manually would not work. Use the newly added `BaseConnection::transException()` to throw exceptions during transactions.
- Deleting without a WHERE clause in Model now throws `DatabaseException` even if `CI_DEBUG` is `false`. `Model::update()` also raises a `DatabaseException` if it generates an SQL statement without a WHERE clause; Model does not support operations that update all records.
- The `InvalidArgumentException` in `BaseBuilder::_whereIn()` is no longer suppressed by configuration. Previously, it was suppressed if `CI_DEBUG` was `false`.
- `CodeIgniter\Database\BasePreparedQuery` now returns a `bool` value for write-type queries instead of a Result class object. The data structure returned by `BaseConnection::getForeignKeyData()` has also changed, and all DBMS now return the same structure.

### HTTP status codes and exit codes

- Previously, the Exception Handler used the Exception code as the HTTP status code in some cases and calculated the exit code from the Exception code. It now sets the HTTP status code to 500 and the exit code to the constant `EXIT_ERROR` (= 1) by default.
- You can change the HTTP status code or exit code by implementing `HTTPExceptionInterface` or `HasExitCodeInterface` in your Exception class.
- For example, an uncaught `ConfigException` now exits with `EXIT_CONFIG` (= 3) instead of 12, a `CastException` with `EXIT_CONFIG` (= 3) instead of 9, and a `DatabaseException` with `EXIT_DATABASE` (= 8) instead of 17.

### Time is now immutable

- The `add()`, `modify()`, `setDate()`, `setISODate()`, `setTime()`, and `sub()` methods of the `Time` class had bugs that changed the state of the current object.
- To fix these bugs, `Time` now extends `DateTimeImmutable` and is completely immutable.
- A `TimeLegacy` class has been added for backward compatibility; it behaves the same as the unmodified `Time` class.

### Other behavior changes

- The `script_tag()` and `safe_mailto()` helpers no longer output `type="text/javascript"` in the `<script>` tag.
- The `spark` file has changed due to a change in the processing of Spark commands.
- `CITestStreamFilter::$buffer = ''` no longer causes the filter to be registered to listen for streams. There is now a `CITestStreamFilter::registration()` method for this.
- `RouteCollection::resetRoutes()` now resets Auto-Discovery of Routes. Previously, once routes had been discovered, calling `resetRoutes()` never caused Routes files to be discovered again.

## Interface and method signature changes

As long as you have not extended the relevant CodeIgniter core classes or implemented these interfaces, all of these changes are backward compatible and require no intervention.

- A new `OutgoingRequestInterface`, representing an outgoing request, and a new `OutgoingRequest` class implementing it have been added. `RequestInterface` now extends `OutgoingRequestInterface`, and both `CURLRequest` and `Request` now extend `OutgoingRequest`.
- `MessageInterface` gained the missing `getProtocolVersion()`, `getBody()`, `hasHeader()`, and `getHeaderLine()` methods. `ResponseInterface` now extends `MessageInterface` and gained `getCSP()`, `getReasonPhrase()`, and `getCookieStore()`.
- The missing `CodeIgniter\Database\ResultInterface::getNumRows()` method has been added.
- `ValidationInterface` was changed to eliminate the mismatch with the Validation class: a third `$dbGroup` parameter was added to `ValidationInterface::run()`, and `setRule()`, `getRules()`, `getRuleGroup()`, `setRuleGroup()`, `loadRuleGroup()`, `hasError()`, `listErrors()`, and `showError()` were added to the interface. `Validation::loadRuleGroup()` now returns `[]` instead of `null` when `$group` is empty.
- The return types of `BasePreparedQuery::close()` and `PreparedQueryInterface` are now `bool`. `Database::loadForge()` now returns `Forge`, and `Database::loadUtils()` returns `BaseUtils`.
- The `$column` parameter in `Table::dropForeignKey()` was renamed to `$foreignName`. The second parameter of `BaseBuilder::updateBatch()` changed from `$index` to `$constraints` and now accepts `array`, `string`, or `RawSql`; extending classes should change their types likewise. The `$set` parameter of `insertBatch()` and `updateBatch()` now accepts an object representing a single row of data, and the parameters of `BaseBuilder::_updateBatch()` changed in name and type.
- In Forge, `dropKey()` gained an optional `$prefixKeyName` parameter, while `addKey()`, `addPrimaryKey()`, and `addUniqueKey()` gained an optional `$keyName` parameter. `_processPrimaryKeys()`, `_processIndexes()`, and `_processForeignKeys()` gained an `$asQuery` parameter, and the latter two now return an array.
- `API\ResponseTrait::failServerError()` now returns `ResponseInterface`. `Debug\Exceptions::__construct()` and `Services::exceptions()` now accept `ResponseInterface` instead of `Response`. The `$index` parameter of `IncomingRequest::getJsonVar()` now accepts an `array`, `string`, or `null` value.

## Enhancements

### Commands and testing

- The call handler for Spark commands was extracted from the `CodeIgniter\CodeIgniter` class, reducing the cost of console calls.
- New commands include `spark filter:check`, to check the filters for a route, and `spark make:cell`, to create a new Cell file and its view.
- The `spark routes` command now shows route names and can sort its output by Handler. Help for a spark command is available with the `--help` option, for example `php spark serve --help`.
- A `CLI::promptByMultipleKeys()` method was added to support multiple values in input, unlike `promptByKey()`. HTTP/3 is now considered a valid protocol.
- Testing gained the `StreamFilterTrait` for capturing STDOUT and STDERR streams, `CITestStreamFilter` methods for adding a filter to streams, and the `PhpStreamWrapper` for setting data to `php://stdin`.
- A `Timer::record()` method measures performance in a callable, and the common `timer()` function now accepts an optional callable.
- `TestLogger::didLog()` gained a boolean third parameter, `$useExactComparison`, which sets whether log messages are checked verbatim and defaults to `true`. A `CIUnitTestCase::assertLogContains()` method compares log messages by parts instead of as a whole.

### Database, Query Builder, and Forge

- Query Builder gained `when()` and `whenNot()` methods to conditionally add clauses to a query, and the SQL structure for `Builder::updateBatch()` was improved.
- The new `BaseBuilder::setQueryAsData()` allows `insertBatch()`, `updateBatch()`, `upsertBatch()`, and `deleteBatch()` to run from a query.
- `Forge::processIndexes()` allows creating indexes on an existing table, and index names can be set manually through `Forge::addKey()`, `Forge::addPrimaryKey()`, and `Forge::addUniqueKey()`.
- A new `Forge::dropPrimaryKey()` method drops the primary key on a table. `Forge::dropKey()` was fixed to allow dropping unique indexes, which required the DROP CONSTRAINT SQL command.
- `Forge::addForeignKey()` now includes a name parameter to set foreign key names manually; this is not supported in SQLite3. SQLSRV now automatically drops the DEFAULT constraint when using `Forge::dropColumn()`.
- SQLite3 has a new `busyTimeout` config item to set the timeout when a table is locked.
- `BaseConnection::escape()` now excludes the `RawSql` data type, allowing SQL strings to be passed into data.
- SQLite's `BaseConnection::getIndexData()` can now return a pseudo index named `PRIMARY` for an AUTOINCREMENT column, and each returned index data has a `type` property.
- `BasePreparedQuery::close()` now deallocates the prepared statement in all DBMS; previously, statements were not deallocated in Postgre, SQLSRV, and OCI8.

### Model, libraries, and helpers

- Before and after events were added to the `BaseModel::insertBatch()` and `BaseModel::updateBatch()` methods.
- A `Model::allowEmptyInserts()` method allows inserting empty data, and a new `IntBoolCast` Property Casting class was added for Entity.
- Publisher gained `replace()`, `addLineAfter()`, and `addLineBefore()` methods to modify files.
- Encryption can now decrypt data encrypted with CI3's Encryption, and `CURLRequest` gained an HTTP/2 version option.
- Helpers can now be autoloaded via `app/Config/Autoload.php`, and new Form helper functions `validation_errors()`, `validation_list_errors()`, and `validation_show_error()` display Validation errors.

## How to update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the following:

- Confirm that database errors now throw exceptions with the new `DBDebug` defaults, and that code catching `DatabaseException` behaves as intended. If you need exceptions during transactions, consider `BaseConnection::transException()`.
- Review any scripts or code that depend on HTTP status codes or exit codes, including the new defaults of 500 and `EXIT_ERROR` (= 1) and the changed exit code examples above.
- Look for code that assumed a `Time` object would change in place, and consider `TimeLegacy` if you need the previous behavior.
- Check Model updates and deletes without a WHERE clause, the switch of the default Validation Rules to Strict Rules, the return structure of `getForeignKeyData()`, and the `bool` return value of Prepared Queries for write-type queries.
- If you extended core classes or implemented the affected interfaces, adjust your code for the interface and signature changes above. If your tests capture streams, also check `CITestStreamFilter::registration()`.

## Sources

- [CodeIgniter 4.3.0 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.3.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.3.0.html)
