# Changelog

## [0.5.1](https://github.com/seuros/merge_machines/compare/merge-machines-v0.5.0...merge-machines-v0.5.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([04ac453](https://github.com/seuros/merge_machines/commit/04ac453e0d5773333b8d674f3524b76eb7e21b7b))

## [0.5.0](https://github.com/seuros/merge_machines/compare/merge-machines-v0.4.0...merge-machines-v0.5.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* make Stamp read/write fallible and walk frames without panics

### Features

* make Stamp read/write fallible and walk frames without panics ([6d0c773](https://github.com/seuros/merge_machines/commit/6d0c773668eb5e44b88ab7c6d50802521bf73a04))

## [0.4.0](https://github.com/seuros/merge_machines/compare/merge-machines-v0.3.0...merge-machines-v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: Refusal symbols! table, pinned state classes, exact-class merge partners, missing_docs

### Features

* adopt matryona-machines 0.2: Refusal symbols! table, pinned state classes, exact-class merge partners, missing_docs ([573e5da](https://github.com/seuros/merge_machines/commit/573e5dacfc881de79c94ae62c70d4ff9f811bca7))

## [0.3.0](https://github.com/seuros/merge_machines/compare/merge-machines-v0.2.0...merge-machines-v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* one Refusal, honoured repeats, sealed validated values, frozen states refuse mutation, binding never loses work

### Features

* one Refusal, honoured repeats, sealed validated values, frozen states refuse mutation, binding never loses work ([f248e06](https://github.com/seuros/merge_machines/commit/f248e064d94861cd2c6cac5234422e928f0cdfdb))


### Bug Fixes

* keep test modules out of the packaged crate ([78e7eed](https://github.com/seuros/merge_machines/commit/78e7eed91d3083ffefd46200879d4186cee78b59))

## [0.2.0](https://github.com/seuros/merge_machines/compare/merge-machines-v0.1.0...merge-machines-v0.2.0) (2026-11-01)


### Features

* CRDTs and the clocks they need ([0cf6b7f](https://github.com/seuros/merge_machines/commit/0cf6b7f8de95fc40b5cdb6f05a1bf4bcafe6e7af))
* Ruby gem, magnus FFI, and a codec for every state ([6be0bda](https://github.com/seuros/merge_machines/commit/6be0bdaea6317b2bc02087db28eb374c0eea88af))


### Bug Fixes

* a crowded reading let the hybrid clock reissue one timestamp ([4c4d139](https://github.com/seuros/merge_machines/commit/4c4d13942d5ccb3b70a5666f0b7306d1487d367b))
* a PNCounter balance was the difference of two clamped totals ([dde63bc](https://github.com/seuros/merge_machines/commit/dde63bca70683ed8ba57deb962f980fab854b776))
* a single observed timestamp stopped a Lamport clock for good ([48f7788](https://github.com/seuros/merge_machines/commit/48f77882dffb7bdd6952c1175612ca60e69c0aae))
* ship the core's test files so the packaged crate builds ([4651644](https://github.com/seuros/merge_machines/commit/4651644a58306aac0b6fd0e890f1f033b89adfa9))
