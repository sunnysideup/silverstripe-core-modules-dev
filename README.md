# Core dev modules

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-core-modules-dev.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-core-modules-dev)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-core-modules-dev/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-core-modules-dev/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-core-modules-dev/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-core-modules-dev?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/core-modules-dev/version)](https://packagist.org/packages/sunnysideup/core-modules-dev)
[![License](https://poser.pugx.org/sunnysideup/core-modules-dev/license)](https://packagist.org/packages/sunnysideup/core-modules-dev)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/core-modules-dev/d/monthly)](https://packagist.org/packages/sunnysideup/core-modules-dev)

## TL;DR

Require this module as a dev-only requirement in your composer file!

## Requirements

See [composer.json](composer.json) for details.

External broken link reporting is provided by `silverstripe/reports` 6.3 and
later. Do not install `silverstripe/externallinks` alongside it: both modules
declare the same database tables. When migrating existing external-link reports,
configure Silverstripe's `classname_value_remapping` for their three models and
run a populated database build.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require --dev sunnysideup/core-modules-dev
```

### Configuration

In the `_config` folder you will find the `core-modules-dev.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `core-modules-dev.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
