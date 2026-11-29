# Changelog

## [Unreleased] — from 2612a02 to 2d8fb72 (2026-11-29)

### Changed
- The "reorder" button in the feedback email now uses the order's standard link instead of a dedicated copy-order link. This simplifies how an order is copied from the email. The button only shows when that link is available.
- The `sunnysideup/ecommerce` requirement is now pinned to the `5.x-dev` branch instead of any version (`*`). This aligns the module with Silverstripe 5.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`. No lock file delta was supplied, so resolved versions are unknown.

### ⚠️ Review carefully
- The feedback email template no longer uses `CopyOrderLink`. Check that the `Link` value on the order points to the right place, because customers use this button to reorder. Send a test email to confirm.
- The `5.x-dev` constraint is a development branch. It can make installs less stable, and it may conflict with projects that use other versions of the ecommerce module.

---
To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
