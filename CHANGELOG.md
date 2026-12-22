# Changelog

## 0.45.1

- Add `delivered_quantity` to bulk purchase status responses. The count includes accounts that were later refunded.

## 0.45.0

- Update runtime and development dependencies.
- Set the minimum supported Python version to 3.11.

## 0.44.7

- Make the annotations for account and purchase lists and bulk archive downloads readable on Python 3.9.

## 0.44.6

- Return a readable binary response from bulk archive downloads.

## 0.44.5

- Allow accounts and purchases lists to omit pagination and sorting parameters in synchronous and asynchronous clients, matching API defaults.

## 0.44.4

- Add `include=code_request` as an opt-in to current code request details in the sync and async purchase lists.
- Add shop name and default language to code-page models. Older responses can still omit either field.

## 0.44.3

- Clarify the Unix epoch in the public OpenAPI description of the service time response.

## 0.44.0 (2026-07-18)

Full Changelog: [v0.43.1...v0.44.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.43.1...v0.44.0)

### Features

* **stlc:** configurable CI runner and private-production-repo support in workflow templates ([4d93700](https://github.com/cameo6/gmt-python-sdk/commit/4d93700cb0cdb3d588faee5f6c97332d39742161))

## 0.43.1 (2026-07-14)

Full Changelog: [v0.43.0...v0.43.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.43.0...v0.43.1)

### Bug Fixes

* **internal:** resolve build failures ([aed6a8b](https://github.com/cameo6/gmt-python-sdk/commit/aed6a8bae6e9fb10cb88194cd1744e893e0ddcc4))

## 0.43.0 (2026-05-21)

Full Changelog: [v0.42.0...v0.43.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.42.0...v0.43.0)

### Features

* **api:** api update ([08eda67](https://github.com/cameo6/gmt-python-sdk/commit/08eda67407c3e8ea0b2f68df6e930bbdb7a58210))

## 0.42.0 (2026-05-20)

Full Changelog: [v0.41.0...v0.42.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.41.0...v0.42.0)

### Features

* **api:** api update ([a49ce26](https://github.com/cameo6/gmt-python-sdk/commit/a49ce267016eadd303d7c0458d93f5ce343a4d66))

## 0.41.0 (2026-05-12)

Full Changelog: [v0.40.1...v0.41.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.40.1...v0.41.0)

### Features

* **internal/types:** support eagerly validating pydantic iterators ([6f57eab](https://github.com/cameo6/gmt-python-sdk/commit/6f57eab5d36d8ebe7e1da5a46b3ac0cf66e82ed4))

## 0.40.1 (2026-05-09)

Full Changelog: [v0.40.0...v0.40.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.40.0...v0.40.1)

### Bug Fixes

* **client:** add missing f-string prefix in file type error message ([870072a](https://github.com/cameo6/gmt-python-sdk/commit/870072ae0c63292e040c446ff0d4220ae9cab145))

## 0.40.0 (2026-05-08)

Full Changelog: [v0.39.0...v0.40.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.39.0...v0.40.0)

### Features

* **api:** api update ([ba9ed1f](https://github.com/cameo6/gmt-python-sdk/commit/ba9ed1ff35974616e841700beb905ba8316334be))

## 0.39.0 (2026-05-07)

Full Changelog: [v0.38.0...v0.39.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.38.0...v0.39.0)

### Features

* **api:** manual updates ([1590c15](https://github.com/cameo6/gmt-python-sdk/commit/1590c153c5e65e5cb3890519976b77c57d13b399))


### Chores

* **internal:** reformat pyproject.toml ([8728a09](https://github.com/cameo6/gmt-python-sdk/commit/8728a0977b8b9784936357d2c3946f0843ffe0ab))

## 0.38.0 (2026-04-29)

Full Changelog: [v0.37.0...v0.38.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.37.0...v0.38.0)

### Features

* **api:** api update ([71393ae](https://github.com/cameo6/gmt-python-sdk/commit/71393ae9739a528552d0dc445ea0832d371ed8cd))

## 0.37.0 (2026-04-28)

Full Changelog: [v0.36.0...v0.37.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.36.0...v0.37.0)

### Features

* support setting headers via env ([c55427d](https://github.com/cameo6/gmt-python-sdk/commit/c55427de52cb37445691ee9be890e94144394e3c))


### Bug Fixes

* use correct field name format for multipart file arrays ([ddbca94](https://github.com/cameo6/gmt-python-sdk/commit/ddbca94beeb11a9012d71d216788d4906dd8880e))


### Performance Improvements

* **client:** optimize file structure copying in multipart requests ([7a46aa1](https://github.com/cameo6/gmt-python-sdk/commit/7a46aa13908eb43a8f5d2d004a938ea604e22f4a))


### Chores

* **internal:** more robust bootstrap script ([1248c86](https://github.com/cameo6/gmt-python-sdk/commit/1248c865522e5e041927e73fac626d2cb7acf234))

## 0.36.0 (2026-04-11)

Full Changelog: [v0.35.1...v0.36.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.35.1...v0.36.0)

### Features

* **api:** api update ([8a698e3](https://github.com/cameo6/gmt-python-sdk/commit/8a698e3b7766f2a73b6d555df4f00c1579ce110d))

## 0.35.1 (2026-04-11)

Full Changelog: [v0.35.0...v0.35.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.35.0...v0.35.1)

### Bug Fixes

* ensure file data are only sent as 1 parameter ([4bb3a7e](https://github.com/cameo6/gmt-python-sdk/commit/4bb3a7e1f8f6b46f5857896ed67ef0aca503c4a2))

## 0.35.0 (2026-04-10)

Full Changelog: [v0.34.0...v0.35.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.34.0...v0.35.0)

### Features

* **api:** api update ([d1bcd56](https://github.com/cameo6/gmt-python-sdk/commit/d1bcd5606e4de2511ecfc3bf1d4dc96c40a89796))

## 0.34.0 (2026-04-08)

Full Changelog: [v0.33.0...v0.34.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.33.0...v0.34.0)

### Features

* **api:** manual updates ([781721d](https://github.com/cameo6/gmt-python-sdk/commit/781721daf46f03bd5f4497b4bcd7ac688fbf41c0))

## 0.33.0 (2026-04-08)

Full Changelog: [v0.32.0...v0.33.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.32.0...v0.33.0)

### Features

* **api:** api update ([b59909e](https://github.com/cameo6/gmt-python-sdk/commit/b59909e74f4b65efbafc4d342cbb992172be7523))

## 0.32.0 (2026-04-08)

Full Changelog: [v0.31.1...v0.32.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.31.1...v0.32.0)

### Features

* **api:** add telegram ([417ab06](https://github.com/cameo6/gmt-python-sdk/commit/417ab06e9d213911e57247da3ed24820eceed7fa))

## 0.31.1 (2026-04-08)

Full Changelog: [v0.31.0...v0.31.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.31.0...v0.31.1)

### Bug Fixes

* **client:** preserve hardcoded query params when merging with user params ([415dc38](https://github.com/cameo6/gmt-python-sdk/commit/415dc38641adccd20641ed50500cd22457a0b01f))

## 0.31.0 (2026-04-03)

Full Changelog: [v0.30.0...v0.31.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.30.0...v0.31.0)

### Features

* **api:** api update ([6feda6e](https://github.com/cameo6/gmt-python-sdk/commit/6feda6ef1dd95f4c5d343d286f5d0cdfdcd8a40c))

## 0.30.0 (2026-03-27)

Full Changelog: [v0.29.0...v0.30.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.29.0...v0.30.0)

### Features

* **internal:** implement indices array format for query and form serialization ([6ef35c9](https://github.com/cameo6/gmt-python-sdk/commit/6ef35c9cef6f411ca6850daa6ce74e7e4b3f6545))


### Chores

* **ci:** skip lint on metadata-only changes ([ee3a69f](https://github.com/cameo6/gmt-python-sdk/commit/ee3a69ff5c07780d08c5ca7a0607949219c2e314))

## 0.29.0 (2026-03-24)

Full Changelog: [v0.28.0...v0.29.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.28.0...v0.29.0)

### Features

* **api:** api update ([5ef7788](https://github.com/cameo6/gmt-python-sdk/commit/5ef7788180e7b3c55e3d7deb0f4f828ecb71dd33))

## 0.28.0 (2026-03-24)

Full Changelog: [v0.27.1...v0.28.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.27.1...v0.28.0)

### Features

* **api:** api update ([d8f345c](https://github.com/cameo6/gmt-python-sdk/commit/d8f345cd620595d0869cc34711f768201695d7d8))


### Chores

* **internal:** update gitignore ([c2e249c](https://github.com/cameo6/gmt-python-sdk/commit/c2e249c38f976c3eca69c196d97191927da36540))

## 0.27.1 (2026-03-20)

Full Changelog: [v0.27.0...v0.27.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.27.0...v0.27.1)

### Bug Fixes

* sanitize endpoint path params ([6d2a959](https://github.com/cameo6/gmt-python-sdk/commit/6d2a959bae599064b628dfeb5bb5069b337c0cdf))

## 0.27.0 (2026-03-19)

Full Changelog: [v0.26.0...v0.27.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.26.0...v0.27.0)

### Features

* **api:** manual updates ([ff595bf](https://github.com/cameo6/gmt-python-sdk/commit/ff595bf16b8743cae98796cc0faead1b1918b924))

## 0.26.0 (2026-03-19)

Full Changelog: [v0.25.0...v0.26.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.25.0...v0.26.0)

### Features

* **api:** api update ([e2cc7ce](https://github.com/cameo6/gmt-python-sdk/commit/e2cc7ce08e452707d3e04a3b2d68e0cd9f8039cf))

## 0.25.0 (2026-03-19)

Full Changelog: [v0.24.2...v0.25.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.24.2...v0.25.0)

### Features

* **api:** manual updates ([7c3c060](https://github.com/cameo6/gmt-python-sdk/commit/7c3c060715f9b4ecca26af06b909abeaeb218538))


### Chores

* **internal:** tweak CI branches ([64e5f36](https://github.com/cameo6/gmt-python-sdk/commit/64e5f36e98a4937f8d51a5e52572f6b255c30ea8))

## 0.24.2 (2026-03-17)

Full Changelog: [v0.24.1...v0.24.2](https://github.com/cameo6/gmt-python-sdk/compare/v0.24.1...v0.24.2)

### Bug Fixes

* **deps:** bump minimum typing-extensions version ([410b34f](https://github.com/cameo6/gmt-python-sdk/commit/410b34ffd6285b8a671b284af7fa6df45de529bb))

## 0.24.1 (2026-03-17)

Full Changelog: [v0.24.0...v0.24.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.24.0...v0.24.1)

### Bug Fixes

* **pydantic:** do not pass `by_alias` unless set ([3d7f2bc](https://github.com/cameo6/gmt-python-sdk/commit/3d7f2bc45271fa41ecbe0b08cc82b3ab10b8a695))


### Chores

* **ci:** bump uv version ([b3c966d](https://github.com/cameo6/gmt-python-sdk/commit/b3c966d2b7a95389877fd001e8ab7a3cdfc987ff))
* **ci:** skip uploading artifacts on stainless-internal branches ([08dc917](https://github.com/cameo6/gmt-python-sdk/commit/08dc91786204947990f392f73fc82bb4cfb3441c))
* **internal:** add request options to SSE classes ([8bfa3bd](https://github.com/cameo6/gmt-python-sdk/commit/8bfa3bd7fc05cb67e742b06e715b646a76b4d59a))
* **internal:** codegen related update ([c3fd234](https://github.com/cameo6/gmt-python-sdk/commit/c3fd2343921fad94a00198ca01f42e389c685d72))
* **internal:** make `test_proxy_environment_variables` more resilient ([1c0e14a](https://github.com/cameo6/gmt-python-sdk/commit/1c0e14a892b21ec457328c4bc9fd4395ef3994f8))
* **internal:** make `test_proxy_environment_variables` more resilient to env ([928ca24](https://github.com/cameo6/gmt-python-sdk/commit/928ca2483867abd28f3d9276270860ce979c837b))

## 0.24.0 (2026-02-20)

Full Changelog: [v0.23.0...v0.24.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.23.0...v0.24.0)

### Features

* **api:** api update ([9298cec](https://github.com/cameo6/gmt-python-sdk/commit/9298cec08c58ae1190be6ecb8e2888a98349393f))


### Chores

* **internal:** remove mock server code ([1970190](https://github.com/cameo6/gmt-python-sdk/commit/1970190c7336410e04f6fd3fdd524ca1931b313a))
* update mock server docs ([534b35f](https://github.com/cameo6/gmt-python-sdk/commit/534b35fbbb71ff4e6f24f70cffc8b9e15e0e2a66))

## 0.23.0 (2026-02-16)

Full Changelog: [v0.22.1...v0.23.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.22.1...v0.23.0)

### Features

* **api:** api update ([2de2c57](https://github.com/cameo6/gmt-python-sdk/commit/2de2c57467780d18a1473b1298e201f148151f58))

## 0.22.1 (2026-02-13)

Full Changelog: [v0.22.0...v0.22.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.22.0...v0.22.1)

### Chores

* format all `api.md` files ([69fa483](https://github.com/cameo6/gmt-python-sdk/commit/69fa483e804814ea76ac259848a12f3d04a294ac))

## 0.22.0 (2026-02-12)

Full Changelog: [v0.21.1...v0.22.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.21.1...v0.22.0)

### Features

* **api:** api update ([cdec66b](https://github.com/cameo6/gmt-python-sdk/commit/cdec66bcbdbcb28ee2525caa32e0a07dc970fc86))

## 0.21.1 (2026-02-12)

Full Changelog: [v0.21.0...v0.21.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.21.0...v0.21.1)

### Chores

* **internal:** fix lint error on Python 3.14 ([f66890e](https://github.com/cameo6/gmt-python-sdk/commit/f66890e962a132c1902dd05416723e3a2cfeb286))

## 0.21.0 (2026-02-11)

Full Changelog: [v0.20.0...v0.21.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.20.0...v0.21.0)

### Features

* **api:** manual updates ([3f1b0cc](https://github.com/cameo6/gmt-python-sdk/commit/3f1b0cc249257574ba0053deb5bdab4cbaa3c89d))

## 0.20.0 (2026-02-11)

Full Changelog: [v0.19.0...v0.20.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.19.0...v0.20.0)

### Features

* **api:** api update ([038fe25](https://github.com/cameo6/gmt-python-sdk/commit/038fe25ca30a45dfedc413b62e0b38f9db546ce7))

## 0.19.0 (2026-02-11)

Full Changelog: [v0.18.0...v0.19.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.18.0...v0.19.0)

### Features

* **api:** api update ([f640b10](https://github.com/cameo6/gmt-python-sdk/commit/f640b10ae0f31e7c9e853c9ad272ea3ef4a99286))

## 0.18.0 (2026-02-10)

Full Changelog: [v0.17.0...v0.18.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.17.0...v0.18.0)

### Features

* **api:** manual updates ([027c54a](https://github.com/cameo6/gmt-python-sdk/commit/027c54af7465edf317e13d5a3e2fb2a32800eebd))

## 0.17.0 (2026-02-10)

Full Changelog: [v0.16.0...v0.17.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.16.0...v0.17.0)

### Features

* **api:** manual updates ([ac3b39a](https://github.com/cameo6/gmt-python-sdk/commit/ac3b39a6c26577cfb7a62410c549e2910acbc476))


### Chores

* **internal:** bump dependencies ([e98c11d](https://github.com/cameo6/gmt-python-sdk/commit/e98c11d38a93596333398b891afbe0a2fb3d3449))

## 0.16.0 (2026-02-09)

Full Changelog: [v0.15.0...v0.16.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.15.0...v0.16.0)

### Features

* **api:** manual updates ([6815298](https://github.com/cameo6/gmt-python-sdk/commit/68152986071f9667f88067fab0b0eb641949e5f6))

## 0.15.0 (2026-02-09)

Full Changelog: [v0.14.0...v0.15.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.14.0...v0.15.0)

### Features

* **api:** api update ([4b19110](https://github.com/cameo6/gmt-python-sdk/commit/4b19110749d28de7b77a6608274395953ea3f28c))

## 0.14.0 (2026-01-30)

Full Changelog: [v0.13.0...v0.14.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.13.0...v0.14.0)

### Features

* **client:** add custom JSON encoder for extended type support ([09619c4](https://github.com/cameo6/gmt-python-sdk/commit/09619c46443faf76be753075518b53560d6dd958))

## 0.13.0 (2026-01-27)

Full Changelog: [v0.12.0...v0.13.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.12.0...v0.13.0)

### Features

* **api:** api update ([f475b49](https://github.com/cameo6/gmt-python-sdk/commit/f475b49d3d4b8c3473b7be6ea2d7e45990c6a718))


### Chores

* **ci:** upgrade `actions/github-script` ([b84addd](https://github.com/cameo6/gmt-python-sdk/commit/b84addd41b71ccef80ac6f3f0d7f2f3e0b027981))

## 0.12.0 (2026-01-23)

Full Changelog: [v0.11.0...v0.12.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.11.0...v0.12.0)

### Features

* **api:** api update ([20c9e93](https://github.com/cameo6/gmt-python-sdk/commit/20c9e931208e74b61ca4488a1e44da718d84861e))


### Chores

* **internal:** update `actions/checkout` version ([48d8629](https://github.com/cameo6/gmt-python-sdk/commit/48d8629cd4c6af5b7381be23785209366c085e6d))

## 0.11.0 (2026-01-14)

Full Changelog: [v0.10.0...v0.11.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.10.0...v0.11.0)

### Features

* **client:** add support for binary request streaming ([4630e55](https://github.com/cameo6/gmt-python-sdk/commit/4630e558cea821aaf9f4997ff14fdcf524951b29))


### Chores

* **internal:** codegen related update ([3c1fe79](https://github.com/cameo6/gmt-python-sdk/commit/3c1fe79d3b6ff994d9b238c9155095dc33668f62))

## 0.10.0 (2025-12-19)

Full Changelog: [v0.9.1...v0.10.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.9.1...v0.10.0)

### Features

* **api:** api update ([c34332a](https://github.com/cameo6/gmt-python-sdk/commit/c34332a8618301f5674dcf581e56bea5974a2c43))


### Chores

* **internal:** add `--fix` argument to lint script ([6479356](https://github.com/cameo6/gmt-python-sdk/commit/647935661dfca80dfdd23a8ee5edf945a15cf5d2))

## 0.9.1 (2025-12-18)

Full Changelog: [v0.9.0...v0.9.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.9.0...v0.9.1)

### Bug Fixes

* use async_to_httpx_files in patch method ([01da89f](https://github.com/cameo6/gmt-python-sdk/commit/01da89fb6f5f397296cb14ba73339014b59317bd))


### Chores

* speedup initial import ([61ca4cf](https://github.com/cameo6/gmt-python-sdk/commit/61ca4cf2538df91511c37987784aee18dc1e1ea6))


### Refactors

* **internal:** switch from rye to uv ([8790e4c](https://github.com/cameo6/gmt-python-sdk/commit/8790e4c2f0c0736777981ec7be27d827005a0fce))

## 0.9.0 (2025-12-16)

Full Changelog: [v0.8.1...v0.9.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.8.1...v0.9.0)

### Features

* **api:** api update ([9c51a24](https://github.com/cameo6/gmt-python-sdk/commit/9c51a2476545a87b6e9fdca7a08146622481cd79))


### Chores

* add missing docstrings ([5088121](https://github.com/cameo6/gmt-python-sdk/commit/5088121003e1f2bd957b032eb6ed5feb69845e7c))
* **internal:** add missing files argument to base client ([6670116](https://github.com/cameo6/gmt-python-sdk/commit/6670116e267787988bf6a7f8a2a63033ee5465ee))

## 0.8.1 (2025-12-09)

Full Changelog: [v0.8.0...v0.8.1](https://github.com/cameo6/gmt-python-sdk/compare/v0.8.0...v0.8.1)

### Bug Fixes

* **types:** allow pyright to infer TypedDict types within SequenceNotStr ([58aeecc](https://github.com/cameo6/gmt-python-sdk/commit/58aeecc79443b9b01525e4fee4175a17d032de39))

## 0.8.0 (2025-12-08)

Full Changelog: [v0.7.0...v0.8.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.7.0...v0.8.0)

### Features

* **api:** api update ([3def11a](https://github.com/cameo6/gmt-python-sdk/commit/3def11a05f9c92676f251e7a2af305fa2be5d5bc))

## 0.7.0 (2025-12-08)

Full Changelog: [v0.6.0...v0.7.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.6.0...v0.7.0)

### Features

* **api:** add refund repository ([d8db552](https://github.com/cameo6/gmt-python-sdk/commit/d8db552d131f6c5ef561b525a88ddb640367f381))

## 0.6.0 (2025-12-08)

Full Changelog: [v0.5.0...v0.6.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.5.0...v0.6.0)

### Features

* **api:** api update ([67ec995](https://github.com/cameo6/gmt-python-sdk/commit/67ec995a28fb98f9e262bf599c0549e0cdae73ba))

## 0.5.0 (2025-12-08)

Full Changelog: [v0.4.0...v0.5.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.4.0...v0.5.0)

### Features

* **api:** add webhooks endpoint ([eb61be5](https://github.com/cameo6/gmt-python-sdk/commit/eb61be5bdfde7153dc653d265893f5c1ef21b4ca))

## 0.4.0 (2025-12-08)

Full Changelog: [v0.3.0...v0.4.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.3.0...v0.4.0)

### Features

* **api:** api update ([6fd4046](https://github.com/cameo6/gmt-python-sdk/commit/6fd4046e10082492f50987970e6880390272ba37))


### Chores

* update lockfile ([dbbf2e9](https://github.com/cameo6/gmt-python-sdk/commit/dbbf2e9f243aa59dd4eb64246cab4eaec204f506))

## 0.3.0 (2025-11-28)

Full Changelog: [v0.2.0...v0.3.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.2.0...v0.3.0)

### Features

* **api:** api update ([3d8f73c](https://github.com/cameo6/gmt-python-sdk/commit/3d8f73c03a372b6bacad14b4925d1350fab12548))

## 0.2.0 (2025-11-28)

Full Changelog: [v0.1.0...v0.2.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.1.0...v0.2.0)

### Features

* **api:** api update ([31f9595](https://github.com/cameo6/gmt-python-sdk/commit/31f9595ad1832708e52ebdd77acd34776e19a890))

## 0.1.0 (2025-11-28)

Full Changelog: [v0.0.1...v0.1.0](https://github.com/cameo6/gmt-python-sdk/compare/v0.0.1...v0.1.0)

### Features

* **api:** api update ([0ba3d7e](https://github.com/cameo6/gmt-python-sdk/commit/0ba3d7e4e9a87866e89d244fd6c7ca98a59236af))
* **api:** manual updates ([81d9f33](https://github.com/cameo6/gmt-python-sdk/commit/81d9f33de9f266d7c5e06379cf75d55a40f1366a))


### Bug Fixes

* ensure streams are always closed ([5ab47f0](https://github.com/cameo6/gmt-python-sdk/commit/5ab47f0219cc85563e6e7352e460cda9275f1601))


### Chores

* **deps:** mypy 1.18.1 has a regression, pin to 1.17 ([a1731e0](https://github.com/cameo6/gmt-python-sdk/commit/a1731e0758cf5de45fb93fd59fc03dbfbb1a806a))
* update SDK settings ([2d9f3a9](https://github.com/cameo6/gmt-python-sdk/commit/2d9f3a90bc50ded9e8df86031ffd6509852d9bd6))
* update SDK settings ([904acac](https://github.com/cameo6/gmt-python-sdk/commit/904acacb04e79821b2f5ac9990b09e8ec6bd8fdc))
