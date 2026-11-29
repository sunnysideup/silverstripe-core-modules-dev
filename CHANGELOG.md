# Changelog

## [Unreleased] — from 246c3d3 to 06c70d5 (2026-11-29)

### Added
- A one-step `compress-and-anonymise-database` script (exposed as a composer `bin`). It runs the database share clean-up task (anonymising data, removing old versions and obsolete tables) and then the data integrity tasks (deleting obsolete tables and all versions, removing orphaned many-many rows), and finally clears changesets older than 90 days. This makes it easy to produce a small, safe copy of a database for sharing.
- The module now pulls in `sunnysideup/spring-clean-recipe` and declares `silverstripe/framework` `^5` as an explicit requirement.
- A warning message is printed if the module is loaded outside dev mode, since it is meant for development only.

### Changed
- Sunnysideup dependencies are now pinned to the `5.x-dev` branches instead of `dev-master`/`dev-main`.
- `silverleague/ideannotator` is constrained to `^3.6` instead of `*`.
- `roave/security-advisories` has been replaced by `sunnysideup/security-advisories`.
- `phpunit/phpunit` moved from a hard requirement to a suggestion (`^11.3`).

### Removed
- Hard requirements on `phpunit/phpunit`, `squizlabs/php_codesniffer`, `phpstan/extension-installer`, `sunnysideup/dataintegritytests`, and `oddnoc/silverstripe-artefactcleaner`.

### Fixed
- The `compress-and-anonymise-database` script now points at the correct task link.

### Dependencies
- Added: `silverstripe/framework` ^5, `sunnysideup/spring-clean-recipe` 5.x-dev, `sunnysideup/security-advisories` dev-latest.
- Updated: `silverleague/ideannotator` * -> ^3.6; `sunnysideup/sswebpack_engine_only`, `delete-members`, `vardump`, `templateoverview`, `typography`, `cleanup-tables`, `gitignore`, `database-share-clean-up`: dev-master/dev-main -> 5.x-dev.
- Removed: `phpunit/phpunit` (now only suggested, ^11.3, previously ^9.6), `squizlabs/php_codesniffer`, `phpstan/extension-installer`, `sunnysideup/dataintegritytests`, `oddnoc/silverstripe-artefactcleaner`, `roave/security-advisories`.
- No major version bumps are confirmed (the lock file was not in the diff). Note the suggested PHPUnit moves from 9.x to 11.x.

### ⚠️ Review carefully
- The new `compress-and-anonymise-database` script is data-destructive: it deletes versions, obsolete tables, orphaned rows and old changesets, and anonymises user data. It runs with `forreal=on`, so only run it on a copy of the database, never production.
- The module now echoes a message to output when loaded outside dev mode, which could leak into responses or CLI output on production if installed there.
- Dropped packages (`dataintegritytests`, `artefactcleaner`, PHPUnit, CodeSniffer, PHPStan installer) may break projects or the script's `dataintegritytest` tasks that relied on them being installed transitively.
- Switching to `5.x-dev` branches and replacing the security advisories package changes which versions install, and the advisory blocking behaviour may differ.
