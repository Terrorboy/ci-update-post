---
layout: post
title: "CodeIgniter 4.6.5 Released: Child Seeder Connection and CSP Nonce Fixes"
date: 2026-02-01
categories: [codeigniter]
tags: [codeigniter, php, release, "4.6.5"]
lang: en
image: /assets/images/codeigniter-update.jpg
---

CodeIgniter 4.6.5 was released on February 1, 2026. The release notes list bug fixes in two areas that can be easy to overlook during a routine update: database seeding and Content Security Policy (CSP) nonce generation. Both fixes address behavior that may differ from what your application code appears to request, so they are particularly worth reviewing if you seed a non-default database group or rely on CSP nonces in your HTTP responses. The notes also point to the repository's `CHANGELOG.md` for the complete list of bugs fixed, so check that file as part of your update rather than treating the items below as the whole story.

## Bug fixes

The release notes group the items below under “Bugs Fixed”: one for Database and one for HTTP. For an application team, the practical question is therefore not only whether the update installs cleanly, but also whether behavior that your code already depends on becomes more consistent with the configuration or specification you intended.

### Database: child seeders now receive the selected connection

- **What changed:** `Seeder::call()` did not pass the database connection to child seeders. As a result, those child seeders used the default connection instead of the connection specified through `Database::seeder('group')`. Version 4.6.5 fixes that propagation problem.
- **Why it matters:** A parent seeder can make the intended target look clear at the top level while delegated work quietly follows a different connection. That mismatch is especially easy to miss when the default connection is valid and the seeder run does not fail: the command can appear to succeed even though child seeders were not using the group you selected. After the update, the selected connection is the one that should be carried through the call chain.
- **Check this first if:** you call seeders for a named database group, split seeding across parent and child seeders, or maintain different default and seeding targets across environments. The more your setup depends on keeping those targets separate, the more important it is to test the actual destination of every child seeder rather than only checking that the parent completed without an error.
- **What to verify:** In a disposable or staging database, run a representative parent seeder against a non-default group and confirm that its child seeders affect that group, while the default connection remains unchanged where you expect it to. If you previously added a workaround because child seeders ignored the selected connection, review that workaround after updating. It may now be unnecessary, or it may obscure which connection is intended, even if the final result still looks correct.

### HTTP: CSP nonces now use base64 encoding

- **What changed:** Content Security Policy nonce generation now uses base64 encoding instead of hexadecimal encoding. The release notes describe this update as ensuring compatibility with CSP specifications.
- **Why it matters:** This is a change to the encoded format of the nonce. That distinction matters for anything around your application that assumes the old format. Tests, snapshots, regular expressions, validation rules, log filters, or downstream checks that expect only hexadecimal characters may reject or misread a correctly generated nonce after the update, even when the application itself is behaving as intended.
- **Check this first if:** your responses use CSP nonces and your test suite or monitoring makes assumptions about their shape. Search for assertions and patterns tied to hexadecimal output before you update, and identify representative pages or responses where you can inspect the policy after the change. Avoid treating a changed nonce value alone as a failure; the important question is whether the nonce is generated and used consistently.
- **What to verify:** Load representative responses that rely on a CSP nonce, compare the nonce in the policy with the nonce used in the response, and check the browser console for new CSP errors. If an automated test fails only because it hard-codes the old hexadecimal format, update the expectation to reflect the documented base64 encoding rather than weakening the underlying CSP check.

## How to update and what to check afterwards

Update the framework package with Composer:

```bash
composer update codeigniter4/framework
```

Then work through the checks that correspond to the two fixes above:

1. **Review the complete list.** The release notes point to the repository's `CHANGELOG.md` for the complete list of bugs fixed. Read it before deploying so that an item beyond the Database and HTTP fixes above does not surprise you in production.
2. **Test parent and child seeders together.** Use a safe environment and a non-default group where possible. Confirm the destination of the child seeders, not just the exit status of the parent, and re-check any workaround you added for the old connection behavior.
3. **Test CSP responses and format assumptions.** Inspect representative policies and nonce usage, watch for browser CSP errors, and update tests or patterns that still require hexadecimal nonces. Keep the checks meaningful: they should confirm consistent nonce use, not merely accept any string.
4. **Run your relevant automated tests.** Give particular attention to database seeding and HTTP response tests, then follow your normal review and deployment process. If a failure appears, separate an expected format change from a genuine mismatch between the selected database group, the CSP policy, and the response.

The release notes do not describe 4.6.5 as an urgent security update, so there is no need to present it to your team that way based on these notes alone. Still, both listed fixes concern trust in configuration: seeders should run against the connection you selected, and CSP nonces should use the encoding described as compatible with the specification. If either area applies to your application, treat the update as a small but deliberate change, verify the affected behavior, and then deploy with confidence.

## Sources

- [CodeIgniter 4.6.5 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.6.5)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.6.5.html)
