---
layout: post
title: "CodeIgniter 4.2.11 Released: Security Fixes and Full PHP 8.2 Support"
date: 2022-12-22
categories: [codeigniter]
tags: [codeigniter, php, release, "4.2.11"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.2.11 was released on December 21, 2022. This release includes two security fixes, along with related breaking changes that you will want to review before updating. It also adds full support for PHP 8.2 and fixes a few bugs. If your application runs behind a proxy, or if you store sessions with the `DatabaseHandler`, `MemcachedHandler`, or `RedisHandler` driver, treat this as more than a routine patch release and read through the changes below first.

## Security Fixes

- **IP address spoofing when using a proxy** has been fixed. Attackers could spoof an IP address in this scenario. See the security advisory GHSA-ghw3-5qvm-3mqc for more information.
- **A potential session handlers vulnerability** has been fixed. See the security advisory GHSA-6cq5-8cj7-g558 for more information.

Because this release contains security fixes, it is worth scheduling the update promptly rather than letting it sit in the backlog. That applies in particular if you rely on the client IP address behind a proxy, or if session handling is central to how your application manages signed-in users. You can look up the details of each issue using the GHSA identifiers above.

## Breaking Changes

Two changes in this release can affect your existing configuration and behavior, so check them before you update.

- **The value format of `Config\App::$proxyIPs` has changed.** If you have proxy IPs configured, do not assume your current value will keep working as-is. Check the Upgrading Guide for the new format and update your application configuration accordingly.
- **The key of the session data record has changed** for the `DatabaseHandler` driver, the `MemcachedHandler` driver, and the `RedisHandler` driver. If you use any of these, review the Upgrading Guide and, after deploying, test that both existing sessions and newly created sessions behave as expected.

Both changes deserve attention alongside the security fixes. Updating without adjusting your configuration could leave proxy handling or session processing behaving differently from what you expect, so it is a good idea to verify everything in a staging environment first.

## Enhancements

- **Full support for PHP 8.2** has been added. If you have been planning to move your runtime to PHP 8.2, this release gives you a starting point. Even so, consider testing the framework update and the PHP version change separately where you can, so that any problem that surfaces is easier to attribute to one change or the other.

## Bug Fixes

- **A bug in `FileLocator::locateFile()`** has been fixed, where a similar namespace name could be replaced by another, causing a failure to find a file that exists.
- **The `RedisHandler` session class** now uses the correct config when used with a socket connection. If you connect to Redis sessions over a socket, double-check your connection after updating.

See the repo's `CHANGELOG_4.2.md` for a complete list of bugs fixed.

## How to Update and What to Check Afterwards

Update the framework with Composer:

```bash
composer update codeigniter4/framework
```

Before and after updating, work through the following checks:

- If you use `Config\App::$proxyIPs`, confirm that you have converted the value to the new format described in the Upgrading Guide, and test that the real client IP is still recognized correctly behind your proxy.
- If you manage sessions with `DatabaseHandler`, `MemcachedHandler`, or `RedisHandler`, review the session data record key change and verify that users stay signed in and that sessions are created and read back correctly.
- If you use `RedisHandler` with a socket connection, confirm that the session connection picks up the correct config.
- If your codebase uses several similarly named namespaces, make sure the related classes and files still load as expected.
- If you plan to move to PHP 8.2 at the same time, test your application's key flows thoroughly in staging before rolling the change out to production.

With security fixes included, applying this release promptly is the right call — just pair the update with a careful review of the proxy configuration and session handler changes, since those are the parts most likely to need attention in your own application.

## Sources

- [CodeIgniter 4.2.11 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.2.11)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.2.11.html)
