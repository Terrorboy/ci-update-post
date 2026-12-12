---
layout: post
title: "CodeIgniter 4.7.2 Released: CSRF Filter JSON Body Corruption Fixed"
date: 2026-03-24
categories: [codeigniter]
tags: [codeigniter, php, release, "4.7.2"]
lang: en
image: /assets/images/codeigniter-update.jpg
---

CodeIgniter 4.7.2 was released on March 24, 2026. The item that deserves particular attention in the release notes is a fix for a bug in which the CSRF filter could corrupt a JSON request body. Summarised in one sentence, that may sound like a narrow correction, but for an application handling API traffic it is the kind of fault that can be surprisingly confusing in practice: CSRF token verification succeeded, yet the application could then be unable to read an otherwise valid JSON payload. If you run JSON endpoints that receive the token in a header, this update is worth reviewing promptly.

## Bug fixed

- **A CSRF filter bug classified as Security has been fixed.** When the CSRF token was provided through the `X-CSRF-TOKEN` header, the CSRF filter could corrupt the JSON request body after successful verification. As a result, `IncomingRequest::getJSON()` could fail even on a valid `application/json` request.

The timing of the failure is the important detail here. This was not a case of a bad token causing the request to be rejected during verification. According to the release notes, verification completed successfully, but the JSON body needed by later stages could be corrupted in the process. From a developer's point of view, that makes the problem easy to chase in the wrong place: you can inspect how the token is issued and sent without finding anything wrong. If the client is sending correct JSON as an `application/json` request and the server still fails when reading the body, the handling that happens before your application code becomes a prime suspect.

To work out quickly whether you are affected, check whether these conditions occur together:

- The request body is JSON and is sent as an `application/json` request.
- The CSRF token is supplied in the `X-CSRF-TOKEN` header.
- The request passes verification by the CSRF filter.
- Application code reads the body using `IncomingRequest::getJSON()`.

If you have endpoints using that combination, they are directly in scope for this fix. If you do not use that combination, the direct impact of this particular item may be limited. Even so, the release notes point readers to the repository's `CHANGELOG.md` for the complete list of bugs fixed, so it is safer to review that full list rather than deciding whether to update based on this item alone.

## How to read the Security label

The release notes mark this fix as **Security**. The description, however, is not about CSRF verification being bypassed. What the notes actually state is that the JSON body could be corrupted after successful verification, causing `IncomingRequest::getJSON()` to fail on valid requests. It is therefore closer to the notes to understand this as a bug in which a security filter's processing damaged the body of a legitimate request, rather than expanding it into a claim that token verification could be skipped.

The notes also do not describe this as an urgent update, and they do not include a separate GHSA identifier. That does not mean affected applications should put the update off. Because valid JSON requests could fail, it makes practical sense to move this ahead of a routine update if you have endpoints that meet the conditions above. If those conditions do not apply to you, review the complete list in `CHANGELOG.md` and then apply the release through your normal deployment process.

## Updating and what to check afterwards

You can update the framework with the following command:

```bash
composer update codeigniter4/framework
```

Before updating, it helps to identify where your application combines the `X-CSRF-TOKEN` header with a JSON body. That gives you a clear target for verification afterwards. Where possible, reproduce the same request in a test environment before applying the change in production, and compare the behaviour before and after the update. Make the test request match the real client as closely as you can: if the token delivery method or the body format differs, the test may never exercise the processing path you actually need to check.

After updating, we recommend checking at least the following:

- Send a valid `application/json` body together with the `X-CSRF-TOKEN` header, and confirm that a request passing CSRF verification is processed normally.
- Confirm that code using `IncomingRequest::getJSON()` receives the expected JSON data and completes its subsequent processing.
- Confirm that the CSRF verification failure cases your application already expects are still handled in the same way. Checking only the success case would cover the body-corruption issue, but could miss a broader regression in verification behaviour.
- Run your existing tests for any other request formats or token delivery paths your application uses. The condition identified in the notes is the combination of a header token and a JSON body, but basic regression testing after an update remains worthwhile.
- Review the complete list of bugs fixed in the repository's `CHANGELOG.md` and check whether any other items are relevant to your application.
- After deployment, watch for any increase in error logs or abnormal responses related to JSON body handling, particularly on endpoints that receive the CSRF token in a header.

In short, the key point in these release notes is the fix for JSON bodies being corrupted after successful CSRF verification. If you have JSON endpoints using the `X-CSRF-TOKEN` header, verify that path directly after updating. Even if the conditions do not apply to you, checking the full list in `CHANGELOG.md` and updating in a planned way is a safe way to take in this fix.

## Sources

- [CodeIgniter 4.7.2 release notes](https://github.com/codeigniter4/framework/releases/tag/v4.7.2)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.7.2.html)
