# Changelog

## [1.1.3](https://github.com/fulldecent/zellij-session-manager-ng/compare/v1.1.2...v1.1.3) (2026-12-23)


### Bug Fixes

* keep a labeled button continuous after an unnamed key ([12e0cb5](https://github.com/fulldecent/zellij-session-manager-ng/commit/12e0cb5619e07d5357ae12bbb520e1449580de55))
* keep labels on a cut row when they still fit ([568fe57](https://github.com/fulldecent/zellij-session-manager-ng/commit/568fe57e231a167a6c1c0023b2295b52f5507a5f))
* keep two spaces after an unnamed key ([4054e21](https://github.com/fulldecent/zellij-session-manager-ng/commit/4054e21f4b992a4b9ccacc4b1b46dc49e7be43d0))
* paint the cut marker as ordinary text and space unnamed keys ([0f8f3c8](https://github.com/fulldecent/zellij-session-manager-ng/commit/0f8f3c8e3ca8241811ed07049aa44bc24eba8167))

## [1.1.2](https://github.com/fulldecent/zellij-session-manager-ng/compare/v1.1.1...v1.1.2) (2026-12-23)


### Bug Fixes

* treat a draft release as still unpublished ([91b55cf](https://github.com/fulldecent/zellij-session-manager-ng/commit/91b55cf22ebc4b9b6abbf2e3f4316035508703ca))
* use a published release or the bootstrap tag as the scan baseline ([0697bbf](https://github.com/fulldecent/zellij-session-manager-ng/commit/0697bbf952dbf26f8f3d8bcdcedde090e3c84037))

## [1.1.1](https://github.com/fulldecent/zellij-session-manager-ng/compare/v1.1.0...v1.1.1) (2026-12-23)


### Bug Fixes

* show the session list in the screenshot ([cc45664](https://github.com/fulldecent/zellij-session-manager-ng/commit/cc45664d0c6dfef6819ab9badc452ea97f012d5e))

## [1.1.0](https://github.com/fulldecent/zellij-session-manager-ng/compare/v1.0.0...v1.1.0) (2026-12-22)


### Features

* cycle sessions with tab and shift-tab ([085fff7](https://github.com/fulldecent/zellij-session-manager-ng/commit/085fff76112785654b745f3ad1fc48223e095414))
* cycle sessions with tab and shift-tab ([1a71f11](https://github.com/fulldecent/zellij-session-manager-ng/commit/1a71f11595d8cc0ddd97fd0b74e388179d0a1dbf))

## [1.0.0](https://github.com/fulldecent/zellij-session-manager-ng/compare/v0.1.0...v1.0.0) (2026-12-02)


### Features

* attest the download URL and the latest manifest ([a74693c](https://github.com/fulldecent/zellij-session-manager-ng/commit/a74693cb63a116e0b70f6a1c481f80acd880f349))
* paint hover from the theme ribbon ([c94a727](https://github.com/fulldecent/zellij-session-manager-ng/commit/c94a727ca9a74258a40acf025208a0dbea1fad8e))
* paint hover from the theme ribbon ([1b1d154](https://github.com/fulldecent/zellij-session-manager-ng/commit/1b1d15479ad216a7edc590182bb508a6f619cc27))


### Bug Fixes

* guard draft recovery against the wrong release ([70efd1f](https://github.com/fulldecent/zellij-session-manager-ng/commit/70efd1fbc88159df1973caba9a090dc52435f4da))
* make the latest reference a valid resource descriptor ([a088569](https://github.com/fulldecent/zellij-session-manager-ng/commit/a08856947b5928fd838390357dcd1dd39ed63914))
* page through stored bundles and keep a valid draft ([c46df2b](https://github.com/fulldecent/zellij-session-manager-ng/commit/c46df2b96877679306d1ad3100a5da2f113027dc))
* publish a recovered draft on the verified commit ([6006b45](https://github.com/fulldecent/zellij-session-manager-ng/commit/6006b455e4c1fc322654c7d06c1905779ba32052))
* publish a verified draft and delete a broken one ([003a539](https://github.com/fulldecent/zellij-session-manager-ng/commit/003a5393e943af1abb982a1db27af3356b60c929))
* publish the release before storing its attestations ([28cc74c](https://github.com/fulldecent/zellij-session-manager-ng/commit/28cc74c76708baf6ae7d952aa8db95de1a96cafa))
* recover a draft before its tag exists ([e4870dd](https://github.com/fulldecent/zellij-session-manager-ng/commit/e4870dd4bb9efd8148a49a4bffb4dd42b212c16b))
* require the stored attestation to match the local bundle ([4c53c5e](https://github.com/fulldecent/zellij-session-manager-ng/commit/4c53c5e7349786a0c545d27e0148f5fc3c4b698d))
* resume attestation upload from the published sidecar ([997182b](https://github.com/fulldecent/zellij-session-manager-ng/commit/997182b76b1a0f4a88b9ab7668f0687058300a9e))


### Miscellaneous Chores

* set the next release to 1.0.0 ([2ba852b](https://github.com/fulldecent/zellij-session-manager-ng/commit/2ba852bf9d77bc3d48dcadda85854c8025e3f61a))

## [0.1.0](https://github.com/fulldecent/zellij-session-manager-ng/compare/v0.0.0...v0.1.0) (2026-11-25)


### Features

* show sessions in a theme-colored table ([c516e75](https://github.com/fulldecent/zellij-session-manager-ng/commit/c516e75869d0ea0215860abe03ab193483ff3320))

## Changelog

## Unreleased

- Find lists running sessions and saved sessions.
- ENTER attaches to a running session, resurrects a saved session, or opens a layout list for a new name.
- Session updates use the event payload. A key does not request a fresh session dump.
- Rename, kill, disconnect, save, and kill-all use the same commands as the built-in session manager.
