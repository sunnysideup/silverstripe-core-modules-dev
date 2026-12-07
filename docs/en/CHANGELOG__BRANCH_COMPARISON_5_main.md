# Breaking changes: 5 -> main

Compared: `5` (06c70d5) -> `main` (ef3c60e), generated 2026-12-07.

## Summary

This recipe moves from Silverstripe framework 5 to 6 and from `5.x-dev` module versions to `dev-main`. Only `composer.json` changes in a way that matters.

## Breaking changes

### Composer

- `silverstripe/framework` constraint changed from `^5` to `^6`. Sites must be on, or upgrade to, Silverstripe 6 (which also raises the minimum PHP version). Projects that are still on framework 5 cannot install this branch.
- `silverleague/ideannotator` constraint changed from `^3.6` to `^4`. Major version jump; check its upgrade notes and any config you have for it.
- All `sunnysideup/*` requirements changed from `5.x-dev` to `dev-main`: `sswebpack_engine_only`, `delete-members`, `vardump`, `templateoverview`, `typography`, `cleanup-tables`, `gitignore`, `spring-clean-recipe`, `database-share-clean-up`. These are the SS6-compatible branches of those modules and may contain their own breaking changes. Update any root constraints or aliases that pinned `5.x-dev`.
- New requirements added: `sunnysideup/classname-fixer` (`dev-main`) and `sunnysideup/migrate-from-fqcn-to-short-tablename` (`dev-main`). They are installed automatically. Review what they do to class names and table names before running them on a database. (unconfirmed)
- The `suggests` block was removed and replaced with `suggest`. The `phpunit/phpunit` ^11.3 suggestion was dropped. This is informational only. If you relied on that suggestion, require PHPUnit yourself.
