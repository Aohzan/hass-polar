# Changelog

## [2.4.1](https://github.com/Aohzan/hass-polar/compare/2.4.0...2.4.1) (2026-12-30)

### Bug Fixes

* install from the release archive ([#34](https://github.com/Aohzan/hass-polar/issues/34)) ([9d45062](https://github.com/Aohzan/hass-polar/commit/9d45062c82d4137d974961682feba6e3fb363399))

## [2.4.0](https://github.com/Aohzan/hass-polar/compare/2.3.0...2.4.0) (2026-11-22)

### Features

* expose the detailed sport of the exercises ([#24](https://github.com/Aohzan/hass-polar/issues/24)) ([14c7f1b](https://github.com/Aohzan/hass-polar/commit/14c7f1b77ec6f6487848343fa80f20d26d8d406c)), closes [#23](https://github.com/Aohzan/hass-polar/issues/23)

## [2.3.0](https://github.com/Aohzan/hass-polar/compare/2.2.0...2.3.0) (2026-11-07)

### Features

* require Home Assistant 2026.11 ([557c339](https://github.com/Aohzan/hass-polar/commit/557c339226de1a34923a1074d8406e77da181464))

## [2.2.0](https://github.com/Aohzan/hass-polar/compare/2.1.0...2.2.0) (2026-10-27)

### Features

* modernize the integration for Home Assistant 2026.10 ([cca1101](https://github.com/Aohzan/hass-polar/commit/cca11011cd0399f9164aaedb649cbbd6d64fc8fe))
* ship the brand images with the integration ([d6dc1a3](https://github.com/Aohzan/hass-polar/commit/d6dc1a3f11a375e4114d932ec282a868752b473d))

### Bug Fixes

* keep the daily activities read when the transaction commit fails ([791f31f](https://github.com/Aohzan/hass-polar/commit/791f31f6757b64c8c5bbf5e754a9dde9ce8994de))
* only ask to link the account again when Polar rejects the token request ([2edb709](https://github.com/Aohzan/hass-polar/commit/2edb7095e7a119d95c5242ad9bb2fe87f87c0132))
* redact the body measurements and user URLs from the diagnostics ([56a12f4](https://github.com/Aohzan/hass-polar/commit/56a12f41341be231429a731101abdf8cd2365db4))
* report rejected client credentials when linking the account ([189a7dd](https://github.com/Aohzan/hass-polar/commit/189a7dd941dcd96596ee10d1d6738a210cab0022))
* retry the heart rate and cardio load requests that failed ([647de73](https://github.com/Aohzan/hass-polar/commit/647de7321b31372eb5b19e0df1e20d2e07ba2f49))

## [2.1.0](https://github.com/Aohzan/hass-polar/compare/2.0.1...2.1.0) (2026-10-13)

### Features

* expose the exercises of the last 30 days ([c1e8f2a](https://github.com/Aohzan/hass-polar/commit/c1e8f2ac69396b94beff40116a8f0ba944e0ddff))

## [2.0.1](https://github.com/Aohzan/hass-polar/compare/2.0.0...2.0.1) (2026-10-06)

### Bug Fixes

* read Polar timestamps without time zone as UTC ([aab930c](https://github.com/Aohzan/hass-polar/commit/aab930c7468812e95e4f5a393164151745e6654d))

## [2.0.0](https://github.com/Aohzan/hass-polar/compare/1.5.0...2.0.0) (2026-10-06)

### ⚠ BREAKING CHANGES

* new account links (setup or reauthentication) require
https://my.home-assistant.io/redirect/oauth as authorization callback URL in
the Polar AccessLink client. The last exercise sensor is now a timestamp and
the daily activity duration a numeric duration.

* ci: install isodate for tests

* feat: add last sync diagnostic sensor

### Features

* use Home Assistant OAuth2 flow and improve robustness ([#18](https://github.com/Aohzan/hass-polar/issues/18)) ([4e8bb1e](https://github.com/Aohzan/hass-polar/commit/4e8bb1e898dda5e3b3bf950aa6894ed51f029c40))

## [1.5.0](https://github.com/Aohzan/hass-polar/compare/1.4.1...1.5.0) (2026-10-06)

### Features

* credentials check, new sensors and history import ([#17](https://github.com/Aohzan/hass-polar/issues/17)) ([d91c9cf](https://github.com/Aohzan/hass-polar/commit/d91c9cff4378d541db78c17b7d82ba7ae2c29853))

## [1.4.1](https://github.com/Aohzan/hass-polar/compare/1.4.0...1.4.1) (2026-01-30)

### Bug Fixes

* remove URL from translations files ([#13](https://github.com/Aohzan/hass-polar/issues/13)) ([7f7589b](https://github.com/Aohzan/hass-polar/commit/7f7589b8a8155f58d01382eb1d7adff37c7fdec1))

## [1.4.0](https://github.com/Aohzan/hass-polar/compare/1.3.2...1.4.0) (2025-04-23)

### Features

* add release ([135dff9](https://github.com/Aohzan/hass-polar/commit/135dff9a888e5e94399315fcf383e50ef32b9a18))

### Bug Fixes

* OptionsFlow deprecated code ([59151fa](https://github.com/Aohzan/hass-polar/commit/59151fa6d5d6b8055096d5d7abf740ea5bccc6e2))

## 1.3.2

- fix revert of score unit

## 1.3.1

- fix entry unique id (needs two restarts)

## 1.3.0

- fix local storage path

## 1.2.1

- fix deviceinfo

## 1.2.0

- add `score` unit of measurement for sleep score

## 1.1.0

- fix url callback building
- fix device and state class for entities
- add default icons to entities
- update translations and README

## 1.0.0

- stable release
- fix last exercise entity name

## 0.2.0

- Allow to customize URL for callback
- Fix trailing slash

## 0.1.2

- Improve code quality

## 0.1.1

- Fix HACS manifest

## 0.1.0

- Beta release
