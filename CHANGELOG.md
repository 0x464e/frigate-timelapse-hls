# Changelog

## [0.4.3](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.4.2...v0.4.3) (2026-11-28)


### Bug Fixes

* preserve mobile controls across landscape and fullscreen ([#14](https://github.com/0x464e/frigate-timelapse-hls/issues/14)) ([f62609b](https://github.com/0x464e/frigate-timelapse-hls/commit/f62609b8a2fc25da0e93bacee553b917fbf11672))

## [0.4.2](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.4.1...v0.4.2) (2026-11-24)


### Bug Fixes

* shorten Frigate label before wrapping playback controls ([#12](https://github.com/0x464e/frigate-timelapse-hls/issues/12)) ([71e8d2f](https://github.com/0x464e/frigate-timelapse-hls/commit/71e8d2f06a75c4466bbca9e0190a4c247c29ada4))

## [0.4.1](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.4.0...v0.4.1) (2026-11-19)


### Bug Fixes

* preserve session schedules across configuration changes ([#10](https://github.com/0x464e/frigate-timelapse-hls/issues/10)) ([c94e961](https://github.com/0x464e/frigate-timelapse-hls/commit/c94e961aa9f13143c783f4e2c6ccaa7e1333c737))


### Continuous Integration

* **coderabbit:** ignore release-please PRs ([c34600d](https://github.com/0x464e/frigate-timelapse-hls/commit/c34600d928212b56c754157867694129fc7bb733))

## [0.4.0](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.3.1...v0.4.0) (2026-11-14)


### Features

* add optional Frigate URL configuration for recording links ([941208f](https://github.com/0x464e/frigate-timelapse-hls/commit/941208f6bc27c8d98a8d2e41cf574767fb691dc7))
* add playback control tooltips ([941208f](https://github.com/0x464e/frigate-timelapse-hls/commit/941208f6bc27c8d98a8d2e41cf574767fb691dc7))
* jump from paused timelapse to Frigate recording ([#8](https://github.com/0x464e/frigate-timelapse-hls/issues/8)) ([941208f](https://github.com/0x464e/frigate-timelapse-hls/commit/941208f6bc27c8d98a8d2e41cf574767fb691dc7))
* respect Frigate recording retention when showing jump links ([941208f](https://github.com/0x464e/frigate-timelapse-hls/commit/941208f6bc27c8d98a8d2e41cf574767fb691dc7))

## [0.3.1](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.3.0...v0.3.1) (2026-11-06)


### Bug Fixes

* preserve completed day status on shutdown ([9775420](https://github.com/0x464e/frigate-timelapse-hls/commit/9775420b1efa8e0e8276e4025b7204b20c8d15f6))
* show previous timelapse before today's session starts ([590b90c](https://github.com/0x464e/frigate-timelapse-hls/commit/590b90ce43050251e2fe85125855a8bdd2c6eaff))


### Performance Improvements

* prune completed clip history at daily schedule start ([ac1370c](https://github.com/0x464e/frigate-timelapse-hls/commit/ac1370c83a0a199bdcc994e8b9e12d71c67e5ad4))

## [0.3.0](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.2.2...v0.3.0) (2026-11-06)


### Features

* add favicon ([64510b2](https://github.com/0x464e/frigate-timelapse-hls/commit/64510b2dfe8fcac9f8eabec66b841859f2feeae3))
* add mobile playback controls and pinch zoom ([64510b2](https://github.com/0x464e/frigate-timelapse-hls/commit/64510b2dfe8fcac9f8eabec66b841859f2feeae3))
* add video-first frontend and archive player ([64510b2](https://github.com/0x464e/frigate-timelapse-hls/commit/64510b2dfe8fcac9f8eabec66b841859f2feeae3))
* publish video library metadata and recording posters ([64510b2](https://github.com/0x464e/frigate-timelapse-hls/commit/64510b2dfe8fcac9f8eabec66b841859f2feeae3))


### Miscellaneous Chores

* bump versions ([49d3eb2](https://github.com/0x464e/frigate-timelapse-hls/commit/49d3eb2e89c6a14d17f3517ff5f540aae7fd6b4c))

## [0.2.2](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.2.1...v0.2.2) (2026-04-22)


### Bug Fixes

* properly deduplicate already ingested clips ([c649a38](https://github.com/0x464e/frigate-timelapse-hls/commit/c649a387f2ac8f89e6a5841bc56174d76b5a8711))


### Continuous Integration

* **release-please:** update version in uv.lock ([9e725c4](https://github.com/0x464e/frigate-timelapse-hls/commit/9e725c44fc886618bda624ddf4aec058071960d7))

## [0.2.1](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.2.0...v0.2.1) (2026-04-21)


### Documentation

* **README:** mention that docker images are found on Docker Hub ([ca371fb](https://github.com/0x464e/frigate-timelapse-hls/commit/ca371fbc7174eb625edd340c99614663834394a1))


### Miscellaneous Chores

* **logs:** improve error reporting on failing to run ffmpeg ([91fd304](https://github.com/0x464e/frigate-timelapse-hls/commit/91fd3049e568e574022bfb05de2ef1dc79d4b4e8))


### Build System

* ditch cuda image in favor of plain debian image ([595b806](https://github.com/0x464e/frigate-timelapse-hls/commit/595b8067f51a9261d09343f8859d2f149aba3868))


### Continuous Integration

* **release-please:** unhide all changelog sections ([b431939](https://github.com/0x464e/frigate-timelapse-hls/commit/b431939c9ab09388d33890f5c4e48a4c6f594994))

## [0.2.0](https://github.com/0x464e/frigate-timelapse-hls/compare/v0.1.0...v0.2.0) (2026-04-21)


### Features

* **config:** ability to config behavior on resuming an interrupted timelapse generation session (resume or regenerate) ([1226db8](https://github.com/0x464e/frigate-timelapse-hls/commit/1226db84c3fff132dc82eb2abb7d2dabfd383775))
* **resuming:** ability to resume interrupted timelapse generation ([1226db8](https://github.com/0x464e/frigate-timelapse-hls/commit/1226db84c3fff132dc82eb2abb7d2dabfd383775))


### Documentation

* add initial README ([039ea11](https://github.com/0x464e/frigate-timelapse-hls/commit/039ea1175878c08490838c0f09008f87af71553c))

## 0.1.0 (2026-04-20)


### Bug Fixes

* **ci:** wrong encoding slipped into manifest json ([5360f12](https://github.com/0x464e/frigate-timelapse-hls/commit/5360f12fef6995cd263e906f4c25415639bb6210))
