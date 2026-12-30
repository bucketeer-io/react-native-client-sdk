# Changelog

## [0.0.5](https://github.com/bucketeer-io/react-native-client-sdk/compare/v0.0.4...v0.0.5) (2026-12-30)


### Build System

* **deps:** bump @xmldom/xmldom from 0.7.13 to 0.8.15 ([#37](https://github.com/bucketeer-io/react-native-client-sdk/issues/37)) ([22bbc06](https://github.com/bucketeer-io/react-native-client-sdk/commit/22bbc06af6f0e1e9bd3dd3b964215f45c32a262d))
* **deps:** bump node-forge from 1.4.5 to 1.5.0 ([#38](https://github.com/bucketeer-io/react-native-client-sdk/issues/38)) ([f36565f](https://github.com/bucketeer-io/react-native-client-sdk/commit/f36565f6fe18215b42d8509064074eeae57c37f8))
* **deps:** bump postcss from 8.4.49 to 8.5.18 ([#39](https://github.com/bucketeer-io/react-native-client-sdk/issues/39)) ([89f0596](https://github.com/bucketeer-io/react-native-client-sdk/commit/89f0596d12306a99c9afb605220d800cc8d70606))
* **deps:** upgrade tar to v8 and Node.js to 22 ([#34](https://github.com/bucketeer-io/react-native-client-sdk/issues/34)) ([78e9bf0](https://github.com/bucketeer-io/react-native-client-sdk/commit/78e9bf0834a8cb13dd6b3c1dc5e196adb7460ac6))

## [0.0.4](https://github.com/bucketeer-io/react-native-client-sdk/compare/v0.0.3...v0.0.4) (2026-12-26)


### Bug Fixes

* widen the react-native peer range to support React 19 ([#32](https://github.com/bucketeer-io/react-native-client-sdk/issues/32)) ([fa4ef03](https://github.com/bucketeer-io/react-native-client-sdk/commit/fa4ef03904ac840bd4fd3aec7d48d2ed71c9665f))


### Build System

* **deps:** bump @bucketeer/react-client-sdk to v0.1.2 ([#31](https://github.com/bucketeer-io/react-native-client-sdk/issues/31)) ([071a804](https://github.com/bucketeer-io/react-native-client-sdk/commit/071a804db0c908afa58c39c228d4ca8f8e7de9ed))
* **deps:** refresh yarn.lock to fix vulnerable packages [SECURITY] ([#22](https://github.com/bucketeer-io/react-native-client-sdk/issues/22)) ([884be93](https://github.com/bucketeer-io/react-native-client-sdk/commit/884be9316e5e7d16c8186114912b72e6722de85c))

<!-- dependency-changes:start -->

### Dependency Changes

This release also brings the following changes from the underlying Bucketeer SDKs.

#### React Client SDK ([v0.1.0...v0.1.2](https://github.com/bucketeer-io/react-client-sdk/compare/v0.1.0...v0.1.2))

##### Miscellaneous

* update @bucketeer/js-client-sdk to 2.6.1

##### Build System

* **deps:** bump example vite to 7.3.8 [SECURITY] ([react-client-sdk#23](https://github.com/bucketeer-io/react-client-sdk/issues/23))
* **deps:** bump @bucketeer/js-client-sdk to v2.8.0 ([react-client-sdk#20](https://github.com/bucketeer-io/react-client-sdk/issues/20))

<!-- dependency-changes:end -->

## [0.0.3](https://github.com/bucketeer-io/react-native-client-sdk/compare/v0.0.2...v0.0.3) (2026-12-11)


### Build System

* **deps:** bump @bucketeer/js-client-sdk to v2.8.0 ([#17](https://github.com/bucketeer-io/react-native-client-sdk/issues/17)) ([82344da](https://github.com/bucketeer-io/react-native-client-sdk/commit/82344da240f824c2aa6860f5918eadfe0fcdd74a))

<!-- dependency-changes:start -->

### Dependency Changes

This release also brings the following changes from the underlying Bucketeer SDKs.

#### JS Client SDK ([v2.6.1...v2.8.0](https://github.com/bucketeer-io/javascript-client-sdk/compare/v2.6.1...v2.8.0))

##### Features

* add the HOLDOUT evaluation reason ([javascript-client-sdk#366](https://github.com/bucketeer-io/javascript-client-sdk/issues/366))
* export BKTException type and exception classes ([javascript-client-sdk#356](https://github.com/bucketeer-io/javascript-client-sdk/issues/356))
* support SSE for update evaluation ([javascript-client-sdk#333](https://github.com/bucketeer-io/javascript-client-sdk/issues/333))

##### Bug Fixes

* catch errors from evaluation update listeners ([javascript-client-sdk#361](https://github.com/bucketeer-io/javascript-client-sdk/issues/361))
* keep the client working when the evaluation storage fails ([javascript-client-sdk#359](https://github.com/bucketeer-io/javascript-client-sdk/issues/359))
* start the stream or poller after the first fetch, like mobile SDKs ([javascript-client-sdk#364](https://github.com/bucketeer-io/javascript-client-sdk/issues/364))
* **streaming:** give up on streams that only send a server error event ([javascript-client-sdk#362](https://github.com/bucketeer-io/javascript-client-sdk/issues/362))
* **client:** clear evaluation update listeners on destroy ([javascript-client-sdk#338](https://github.com/bucketeer-io/javascript-client-sdk/issues/338))
* keep userAttributesUpdated when a poll reply is skipped as stale ([javascript-client-sdk#352](https://github.com/bucketeer-io/javascript-client-sdk/issues/352))
* **lifecycle:** close a destroy-during-init page-lifecycle race ([javascript-client-sdk#336](https://github.com/bucketeer-io/javascript-client-sdk/issues/336))
* **scheduler:** stop event flush loop from resurrecting after stop() ([javascript-client-sdk#337](https://github.com/bucketeer-io/javascript-client-sdk/issues/337))
* **streaming:** correct stream_evaluations endpoint path ([javascript-client-sdk#348](https://github.com/bucketeer-io/javascript-client-sdk/issues/348))
* **streaming:** make polling fallback unconditional ([javascript-client-sdk#347](https://github.com/bucketeer-io/javascript-client-sdk/issues/347))
* **streaming:** reclassify body-dependent 4xx statuses (400, 413, 422) ([javascript-client-sdk#343](https://github.com/bucketeer-io/javascript-client-sdk/issues/343))

##### Miscellaneous

* **example:** add polling/streaming mode toggle and status panel ([javascript-client-sdk#349](https://github.com/bucketeer-io/javascript-client-sdk/issues/349))
* **example:** improve example app for more easy testing ([javascript-client-sdk#321](https://github.com/bucketeer-io/javascript-client-sdk/issues/321))

##### Build System

* **deps:** bump build-patch group to v7.3.7 [SECURITY] ([javascript-client-sdk#353](https://github.com/bucketeer-io/javascript-client-sdk/issues/353))
* **deps:** bump build-patch ([javascript-client-sdk#344](https://github.com/bucketeer-io/javascript-client-sdk/issues/344))
* **deps:** bump build-patch group to v7.3.5 [SECURITY] ([javascript-client-sdk#330](https://github.com/bucketeer-io/javascript-client-sdk/issues/330))

<!-- dependency-changes:end -->

## [0.0.2](https://github.com/bucketeer-io/react-native-client-sdk/compare/v0.0.1...v0.0.2) (2026-10-06)


### Features

* add support for react 19 ([#5](https://github.com/bucketeer-io/react-native-client-sdk/issues/5)) ([fa50d61](https://github.com/bucketeer-io/react-native-client-sdk/commit/fa50d6127e975c1d8eae697363f00d004ae3314a))


### Miscellaneous

* update @bucketeer/js-client-sdk to 2.6.1 ([#9](https://github.com/bucketeer-io/react-native-client-sdk/issues/9)) ([8e0c930](https://github.com/bucketeer-io/react-native-client-sdk/commit/8e0c9306ce39d71a31d6debacd5c1d6c43e50f85))

## [0.0.1](https://github.com/bucketeer-io/react-native-client-sdk/compare/v0.0.1...v0.0.1) (2025-08-07)


### Features

* initial implementation ([#1](https://github.com/bucketeer-io/react-native-client-sdk/issues/1)) ([22bf02e](https://github.com/bucketeer-io/react-native-client-sdk/commit/22bf02edcbe928e4f4276c791f0edf571f7c4953))
