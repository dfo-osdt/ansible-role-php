# Changelog

All notable changes to this role, newest first. Consumers track `main`; entries are dated.

## 2026-12-18

### Security

- Raise `php_min_versions` to 8.4.29 and 8.5.14, the 17 Dec 2026 security releases: 15 CVEs, 5 of them critical
  (CVE-2026-151070, CVE-2026-128988, CVE-2026-151113, CVE-2026-150630, CVE-2026-150691).
  This also covers the 19 Nov 2026 releases 8.4.28 and 8.5.13, which fixed PHP-FPM issues among others
  (CVE-2026-129291, CVE-2026-129289).

## 2026-10-21

### Added

- Install PHP 8.4 or 8.5, PHP-FPM and extensions from packages.sury.org on Ubuntu jammy, noble and resolute, using a deb822 source.
- Remove ondrej/php PPA sources and the old one-line `sury-php.list`.
- Upgrade only the installed `php<version>-*` packages, and set `php_upgraded`.
- Fail the play when PHP is older than `php_min_versions`: 8.4.27 and 8.5.12 (GHSA-w8hw-w9fx-j79w, GHSA-6wmf-4rv5-p3rp).
- `php_ini` override file, `php_ini_legacy_files` cleanup, and a templated `www` pool tested with `php-fpm -t` before restarting.
- Composer install with installer signature verification and `php_composer_min_version`.
- `extras/snapshot_php.yml` to compare a server's PHP before and after a change.
