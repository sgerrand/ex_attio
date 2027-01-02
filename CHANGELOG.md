# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.7](https://github.com/sgerrand/ex_attio/compare/v0.3.6...v0.3.7) (2027-01-02)


### Bug Fixes

* **deps:** clear security advisories and audit packages in CI ([#54](https://github.com/sgerrand/ex_attio/issues/54)) ([0cec0ba](https://github.com/sgerrand/ex_attio/commit/0cec0bac3b91e677e5272859f5bdf2d0ea13891d))

## [0.3.6](https://github.com/sgerrand/ex_attio/compare/v0.3.5...v0.3.6) (2026-10-27)


### Bug Fixes

* **deps:** bump req from 0.7.4 to 0.7.5 ([#44](https://github.com/sgerrand/ex_attio/issues/44)) ([a8028a2](https://github.com/sgerrand/ex_attio/commit/a8028a2c1fb2faa8fb837939d3b06fdef3b7fed7))

## [0.3.5](https://github.com/sgerrand/ex_attio/compare/v0.3.4...v0.3.5) (2026-09-09)


### Bug Fixes

* **deps:** bump req from 0.6.3 to 0.7.2 ([#36](https://github.com/sgerrand/ex_attio/issues/36)) ([8cbf9d3](https://github.com/sgerrand/ex_attio/commit/8cbf9d3b0a5e952f359784fe9722c36c2adf0c5b))
* **deps:** bump req from 0.7.2 to 0.7.4 ([#40](https://github.com/sgerrand/ex_attio/issues/40)) ([f4d6bfc](https://github.com/sgerrand/ex_attio/commit/f4d6bfc19c2f3102bb8916fdba9ce562c57949ad))

## [0.3.4](https://github.com/sgerrand/ex_attio/compare/v0.3.3...v0.3.4) (2026-08-04)


### Bug Fixes

* **deps:** bump req from 0.6.2 to 0.6.3 ([#32](https://github.com/sgerrand/ex_attio/issues/32)) ([63af211](https://github.com/sgerrand/ex_attio/commit/63af211fb6b096a0576cb36b29e5cccaeb42caa2))

## [0.3.3](https://github.com/sgerrand/ex_attio/compare/v0.3.2...v0.3.3) (2026-07-18)


### Bug Fixes

* **deps:** bump req from 0.6.1 to 0.6.2 ([#25](https://github.com/sgerrand/ex_attio/issues/25)) ([64e58ee](https://github.com/sgerrand/ex_attio/commit/64e58ee1deb200d78779f89a3c9c3fa00fb00cd9))

## [0.3.2](https://github.com/sgerrand/ex_attio/compare/v0.3.1...v0.3.2) (2026-07-07)


### Bug Fixes

* **deps:** bump req from 0.5.18 to 0.6.1 ([#21](https://github.com/sgerrand/ex_attio/issues/21)) ([60c578f](https://github.com/sgerrand/ex_attio/commit/60c578f8b006c109e887c0b678eae627c707a7cd))

## [0.3.1](https://github.com/sgerrand/ex_attio/compare/v0.3.0...v0.3.1) (2026-06-08)


### Bug Fixes

* **deps:** bump req from 0.5.17 to 0.5.18 ([#17](https://github.com/sgerrand/ex_attio/issues/17)) ([3b7b39c](https://github.com/sgerrand/ex_attio/commit/3b7b39c917abe1e7288e98705bac3affb7287534))

## [0.3.0](https://github.com/sgerrand/ex_attio/compare/v0.2.0...v0.3.0) (2026-06-03)


### Features

* **client:** reject a blank api_key in new/1 ([4449f9d](https://github.com/sgerrand/ex_attio/commit/4449f9dfb2cf889b909d4bd521f40ee5c0329a7b))
* **error:** make Attio.Error an exception and harden error parsing ([2bc829f](https://github.com/sgerrand/ex_attio/commit/2bc829f341c9ece30bd98c4e0f847aa0b045d9f5))


### Bug Fixes

* **client:** normalise empty success bodies to a map ([98b27dc](https://github.com/sgerrand/ex_attio/commit/98b27dc93dd74d142194ef9653f09259a4721683))

## [0.2.0](https://github.com/sgerrand/ex_attio/compare/v0.1.1...v0.2.0) (2026-04-20)


### Features

* add get/4, update/5, and delete/4 to Attributes ([2de42a1](https://github.com/sgerrand/ex_attio/commit/2de42a1ddfaf9167878cd5338962bcac756cdd03))
* add HTTP client with error type ([520905f](https://github.com/sgerrand/ex_attio/commit/520905f4233763ef15b9253f21f225f3f39045a2))
* add Notes, Tasks, Meetings, and Webhooks modules ([c2a05f3](https://github.com/sgerrand/ex_attio/commit/c2a05f3c5ddc176b31ea11f23c513366f4e63fa5))
* add stream_all/2 to Notes, Tasks, Meetings, and Threads ([3974481](https://github.com/sgerrand/ex_attio/commit/3974481231f3df8bb8138999d2450ac6fe9bc4bb))
* add stream_all/3 to Records and Entries ([d63dd89](https://github.com/sgerrand/ex_attio/commit/d63dd891442e47a19b48530517b6a8034cb8ffdb))
* add stream/2 to Notes, Tasks, Meetings, and Threads ([f93abb1](https://github.com/sgerrand/ex_attio/commit/f93abb1329b65f188e0242de0ccbdd0fcfa79a2f))
* add WorkspaceMembers, Comments, Threads, and Meta modules ([22adbc6](https://github.com/sgerrand/ex_attio/commit/22adbc6b10fce60c36f33686d2e839bb762c1125))
* **lists:** add Lists and Entries modules with stream support ([d7682e9](https://github.com/sgerrand/ex_attio/commit/d7682e92fc4f864f74bfc1288d05386fc2c5aa11))
* **objects:** add Objects and Attributes modules ([003a2b2](https://github.com/sgerrand/ex_attio/commit/003a2b21418358602e25958d0ea22fa132326d58))
* **records:** add Records module with stream and assert ([ca3bd7a](https://github.com/sgerrand/ex_attio/commit/ca3bd7af845d6e129809c49b3d62aa1334c86496))


### Bug Fixes

* URL-encode path segments to prevent malformed URLs ([e7d9785](https://github.com/sgerrand/ex_attio/commit/e7d9785b0dfe9c616caab0f954614de588297c51))

## [0.1.1](https://github.com/sgerrand/ex_attio/compare/v0.1.0...v0.1.1) (2026-04-20)


### Bug Fixes

* add `ExDoc` to generate package documentation ([8a69b9b](https://github.com/sgerrand/ex_attio/commit/8a69b9b39d4e297971b69b0f07db5df8fb06ad46))

## 0.1.0 (2026-04-20)

Initial release.
