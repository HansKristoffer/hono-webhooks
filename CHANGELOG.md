# Changelog

## [0.7.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.6.0...v0.7.0) (2026-12-09)


### ⚠ BREAKING CHANGES

* omit body and query from event summaries by default and require verify on GET webhooks ([#26](https://github.com/HansKristoffer/hono-webhooks/issues/26))

### Features

* omit body and query from event summaries by default and require verify on GET webhooks ([#26](https://github.com/HansKristoffer/hono-webhooks/issues/26)) ([1a28c32](https://github.com/HansKristoffer/hono-webhooks/commit/1a28c323e6079b28e03f9b883d0f9c2640cfa2a0))

## [0.6.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.5.1...v0.6.0) (2026-11-12)


### ⚠ BREAKING CHANGES

* require verify on webhooks, cap body size, add shared-secret, Infisical, Twilio and HubSpot schemes ([#24](https://github.com/HansKristoffer/hono-webhooks/issues/24))

### Features

* require verify on webhooks, cap body size, add shared-secret, Infisical, Twilio and HubSpot schemes ([#24](https://github.com/HansKristoffer/hono-webhooks/issues/24)) ([8853824](https://github.com/HansKristoffer/hono-webhooks/commit/885382455b8ed6b261fd274780a2e51d036fce49))

## [0.5.1](https://github.com/HansKristoffer/hono-webhooks/compare/v0.5.0...v0.5.1) (2026-10-21)


### Bug Fixes

* **cli:** make list, schema and test real commands ([#20](https://github.com/HansKristoffer/hono-webhooks/issues/20)) ([eed130b](https://github.com/HansKristoffer/hono-webhooks/commit/eed130b7a91dffea01d389954ba0cc25befbc7a9))

## [0.5.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.4.1...v0.5.0) (2026-10-21)


### Features

* **otel:** webhookMetrics definitions and a webhook.completed logger ([#18](https://github.com/HansKristoffer/hono-webhooks/issues/18)) ([30634de](https://github.com/HansKristoffer/hono-webhooks/commit/30634de8e8489c1f5b7aa01854afef53bf05e217))

## [0.4.1](https://github.com/HansKristoffer/hono-webhooks/compare/v0.4.0...v0.4.1) (2026-10-21)


### Miscellaneous Chores

* release 0.4.1 ([6b6dba8](https://github.com/HansKristoffer/hono-webhooks/commit/6b6dba848272eda887cb1cee92a835b7ab2bfbe8))

## [0.4.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.3.0...v0.4.0) (2026-10-20)


### Features

* hono-webhooks/otel subpath with spans and metrics ([#14](https://github.com/HansKristoffer/hono-webhooks/issues/14)) ([6f018c6](https://github.com/HansKristoffer/hono-webhooks/commit/6f018c6f89be3de8ec3d50fac45e2abf846bc4ff))

## [0.3.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.2.0...v0.3.0) (2026-09-28)


### Features

* svix signature scheme for Resend, Clerk and Standard Webhooks ([#12](https://github.com/HansKristoffer/hono-webhooks/issues/12)) ([dcc7a03](https://github.com/HansKristoffer/hono-webhooks/commit/dcc7a033947acfb2449cca5eb03161acbb1e16a6))


### Bug Fixes

* **cli:** rerun under Bun when Node can't load the module ([#13](https://github.com/HansKristoffer/hono-webhooks/issues/13)) ([693e88e](https://github.com/HansKristoffer/hono-webhooks/commit/693e88e4a9ba6c46ddcf1660dfb6860f075461d9))
* run verify before validating params, query and headers ([#9](https://github.com/HansKristoffer/hono-webhooks/issues/9)) ([0446e4b](https://github.com/HansKristoffer/hono-webhooks/commit/0446e4b5787f6cbc874cb68e44f6aad932f83081))
* summarizeEvent leaves error empty for validation failures ([#11](https://github.com/HansKristoffer/hono-webhooks/issues/11)) ([3a6b52f](https://github.com/HansKristoffer/hono-webhooks/commit/3a6b52f14d98cf204d475872dc9a1c4327e10a0c))

## [0.2.0](https://github.com/HansKristoffer/hono-webhooks/compare/v0.1.1...v0.2.0) (2026-09-28)


### ⚠ BREAKING CHANGES

* event.path is relative to the mount point (use event.c.req.path for the full path), onError no longer silences the default console.error (use logErrors: false), and hono >= 4.8 is required.

### Features

* around hook that wraps each request with the route known ([#6](https://github.com/HansKristoffer/hono-webhooks/issues/6)) ([eb21dfa](https://github.com/HansKristoffer/hono-webhooks/commit/eb21dfa35d2888dd9e28ecf0dcf9012df1fc2cd8))
* describeWebhooks, testWebhook and CLI --preload/--sign ([#8](https://github.com/HansKristoffer/hono-webhooks/issues/8)) ([2ccf930](https://github.com/HansKristoffer/hono-webhooks/commit/2ccf93093080da03147892bd5661f3ec5795b7ce))
* relative event paths, typed event parts, summarizeEvent and logErrors ([#7](https://github.com/HansKristoffer/hono-webhooks/issues/7)) ([460d4fa](https://github.com/HansKristoffer/hono-webhooks/commit/460d4fa8899edf56470ab18a944ae0b40876f85e))
* signature verification with verify and hono-webhooks/signatures ([#4](https://github.com/HansKristoffer/hono-webhooks/issues/4)) ([5f2fe98](https://github.com/HansKristoffer/hono-webhooks/commit/5f2fe98839ef32434c41507e386f95ddfae17519))

## [0.1.1](https://github.com/HansKristoffer/hono-webhooks/compare/v0.1.0...v0.1.1) (2026-09-28)


### Bug Fixes

* use a clean bin path so npm publishes without warnings ([#2](https://github.com/HansKristoffer/hono-webhooks/issues/2)) ([31f67ae](https://github.com/HansKristoffer/hono-webhooks/commit/31f67ae17ce4bdcb89a9c5ac8165427c970611c9))
