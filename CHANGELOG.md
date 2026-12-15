# Changelog

All notable changes to `laranail/license-verifier-ui` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- A guard now keeps literal credentials out of the tests, and keeps every generated credential's
  purpose a single word, because secret scanners cannot tell a test password from a leaked one.
  `laranail/package-tools`, which ships it, is now required at `^0.1.10`.
- The Filament preset's licence page dispatches its browser event as `laranail-license-verifier-ui:license-updated` (`BaseLicensePage::LICENSE_UPDATED_EVENT`). The bare `license-updated` is still sent beside it and is deprecated (`LEGACY_LICENSE_UPDATED_EVENT`), removed no earlier than the next minor after 0.1.
- `laravel/framework ^13.0` is now declared in `require`. `src/` uses `Dispatchable`, `FormRequest` from `Illuminate\Foundation`, which no `illuminate/*` component ships, so the dependency only arrived through the host application.
- **Newly generated packages name their routes `laranail-license-verifier-ui.*`** (Blade) and
  `laranail-license-verifier-ui-vue.*` (Vue), instead of `license-verifier.*` and
  `license-verifier-vue.*`. Route names share one flat registry with the host application and
  every other package, so a bare prefix could be silently replaced. Only new output changes: a
  package generated earlier carries the old prefix in its own config and views, and the base
  providers still fall back to it. `GeneratedPackage::legacyRouteNamePrefix()` names it.

- The PHP floor is `^8.4.1`, up from `^8.4`. `laranail/package-tools` and `laranail/console`
  are `^8.4.1`, so a resolver that took the manifest at its word and pinned the platform to
  8.4.0 could not install them. Dependabot does exactly that, and had been failing on it.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- Dependabot's composer update no longer fails with `dependency_file_not_resolvable`. The four
  presets were pulled in as `require-dev` path repositories, and each requires
  `laranail/license-verifier-ui ^0.1` back. Dependabot cannot set `COMPOSER_ROOT_VERSION`, so
  Composer saw the root as `1.0.0` and no preset could install. The root now loads each preset's
  `src/` through `autoload-dev` (PSR-4), so no root version is needed, and the
  `COMPOSER_ROOT_VERSION` workaround is gone from CI. The published package is unchanged.
- The end-to-end boot tests register each generated provider and then refresh the route name
  lookups, as Laravel does after boot. They registered it after boot without refreshing, and
  passed only while nothing had resolved `url` first; on a fresh dependency set seven went red
  with `Route [license-verifier.activate] not defined`.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/license-verifier-ui/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/laranail/license-verifier-ui/compare/v0.1.0...v0.1.1
