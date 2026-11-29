# Changelog

## [Unreleased] — from c6ca65b to c2cf15a (2026-11-29)

### Added
- Signup pages are no longer cached by the page cache, so forms and security tokens are always fresh.
- The API test tool now asks for confirmation (a POST with a security token) before running, since it creates and deletes lists, subscribers and campaigns in Campaign Monitor.
- Pre-loading an email address via AJAX is now rate-limited to 5 addresses per visitor per hour.

### Changed
- Pre-loading an email address via AJAX now requires a POST request with a valid security token, and the email must be a valid address.
- Existing members can only be edited or (un)subscribed from the signup form when the `allow_to_add_to_existing_member_without_logging_in` config option is enabled (previously controlled by `MustBeLoggedInToAddSubscription`).
- The API test tool is restricted to administrators (was anyone with CMS access) and returns a 404 on live sites.
- Submitted email addresses are trimmed and type-checked rather than SQL-escaped by hand.

### Fixed
- Removed manual SQL escaping of values that the ORM already escapes, avoiding double escaping of emails and member field values.
- Campaign view pages now only show campaigns that have been sent and are not hidden; others return 404.

### Dependencies
- `sunnysideup/campaignmonitor-api`: `dev-master` -> `5.x-dev` (aligned with SilverStripe 5).

### ⚠️ Review carefully
- Security/permission changes: test controller now ADMIN-only, POST-confirmed and disabled on live; unpublished campaigns are no longer publicly viewable.
- Behaviour change: the logic for existing members at signup now depends on `allow_to_add_to_existing_member_without_logging_in`. Check this config is set as intended, since the old `MustBeLoggedInToAddSubscription` setting no longer governs this check.
- AJAX email pre-load clients must now send POST with the security token, or they will receive `ERROR`.
- The page cache is disabled for signup pages, which may affect performance.
- The API connector dependency constraint changed branch; verify installs resolve correctly.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
