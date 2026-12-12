---
layout: post
title: "CodeIgniter 4.0.0 Released (February 24, 2020)"
date: 2020-02-24
categories: [codeigniter]
tags: [codeigniter, php, release, "4.0.0"]
lang: en
image: /assets/images/codeigniter-update.jpg
---
CodeIgniter 4.0.0 was released on February 24, 2020. Here is a summary of the enhancements and repository changes included in this release.

## Enhancements

- **Updated welcome view**: The welcome view file has been updated.
- **Debug Toolbar dark mode**: The Debug Toolbar now supports dark mode.
- **New validation rule**: A new `alpha_numeric_punct` validation rule has been added.
- **Kint updated**: Kint was updated from the 2.x branch to the latest 3.x branch, with a new config file to specify options.
- **More getting-started docs**: Additional documentation for getting started is now available.
- **CLI fix**: The CLI was fixed to better handle complex arguments.
- **File class improvements**: Improvements were made to the File class.
- **New `model()` helper**: A new `model()` helper method makes it easy to work with singleton Models.
- **Tests reorganized**: Tests were completely reorganized to make app-level tests simpler out of the box.

## Repository changes

- **devstarter deprecated**: The devstarter repo has been deprecated.
- **Automated changelog**: An automated changelog is now generated in the `CHANGELOG.md` file in the main repo. See that file for more details.

## How to update

Update with Composer:

```bash
composer update codeigniter4/framework
```

After updating, check the new Kint config file if you need to specify options, and run your app-level tests against the reorganized test structure. It is also worth verifying any CLI commands that pass complex arguments, and comparing the updated welcome view file if you have customized your own. Finally, keep in mind that the devstarter repo has been deprecated if any part of your workflow still refers to it.

## Sources

- [CodeIgniter 4.0.0 release notes](https://github.com/codeigniter4/framework/releases/tag/4.0.0)
- [Official changelog](https://codeigniter.com/user_guide/changelogs/v4.0.0.html)
