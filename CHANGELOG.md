# Changelog

## [0.3.1](https://github.com/unified-systems-com/identity-core-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([3634012](https://github.com/unified-systems-com/identity-core-tap/commit/36340129d384efc7c0ecebe24d31633df2ee00c9))
* require tap 0.10.0 ([3dfb820](https://github.com/unified-systems-com/identity-core-tap/commit/3dfb820cd64cfd00c1e41058834d052aa13341d1))

## [0.3.0](https://github.com/unified-systems-com/identity-core-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([65d89de](https://github.com/unified-systems-com/identity-core-tap/commit/65d89de3dc9e41b1ab0c99432794a6581ca11ea5))

## [0.2.1](https://github.com/unified-systems-com/identity-core-tap/compare/v0.2.0...v0.2.1) (2026-12-07)


### Bug Fixes

* raise the tap floor to v0.7.1 (tap[#1760](https://github.com/unified-systems-com/identity-core-tap/issues/1760)) ([2e2eef4](https://github.com/unified-systems-com/identity-core-tap/commit/2e2eef4209465111290ebbb896ff9e91b0192dcc))
* raise the tap floor to v0.7.1 (tap[#1760](https://github.com/unified-systems-com/identity-core-tap/issues/1760)) ([b33d911](https://github.com/unified-systems-com/identity-core-tap/commit/b33d911c6ef52814feeca9632517c53f8e545aef))

## [0.2.0](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.9...v0.2.0) (2026-11-29)


### ⚠ BREAKING CHANGES

* needs TAP >= 0.6.0; a database holding the pre-reset chain must be reloaded.

### Features

* reset to one 0001_baseline at the TAP 0.6.0 floor ([f909d64](https://github.com/unified-systems-com/identity-core-tap/commit/f909d6455c28c1f54a49e9323b082c7e4968e925))

## [0.1.9](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.8...v0.1.9) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([eeeaf5c](https://github.com/unified-systems-com/identity-core-tap/commit/eeeaf5c0ce27d78797bfb915dd86dedf72cdfb9a))
* ship the history event-time migration on the tap v0.5.0 floor ([40f6ede](https://github.com/unified-systems-com/identity-core-tap/commit/40f6eded3e14ce8337611b5a15907aefeb9fd6a7))

## [0.1.8](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.7...v0.1.8) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([7a6524c](https://github.com/unified-systems-com/identity-core-tap/commit/7a6524cdbf571b3722b1102741782db5cb41ac55))
* declare event time for every model (tap v0.4.7) ([59c2ac1](https://github.com/unified-systems-com/identity-core-tap/commit/59c2ac12491cc7279cd3265d103d6a2ae47ad90f))
* tap v0.4.9 — spine copies migration, format "1" documents ([055c205](https://github.com/unified-systems-com/identity-core-tap/commit/055c2054dbb054025ce9a37c3601a7ce7046ff64))
* tap v0.4.9 — spine copies migration, format "1" documents ([5026000](https://github.com/unified-systems-com/identity-core-tap/commit/5026000787d6b17c067f5485cb718ecf93d6ae18))


### Documentation

* **ci:** nightly caller comment matches core v0.4.7's release and migrations rows ([38b215f](https://github.com/unified-systems-com/identity-core-tap/commit/38b215ffa56741dc57b544c3e2e5c19b96b5adb4))

## [0.1.7](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.6...v0.1.7) (2026-11-13)


### Features

* declare Dimension nodes for this plugin's dimension keys ([#41](https://github.com/unified-systems-com/identity-core-tap/issues/41)) ([2210ec8](https://github.com/unified-systems-com/identity-core-tap/commit/2210ec80043efcd099a7e179f83ef9b6fb4c73e7))
* email address, mailbox and phone number types, and the edges that tie records to them ([5da1d87](https://github.com/unified-systems-com/identity-core-tap/commit/5da1d8792977d59ac2af5565d68149006d05d23e))
* email address, mailbox and phone number types, and the edges that tie records to them ([4fb9c4b](https://github.com/unified-systems-com/identity-core-tap/commit/4fb9c4b36e9f310bd25912e47ab6d46ac70d32b6))


### Bug Fixes

* a malformed local part or domain label is not an email address ([b11fc24](https://github.com/unified-systems-com/identity-core-tap/commit/b11fc24d2852b9d329e37ec5191b8be9629333b1))
* the canonical email form is stable, and an unquoted local part holds only what RFC 5322 allows ([d6207cc](https://github.com/unified-systems-com/identity-core-tap/commit/d6207cc4db4b3bbea483744b8512b02eb13e2806))
* the migration depends on the plugin's minimum tap, and the spec owns the case-folding choice ([0eed42f](https://github.com/unified-systems-com/identity-core-tap/commit/0eed42f1cb5fce30992e49f1ecb0e87480e6e476))

## [0.1.6](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.5...v0.1.6) (2026-10-21)


### Features

* **team:** ANSWERS_FOR_DIMENSION, a team to a dimension node ([bcf5215](https://github.com/unified-systems-com/identity-core-tap/commit/bcf521537783f9fabd7c659b78485729f6ad7a59))
* **team:** ANSWERS_FOR_DIMENSION, a team to a dimension node [via Claude Code] ([df6a9f9](https://github.com/unified-systems-com/identity-core-tap/commit/df6a9f911a454d0647361d07b3e5ef6003c162ea))


### Documentation

* **spec:** drop the unverifiable approval attribution [via Claude Code] ([f38c6fd](https://github.com/unified-systems-com/identity-core-tap/commit/f38c6fd49dfe7bf25d7027d9ffb29610543573f2))
* **spec:** drop the unverifiable approval attribution from responsible-6 ([3ce6e21](https://github.com/unified-systems-com/identity-core-tap/commit/3ce6e212b57c5822d2e2a8e8db0c1e235a4b20a7))

## [0.1.5](https://github.com/unified-systems-com/identity-core-tap/compare/v0.1.4...v0.1.5) (2026-10-21)


### Features

* **team:** identity_core team model, BELONGS_TO_TEAM and LEADS_TEAM edges [via Claude Code] ([a1ac92f](https://github.com/unified-systems-com/identity-core-tap/commit/a1ac92f11c2c37c94bcc6b6956d40e4d011b9986))
* **team:** the team model, BELONGS_TO_TEAM and LEADS_TEAM, and the team.responsible convention ([1b70a24](https://github.com/unified-systems-com/identity-core-tap/commit/1b70a241a368d9dd846c662815cb0e2a8b93372d))


### Documentation

* **spec:** identity_core team — the model, BELONGS_TO_TEAM and LEADS_TEAM, and the team.responsible stamp ([5d2b24f](https://github.com/unified-systems-com/identity-core-tap/commit/5d2b24f75025f8c65261608d1656c71971433a35))
