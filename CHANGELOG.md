# Changelog

All notable changes to `codebar-ag/laravel-odoo` will be documented in this file.

## v14.1.0 - 2026-12-08

### Changed
- PHP 8.6 and later are supported (`require.php` `^8.5`).

## v14.0.0 - 2026-12-08

The version jumps from v1.x to v14 to align with the codebar package fleet.

### Breaking
- PHP 8.5 and Laravel 13 are required; older versions are no longer supported (PHP 8.4 is dropped).

### Dependencies
- Direct dependencies are already at their newest allowed versions (no tracked `composer.lock`).

## v1.13.0 - 2026-12-08

### Fixed
- Model and method names are encoded in JSON-2 endpoint paths (only invalid names are percent-encoded).
- The connector API key is marked as `#[SensitiveParameter]`.

### Changed
- GitHub Actions pinned to their current releases; the test suite runs without a coverage driver and `composer test` excludes the live API tests.

**Full Changelog**: https://github.com/codebar-ag/laravel-odoo/compare/v1.12.1...v1.13.0

## v1.12.1 - 2026-10-04

### What's Changed
* Add JSON-2 search_read, write, create and method call requests by @StanBarrows in https://github.com/codebar-ag/laravel-odoo/pull/15
* Docs: complete README (contacts, every request, connector helpers) by @StanBarrows in https://github.com/codebar-ag/laravel-odoo/pull/16

**Full Changelog**: https://github.com/codebar-ag/laravel-odoo/compare/v1.10...v1.12.1
