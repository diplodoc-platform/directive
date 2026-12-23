# Changelog

## [1.1.0](https://github.com/diplodoc-platform/directive/compare/v1.0.0...v1.1.0) (2026-12-23)


### Features

* add a helper to read the last value of a directive attribute ([#75](https://github.com/diplodoc-platform/directive/issues/75)) ([840c755](https://github.com/diplodoc-platform/directive/commit/840c755e7cec52ed0425fd2bd3de1b3b1b74a993))


### Bug Fixes

* refresh the verified markdown-it-directive patch for 2.0.7 ([279e1f1](https://github.com/diplodoc-platform/directive/commit/279e1f14a92cdf8571dd032d4b67579a56e58ea9))

## [1.0.0](https://github.com/diplodoc-platform/directive/compare/v0.4.0...v1.0.0) (2026-11-26)


### ⚠ BREAKING CHANGES

* **directive:** Directive requires Markdown-it 15.0.3 or later within major 15. Use the explicit registration helpers and types instead of upstream ambient aliases and direct handler maps.

### Features

* **directive:** support native Markdown-it hosts ([72fb300](https://github.com/diplodoc-platform/directive/commit/72fb3003acb674149e6c52d52231c7aa31861a02))


### Bug Fixes

* **directive:** preserve opaque boundaries and handler ownership ([62df726](https://github.com/diplodoc-platform/directive/commit/62df726b01e3626bfbdab5bc1a63aa0bdc01eb37))
* **directive:** recover closers after complete plain HTML ([953321d](https://github.com/diplodoc-platform/directive/commit/953321db2c3cc49a1b62da8b7424ba036f31e736))
* **directive:** require Markdown-it 15 for the stable major ([7af003b](https://github.com/diplodoc-platform/directive/commit/7af003b4121470f707017d48f161dda88826ff93))
* **directive:** verify patching in npm workspaces ([5ec0530](https://github.com/diplodoc-platform/directive/commit/5ec0530bbb0d530d7c890d14d6584db3d94a9c6c))
* **types:** accept Markdown-it 14.2 declarations ([b7f9784](https://github.com/diplodoc-platform/directive/commit/b7f9784ae4fbbba073459fb87590aa988abba8f4))


### Performance Improvements

* **directive:** bound container scanning across parser copies ([935b1f1](https://github.com/diplodoc-platform/directive/commit/935b1f105072fb6f7bb81fa4b6e3c508ac97c974))

## [0.4.0](https://github.com/diplodoc-platform/directive/compare/v0.3.6...v0.4.0) (2026-09-15)


### Features

* expose block directive content titles DOCSTOOLS-6553 ([e2da04e](https://github.com/diplodoc-platform/directive/commit/e2da04e77484a0877cb7ce62d70d6abd1d25d3a2))


### Bug Fixes

* bound block directive label parsing DOCSTOOLS-6553 ([bd7f974](https://github.com/diplodoc-platform/directive/commit/bd7f974e2e670364ecbf303a326ba799a269292d))

## [0.3.6](https://github.com/diplodoc-platform/directive/compare/v0.3.5...v0.3.6) (2026-08-06)


### Bug Fixes

* Upgrade typescript to 5.9.3 DOCSTOOLS-6357 ([628bef3](https://github.com/diplodoc-platform/directive/commit/628bef3a7e3636084fc16da9381963600d1038bf))
* Upgrade typescript to 6.0.3 DOCSTOOLS-6359 ([a09060e](https://github.com/diplodoc-platform/directive/commit/a09060ed7cbf10519a37fd869dd91aea3b11eae5))

## [0.3.5](https://github.com/diplodoc-platform/directive/compare/v0.3.4...v0.3.5) (2026-07-03)


### Bug Fixes

* **deps:** Update @diplodoc/file-extension@0.2.3 ([#36](https://github.com/diplodoc-platform/directive/issues/36)) ([83810e5](https://github.com/diplodoc-platform/directive/commit/83810e58f56e098472a002f88bf591b3fe2eafcc))

## [0.3.4](https://github.com/diplodoc-platform/directive/compare/v0.3.3...v0.3.4) (2026-05-28)


### Bug Fixes

* **deps:** updated node to 24 ([#32](https://github.com/diplodoc-platform/directive/issues/32)) ([8094bce](https://github.com/diplodoc-platform/directive/commit/8094bce8f25e0ce12ca9058f913fd57125267425))
* **directive:** add jsdom for Vitest jsdom environment ([5980c36](https://github.com/diplodoc-platform/directive/commit/5980c362aa486728f9d49fe58ab26fcea7aded4a))
* Update infra to v1.13.2 ([611fc7b](https://github.com/diplodoc-platform/directive/commit/611fc7ba07726d14ae4eedc4c09fead57d3c3337))
* update version actions, node 22 ([38fec9c](https://github.com/diplodoc-platform/directive/commit/38fec9ca7dbcd9b085b67b325ca78fc2bb853945))

## [0.3.3](https://github.com/diplodoc-platform/directive/compare/v0.3.2...v0.3.3) (2025-07-08)


### Bug Fixes

* **block:** fix lheading at first content line breaks directive ([#18](https://github.com/diplodoc-platform/directive/issues/18)) ([85283dc](https://github.com/diplodoc-platform/directive/commit/85283dc8352019ab53fff09afa6875f01f3af9ac))

## [0.3.2](https://github.com/diplodoc-platform/directive/compare/v0.3.1...v0.3.2) (2025-04-28)


### Bug Fixes

* pass env to creators of attrs and meta in config object ([#16](https://github.com/diplodoc-platform/directive/issues/16)) ([c5f355d](https://github.com/diplodoc-platform/directive/commit/c5f355dbf861fe3f73790c62acd071a4140d0b84))

## [0.3.1](https://github.com/diplodoc-platform/directive/compare/v0.3.0...v0.3.1) (2025-04-01)


### Bug Fixes

* added ability to register leaf-block directive using config object ([#15](https://github.com/diplodoc-platform/directive/issues/15)) ([cecafd6](https://github.com/diplodoc-platform/directive/commit/cecafd6ef5cbb6067976fe6e29fa9cfbfab1871c))
* allow to set meta to token using config objects ([#14](https://github.com/diplodoc-platform/directive/issues/14)) ([ba5595a](https://github.com/diplodoc-platform/directive/commit/ba5595a446b4709957d0336c10732b749c8ed462))
* bumped markdown-it-directive for closing & nesting fixes ([#12](https://github.com/diplodoc-platform/directive/issues/12)) ([16dcfd8](https://github.com/diplodoc-platform/directive/commit/16dcfd8d3dd6cb11cb02c904c6ad1bd95115d852))

## [0.3.0](https://github.com/diplodoc-platform/directive/compare/v0.2.1...v0.3.0) (2024-11-27)


### Features

* enable inline directives by default ([#9](https://github.com/diplodoc-platform/directive/issues/9)) ([a5ec3d9](https://github.com/diplodoc-platform/directive/commit/a5ec3d97a21c3dc8f324992030c55a7fe7d69d6e))

## [0.2.1](https://github.com/diplodoc-platform/directive/compare/v0.2.0...v0.2.1) (2024-11-27)


### Bug Fixes

* fixed types ([#8](https://github.com/diplodoc-platform/directive/issues/8)) ([b1aa8d4](https://github.com/diplodoc-platform/directive/commit/b1aa8d4db372e519a95103f910a7c609222391d6))
* update `markdown-it-directive` to v2.0.4 ([#6](https://github.com/diplodoc-platform/directive/issues/6)) ([8a56212](https://github.com/diplodoc-platform/directive/commit/8a562129de437bb174a5ee654e9e183d220724c7))

## [0.2.0](https://github.com/diplodoc-platform/directive/compare/v0.1.0...v0.2.0) (2024-11-15)

### Features

- added ability to register directive with code content using config object ([#4](https://github.com/diplodoc-platform/directive/issues/4)) ([7af1351](https://github.com/diplodoc-platform/directive/commit/7af135186a241a3bf984f87f46292f6170023cda))

## 0.1.0 (2024-11-12)

### Features

- add directive plugin and helpers ([#1](https://github.com/diplodoc-platform/directive/issues/1)) ([08be405](https://github.com/diplodoc-platform/directive/commit/08be4055e919f7abeda38ea6a32b98fbaf6798df))
