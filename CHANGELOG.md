# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.3](https://github.com/vx-org/vx-rez-adapter/compare/v0.1.2...v0.1.3) (2026-12-26)


### Bug Fixes

* map runtime SDK errors to structured Error variants ([#17](https://github.com/vx-org/vx-rez-adapter/issues/17)) ([059279f](https://github.com/vx-org/vx-rez-adapter/commit/059279f710c4aaa8a5ef04948cdb1b385456ef11))


### Documentation

* **readme:** align crate version to 0.1.2 and add vx-org ecosystem links ([#15](https://github.com/vx-org/vx-rez-adapter/issues/15)) ([d4d4bb2](https://github.com/vx-org/vx-rez-adapter/commit/d4d4bb2ce88c802bc578b9525b5f644d608281f2))

## [0.1.2](https://github.com/vx-org/vx-rez-adapter/compare/v0.1.1...v0.1.2) (2026-11-24)


### Bug Fixes

* upgrade adapter to rez-next 0.4.1 ([#12](https://github.com/vx-org/vx-rez-adapter/issues/12)) ([02aaeba](https://github.com/vx-org/vx-rez-adapter/commit/02aaebaf90865b9cd25ba9e0a6adeae408dadd61))

## [0.1.1](https://github.com/vx-org/vx-rez-adapter/compare/v0.1.0...v0.1.1) (2026-10-09)


### Bug Fixes

* use canonical layouts from the public runtime SDK ([226071b](https://github.com/vx-org/vx-rez-adapter/commit/226071ba0b6a6bc6d208aaf7d6c978c03e3d2c74))

## 0.1.0 (2026-10-08)

### Features

* implement `resolve_env` and `launch` on the rez-next SDK
* scaffold the crate with the environment model (`EnvDelta`, `ResolvedEnv`)
