## v0.18.2 (2026-12-14)

### Fix

- **deps**: remove the direct meteorjson[orjson] dependency ([623b515](https://github.com/aignostics/foundry-python-core/commit/623b515c17c5d43dd024ee38cbe0291b1ceaf1c8))
- **deps**: require nicegui>=4.2.0 for GHSA-v8r2-w4jh-4x2g ([9715f75](https://github.com/aignostics/foundry-python-core/commit/9715f75ff4f9f1b8f7d334325e0dbe757e66250f))
- **deps**: replace orjson with meteorjson (#172) ([3a42940](https://github.com/aignostics/foundry-python-core/commit/3a42940ada08b0b9a3102c37b0b5e43a3088cf1e))

## v0.18.1 (2026-12-10)

### Fix

- **otel**: support opentelemetry-sdk 1.46 ([e31f717](https://github.com/aignostics/foundry-python-core/commit/e31f717bb49bd355cc2ec56f45928fd132551bd2))
- **deps**: cap opentelemetry-sdk below 1.46 ([421c589](https://github.com/aignostics/foundry-python-core/commit/421c589ee10fdb96686e856b71c31eda21d1f69d))
- **deps**: upgrade filelock to 4.3.3 ([31efcf3](https://github.com/aignostics/foundry-python-core/commit/31efcf3c6d98c415808b57f96fa5f95701a9fe82))
- **deps**: update dependency nicegui to v4 (#157) ([c8e8f00](https://github.com/aignostics/foundry-python-core/commit/c8e8f00a4c93ed1b26db32ea31e4cb42382fd471))
- **deps**: bump authlib, joserfc, msgpack to clear audit CVEs (#139) ([2467d43](https://github.com/aignostics/foundry-python-core/commit/2467d43b1ba72060a6e5f0aa23315a6f4374896d))
- **deps**: bump authlib and msgpack to clear audit CVEs (#137) ([e976731](https://github.com/aignostics/foundry-python-core/commit/e9767314eb64c5c0b0a5e86a57786853fa5f5bb9))
- **deps**: upgrade locked packages with known advisories (#133) ([9b6151f](https://github.com/aignostics/foundry-python-core/commit/9b6151f370c2478b721f6c4fc0757703d8a632b9))
- **deps**: distrust compromised eMudhra intermediates (#129) ([9ce79c9](https://github.com/aignostics/foundry-python-core/commit/9ce79c94c550e9bce62cc6bce09f4e21ed000766))

## v0.18.0 (2026-09-28)

### BREAKING CHANGE

- SentrySettings has no enable_logs field, and
{PREFIX}SENTRY_ENABLE_LOGS has no effect. Pass
LoggingIntegration(capture_sentry_logs=True) or
LoguruIntegration(capture_sentry_logs=True) to send log records to
Sentry Logs. ([0062879](https://github.com/aignostics/foundry-python-core/commit/0062879c24ecc78a28198c96e8a78d0d2c85b54a))
- foundry-core requires sentry-sdk 2.68.0 or later. ([d5765cc](https://github.com/aignostics/foundry-python-core/commit/d5765ccc0931a9c552b6e92b08c999721cf123c3))
- {PREFIX}SENTRY_ENABLE_LOGS defaults to false. Log records no
longer go to Sentry Logs unless a service opts in. ([fc5bc97](https://github.com/aignostics/foundry-python-core/commit/fc5bc972ea6e56539e2aac6501d9acdd1b5973b2))
- Sentry no longer adds sentry-trace and baggage headers to
outbound requests. Set {PREFIX}SENTRY_TRACE_PROPAGATION_TARGETS to a JSON list of
host regexes to opt in. ([96de564](https://github.com/aignostics/foundry-python-core/commit/96de56496215335571fa770ea44f8679fa1f7083))
- Sentry HTTP breadcrumbs and transaction spans no longer carry
the query string or the fragment of the request URL. ([89a2574](https://github.com/aignostics/foundry-python-core/commit/89a25742498d29b123dbce9f4cc341850de1060b))
- logging_initialize sets the httpx, httpx2 and urllib3 loggers
to WARNING. INFO request lines no longer get to the log sinks. ([3708fb3](https://github.com/aignostics/foundry-python-core/commit/3708fb3aa0d95363d703abf8731bac8a1a66cba2))
- the OTLP log sink drops records below {PREFIX}LOG_LEVEL and
records that the boot() log_filter rejects. ([0845bbd](https://github.com/aignostics/foundry-python-core/commit/0845bbd3de92a6eca711f4a2894498e996119dbc))
- set_sentry_user no longer sends email, name, nickname, given
name, family name, picture, org name or updated_at to Sentry. ([7df3c1b](https://github.com/aignostics/foundry-python-core/commit/7df3c1b0779d35d160614ed5711c788576b3fb6b))
- Sentry events no longer include request bodies. Set
{PREFIX}SENTRY_MAX_REQUEST_BODY_SIZE to small, medium or always to restore them. ([bb4780a](https://github.com/aignostics/foundry-python-core/commit/bb4780ac8d8f54c4e76b8b59f12e1339c31fde92))
- Sentry events no longer include frame local variables. Set
{PREFIX}SENTRY_INCLUDE_LOCAL_VARIABLES=true to restore them. ([2deddf2](https://github.com/aignostics/foundry-python-core/commit/2deddf29bb7e661e202db4fc1013208518495229))

### Fix

- **sentry**: remove the enable_logs setting ([0062879](https://github.com/aignostics/foundry-python-core/commit/0062879c24ecc78a28198c96e8a78d0d2c85b54a))
- **sentry**: disable Sentry logs by default ([fc5bc97](https://github.com/aignostics/foundry-python-core/commit/fc5bc972ea6e56539e2aac6501d9acdd1b5973b2))
- **sentry**: send trace headers to allowed hosts ([96de564](https://github.com/aignostics/foundry-python-core/commit/96de56496215335571fa770ea44f8679fa1f7083))
- **sentry**: strip query strings from breadcrumbs ([89a2574](https://github.com/aignostics/foundry-python-core/commit/89a25742498d29b123dbce9f4cc341850de1060b))
- **log**: silence httpx and urllib3 request logs ([3708fb3](https://github.com/aignostics/foundry-python-core/commit/3708fb3aa0d95363d703abf8731bac8a1a66cba2))
- **otel**: apply log level and filter to OTLP sink ([0845bbd](https://github.com/aignostics/foundry-python-core/commit/0845bbd3de92a6eca711f4a2894498e996119dbc))
- **sentry**: send only user and org IDs ([7df3c1b](https://github.com/aignostics/foundry-python-core/commit/7df3c1b0779d35d160614ed5711c788576b3fb6b))
- **sentry**: stop sending request bodies ([bb4780a](https://github.com/aignostics/foundry-python-core/commit/bb4780ac8d8f54c4e76b8b59f12e1339c31fde92))
- **sentry**: stop sending frame local variables ([2deddf2](https://github.com/aignostics/foundry-python-core/commit/2deddf29bb7e661e202db4fc1013208518495229))
- **database**: hide bound parameters in errors ([eea4aeb](https://github.com/aignostics/foundry-python-core/commit/eea4aebc4807ee721fd768dcba0428db063d5c8c))

### Refactor

- **sentry**: capture real events in tests ([4436aee](https://github.com/aignostics/foundry-python-core/commit/4436aeec2f7f612b37630c37d93e16d9603f6506))

## v0.17.1 (2026-09-21)

## v0.17.0 (2026-08-21)

### Feat

- **otel**: forward loguru extras to OTLP logs ([907b0cd](https://github.com/aignostics/foundry-python-core/commit/907b0cd919255d24cf17ebe34259ec43c99fda31))

## v0.16.1 (2026-07-28)

### Fix

- **log**: preserve loguru context in stdlib intercept ([ebdee11](https://github.com/aignostics/foundry-python-core/commit/ebdee1174ab431ed7a1fbead9d6a5615d73df5c7))

## v0.16.0 (2026-07-21)

### Feat

- **otel**: add OpenTelemetry tracing, metrics, and log export support ([848e396](https://github.com/aignostics/foundry-python-core/commit/848e3962a26ea2f6985cd3220e2fad6d965ec945))

### Fix

- **otel**: patch pathlib.Path.is_file, not os.path.isfile, in cert default tests ([2f92818](https://github.com/aignostics/foundry-python-core/commit/2f9281814bb9c9aab80582565489a6558677c504))
- **otel**: default semconv stability opt-in, move CA trust to the OS ([8e83561](https://github.com/aignostics/foundry-python-core/commit/8e8356101f93e9bb5f5f69dce6999dd75301b34a))
- Upgrade setuptools to fix CVE ([0610197](https://github.com/aignostics/foundry-python-core/commit/06101977ebf16226c04102e0e771b15d1d069cc8))

## v0.15.3 (2026-06-18)

### Fix

- internal super admin cookie schema name (#91) ([db3b84d](https://github.com/aignostics/foundry-python-core/commit/db3b84d71a9ed4e76f637cc0a64d5a0c863d629e))

## v0.15.2 (2026-06-16)

### Fix

- **ci**: run CI workflow on version tags (#90) ([3d54756](https://github.com/aignostics/foundry-python-core/commit/3d54756c0141496d5f937b37bf0fe34eea35d676))

## v0.15.1 (2026-06-16)

## v0.15.0 (2026-06-16)

### Feat

- **auth**: add superadmin role support and auth-disabled bypass (#88) ([498d2c1](https://github.com/aignostics/foundry-python-core/commit/498d2c1569d452c65c96919503dfbcfcec299c4d))

### Fix

- **health**: remove uptime_statistics from Health model (#87) ([14db734](https://github.com/aignostics/foundry-python-core/commit/14db734ce85da6f79be2d510490cea8f6b291319))
- **auth**: collapse OpenAPI security schemes from 8 to 2 (#86) ([41250f5](https://github.com/aignostics/foundry-python-core/commit/41250f5399712de711462815d35b74140c21c0c5))

## v0.14.1 (2026-05-28)

### Fix

- **gui**: mitigate CVE-2026-48710 (BadHost) (#73) ([97a876d](https://github.com/aignostics/foundry-python-core/commit/97a876d4c1b75c7c3c2c6a292f47216f2b8914ac))
- **deps**: update dependency rich to v15 ([825675d](https://github.com/aignostics/foundry-python-core/commit/825675dad7390e6c612a41b41afa2c01bfbfb7ec))
- **lint**: resolve ruff and pyright errors ([bc09790](https://github.com/aignostics/foundry-python-core/commit/bc09790f8631484e319479712522e2b73f0d8912))
- **ci**: add --no-build to uv sync in bump workflow ([e41467c](https://github.com/aignostics/foundry-python-core/commit/e41467c42929540d13bd4492e035618e2d249fd8))
- **ci**: use grep/sed for version extraction in workflows ([815be6f](https://github.com/aignostics/foundry-python-core/commit/815be6fa337b13ed94b1e00f568a44dcb5d9c754))

## v0.14.0 (2026-04-29)

### Feat

- **auth**: consolidate auth config in AuthSettings (#57) ([4e3b540](https://github.com/aignostics/foundry-python-core/commit/4e3b5403674a4afc342776acfe2eb491bf37c05b))

## v0.13.0 (2026-04-27)

### Feat

- **foundry**: add python_version_minor computed field (#56) ([8532af8](https://github.com/aignostics/foundry-python-core/commit/8532af80914a29bc3f4b7d4e1ffeb2d8aecd9c8b))

## v0.12.1 (2026-04-14)

### Fix

- **api.auth**: pass ctx.env_file to AuthSettings ([587fcf7](https://github.com/aignostics/foundry-python-core/commit/587fcf77c9a06289dbaa5b72bfcbefd5d0f43b85))

## v0.12.0 (2026-04-13)

### Feat

- add py.typed file ([05b27fc](https://github.com/aignostics/foundry-python-core/commit/05b27fc943b1595656d0794e61bc68fb83758981))

## v0.11.1 (2026-04-10)

### Fix

- **gui**: decrease BROWSER_RECONNECT_TIMEOUT ([04d2e5e](https://github.com/aignostics/foundry-python-core/commit/04d2e5e9d45718655b3784505e7e872cced3d8cc))

## v0.11.0 (2026-04-10)

### Feat

- **scheduler**: add BaseJoblet to foundry-core ([a707e8c](https://github.com/aignostics/foundry-python-core/commit/a707e8c8e0f11b0456625cafe291a4adac46efcf))

## v0.10.0 (2026-04-10)

### Feat

- **gui**: default page title to context name ([928c4da](https://github.com/aignostics/foundry-python-core/commit/928c4dad7bced7513457c0b78837bb1364555b2f))

### Refactor

- **gui**: extract _frame_context to reduce cognitive complexity ([a4134d9](https://github.com/aignostics/foundry-python-core/commit/a4134d90e76f921d82a16f2245ec771ec76ad64f))
- clean duplicate test helpers/fixtures ([3fa8882](https://github.com/aignostics/foundry-python-core/commit/3fa88827196d06eb6ae78209d85b8b33e88ec14f))

## v0.9.0 (2026-04-09)

### Feat

- **gui**: registry-based page registration with frame injection (#39) ([c22b79e](https://github.com/aignostics/foundry-python-core/commit/c22b79e02c1a920a127400a045ead2db5e181fe4))

## v0.8.2 (2026-04-08)

### Fix

- trigger version bump ([994f9f5](https://github.com/aignostics/foundry-python-core/commit/994f9f5e1898eac1b6c3c95d5b933d895e4ceea0))

## v0.8.1 (2026-04-08)

### Fix

- **api**: propagate exception handlers to versioned apps ([47a78a0](https://github.com/aignostics/foundry-python-core/commit/47a78a0356615eb56a8bd95745c9de0047bb8798))

## v0.8.0 (2026-04-07)

### Feat

- **foundry**: add PackageMetadata to FoundryContext ([8e8f904](https://github.com/aignostics/foundry-python-core/commit/8e8f90429999e485d49f1feddf903ee0eba80b1f))

### Refactor

- **api**: derive metadata from context in api.core helpers ([df0a01f](https://github.com/aignostics/foundry-python-core/commit/df0a01fb582dc9163af081a32fb6233d9646c2e9))

## v0.7.2 (2026-04-02)

### Fix

- **api**: guard get_user against non-dict session ([6828e28](https://github.com/aignostics/foundry-python-core/commit/6828e28b36026e25e6f75948c1589c156b59f6cb))

## v0.7.1 (2026-04-02)

### Fix

- **database**: normalise asyncpg to psycopg in get_url ([4918893](https://github.com/aignostics/foundry-python-core/commit/4918893a261ec69e4a60daa991dc71166212f9c9))

## v0.7.0 (2026-04-01)

### Feat

- **database**: resolve env_file from active context in DatabaseSettings ([1bb1483](https://github.com/aignostics/foundry-python-core/commit/1bb1483b86e743b06ddadda1af1af47d7480ccc3))

### Fix

- **foundry**: detect db url in .env files in from_package ([e6bd18d](https://github.com/aignostics/foundry-python-core/commit/e6bd18d3d11d1c509f7eaf61255cdeb27c232505))

## v0.6.2 (2026-03-31)

### Fix

- **database**: env var for db_name is NAME not DB_NAME ([e1418ab](https://github.com/aignostics/foundry-python-core/commit/e1418ab27ca1ac154d6a61f9142ad6e346c4f1e8))

## v0.6.1 (2026-03-31)

### Fix

- **database**: rename max_overflow to pool_max_overflow ([5c7f26c](https://github.com/aignostics/foundry-python-core/commit/5c7f26ca1cce0a254d39e4547530397f2ffc6493))

## v0.6.0 (2026-03-31)

### Feat

- add autoconfigured DatabaseSettings ([0de7adf](https://github.com/aignostics/foundry-python-core/commit/0de7adf41f5c8138c3428424f07a839a6b46b0d8))
- **foundry**: auto-inject third_party into sys.path ([884b120](https://github.com/aignostics/foundry-python-core/commit/884b12096e82b2591a4ed1d70bb3149b3d393154))

### Fix

- **api**: make AuthSettings fields mandatory ([acf40ec](https://github.com/aignostics/foundry-python-core/commit/acf40ec3111b17573439f627fcfc2e4c58f4dde4))

## v0.5.0 (2026-03-31)

### Feat

- **foundry**: add version_with_vcs_ref to FoundryContext ([424a1e4](https://github.com/aignostics/foundry-python-core/commit/424a1e4dfcccc157b208f03238b14c8d72e5918c))

### Refactor

- **user_agent**: replace explicit params with context ([d903eb2](https://github.com/aignostics/foundry-python-core/commit/d903eb22441858fabe4488809937aba89858124c))
- **tests**: replace direct FoundryContext() calls with make_context() helper ([a44d9ad](https://github.com/aignostics/foundry-python-core/commit/a44d9adea4ba7a57dd278a62cfa7d43e60177217))

## v0.4.0 (2026-03-30)

### Feat

- **api**: add versions param to init_api() ([e80ca06](https://github.com/aignostics/foundry-python-core/commit/e80ca06c77a7fb77604a728103d535dfca47c4ec))
- **foundry**: add python_version to FoundryContext ([0878ae7](https://github.com/aignostics/foundry-python-core/commit/0878ae7713502f4565ddde769413d9a49ab923a9))

### Fix

- **sentry**: derive env_prefix from FoundryContext ([4c4b748](https://github.com/aignostics/foundry-python-core/commit/4c4b748f154c9f4fc9f345861122e28649e99626))

## v0.3.0 (2026-03-30)

### Feat

- use FoundryContext in all modules (#18) ([a99873c](https://github.com/aignostics/foundry-python-core/commit/a99873c99ff0c7bd68e9f8f9dd5301766709a731))
- **di**: drop project_name, use context only ([4959a59](https://github.com/aignostics/foundry-python-core/commit/4959a59510af03b000cf6cde7dae14e0111a1e56))
- **foundry**: add FoundryContext and set_context() ([3cf6f69](https://github.com/aignostics/foundry-python-core/commit/3cf6f6959654f9f0e76bcef5a0707cff0a7e6cc0))
- **gui**: add NiceGUI page helpers and nav builder ([49e28f6](https://github.com/aignostics/foundry-python-core/commit/49e28f6f3f5ae6c6a1fbdcb7a4260af5c4e97990))
- **boot**: add parameterised boot() sequence ([cb63a75](https://github.com/aignostics/foundry-python-core/commit/cb63a75824aa9f9fccba76a165113f22af563893))
- **api**: add VersionedAPIRouter, init_api, and api package ([b003c21](https://github.com/aignostics/foundry-python-core/commit/b003c2118ca88805218656a738c97207b7210a14))
- **api**: add Auth0 authentication dependencies ([47dbd6f](https://github.com/aignostics/foundry-python-core/commit/47dbd6fbcac06f911cbdab51e335202ced8f1195))

### Fix

- **tests**: extract constants, document empty stubs ([784af4f](https://github.com/aignostics/foundry-python-core/commit/784af4f9df2a0dc9ed6e0056c8c144ff2b053e26))
- **gui**: render page content inside frame context ([e524978](https://github.com/aignostics/foundry-python-core/commit/e524978384dc396fbbe7c193331616bcca697fe6))

### Refactor

- **gui**: extract helpers to reduce gui_run complexity ([5beeaf3](https://github.com/aignostics/foundry-python-core/commit/5beeaf3e424eb7396a7a4edd7addfb3a05d79e21))

## v0.2.0 (2026-03-26)

### Feat

- **cli**: add prepare_cli with project_name injection ([78cc4e1](https://github.com/aignostics/foundry-python-core/commit/78cc4e16394d4522707f7d3f018d13cb1427719b))
- **database**: add async SQLAlchemy session management ([af91937](https://github.com/aignostics/foundry-python-core/commit/af91937c9fa838f1eb297449662beb6e744c1e83))
- **service**: add BaseService with FastAPI DI support ([c393d9a](https://github.com/aignostics/foundry-python-core/commit/c393d9af562dbb9ce0a7cbc63bdcf7f7a95c1f74))
- **user_agent**: add parameterised user_agent() ([ae3b27b](https://github.com/aignostics/foundry-python-core/commit/ae3b27b2270579310cf38e0b2fb92dfe3687708d))
- **sentry**: add configurable sentry_initialize and SentrySettings ([61fd5c8](https://github.com/aignostics/foundry-python-core/commit/61fd5c824f7f387ae090c325434771c9ff56a32a))
- **log**: add configurable logging_initialize and LogSettings ([e283f67](https://github.com/aignostics/foundry-python-core/commit/e283f67d86577dbd42094230c7d11714d67517c7))
- **api**: add ApiException hierarchy and handlers ([b055518](https://github.com/aignostics/foundry-python-core/commit/b055518d812687c43a5e3e6366614d6aa36a320f))
- **process**: add ProcessInfo and get_process_info ([c8d168f](https://github.com/aignostics/foundry-python-core/commit/c8d168fab874d98cdd6022bb0554090c92a1c3ac))
- **models**: add OutputFormat StrEnum ([e19cea5](https://github.com/aignostics/foundry-python-core/commit/e19cea57017502cdb4c48217a5eefa8e2d1497a8))

## v0.1.0 (2026-03-26)

### Feat

- **di**: add dependency injection module ([e351ea8](https://github.com/aignostics/foundry-python-core/commit/e351ea85cee6e723d7001b5c18e3f886ccf566af))
- **settings**: add OpaqueSettings and load_settings (#7) ([fc25de4](https://github.com/aignostics/foundry-python-core/commit/fc25de49cc9dc64a3a2b3736be9396085002b092))
- **console**: add themed Rich console (#6) ([337efb6](https://github.com/aignostics/foundry-python-core/commit/337efb649b9b324989a1dc2c1f8d13ef24b843b7))
- add health module ([2b656bb](https://github.com/aignostics/foundry-python-core/commit/2b656bb5dfe03275aa1d942c5cab16d14077d50e))
