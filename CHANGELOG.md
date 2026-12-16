# Changelog

## [6.2.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v6.1.0...tremendous-v6.2.0) (2026-12-16)


### Features

* add `failed_at` and `failed_reason` to Topup ([5ad68ef](https://github.com/tremendous-rewards/tremendous-node/commit/5ad68efee5a5049fbe80cda022a7364633f63b0c))
* add `failed` status to Topup ([5ad68ef](https://github.com/tremendous-rewards/tremendous-node/commit/5ad68efee5a5049fbe80cda022a7364633f63b0c))

## [6.1.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v6.0.0...tremendous-v6.1.0) (2026-11-25)


### Features

* add `total_count` to list campaigns response ([94845fa](https://github.com/tremendous-rewards/tremendous-node/commit/94845fa20985f967d09ea5feb2ff5449c056e511))
* add pagination to list campaigns endpoint ([94845fa](https://github.com/tremendous-rewards/tremendous-node/commit/94845fa20985f967d09ea5feb2ff5449c056e511))

## [6.0.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v5.0.0...tremendous-v6.0.0) (2026-11-07)


### ⚠ BREAKING CHANGES

* remove create API key endpoint

### Features

* add `crypto_currency` product category ([cb688df](https://github.com/tremendous-rewards/tremendous-node/commit/cb688dfd13eaed53bffd84d27d4dd97752f5b298))
* add `timezone` field to Organization responses ([eec061a](https://github.com/tremendous-rewards/tremendous-node/commit/eec061acaca198eb15b5c78738263bdee4a2066f))
* add `timezone` input when creating Organizations ([eec061a](https://github.com/tremendous-rewards/tremendous-node/commit/eec061acaca198eb15b5c78738263bdee4a2066f))
* add `timezone` to create Report request ([eec061a](https://github.com/tremendous-rewards/tremendous-node/commit/eec061acaca198eb15b5c78738263bdee4a2066f))


### Bug Fixes

* remove create API key endpoint ([cb688df](https://github.com/tremendous-rewards/tremendous-node/commit/cb688dfd13eaed53bffd84d27d4dd97752f5b298))

## [5.0.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.17.0...tremendous-v5.0.0) (2026-10-26)


### ⚠ BREAKING CHANGES

* drop support for Node.js 20 ([#384](https://github.com/tremendous-rewards/tremendous-node/issues/384))

### Features

* add `payment_id` field to balance transactions ([45081f6](https://github.com/tremendous-rewards/tremendous-node/commit/45081f6d1288577dfb9b123685e6755698fa086e))
* drop support for Node.js 20 ([#384](https://github.com/tremendous-rewards/tremendous-node/issues/384)) ([220f03b](https://github.com/tremendous-rewards/tremendous-node/commit/220f03be7fdf9b73eeec91ee398408388de9aede))


### Bug Fixes

* make funding source failure detail fields nullable ([45081f6](https://github.com/tremendous-rewards/tremendous-node/commit/45081f6d1288577dfb9b123685e6755698fa086e))
* remove `HRK` currency code ([45081f6](https://github.com/tremendous-rewards/tremendous-node/commit/45081f6d1288577dfb9b123685e6755698fa086e))

## [4.17.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.16.0...tremendous-v4.17.0) (2026-10-02)


### Features

* add `CAD` to currency enums for invoices and ([36983f9](https://github.com/tremendous-rewards/tremendous-node/commit/36983f96c92ee0e916c688800be4e8b91073ac23))

## [4.16.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.15.0...tremendous-v4.16.0) (2026-07-31)


### Features

* add `currency_code` to connected org creation ([de915a1](https://github.com/tremendous-rewards/tremendous-node/commit/de915a1f10902f011a5a84bc8d0bc509eedda6b8))
* add `INVOICE` and `INVOICE_THEN_BALANCE` as ([26cceb1](https://github.com/tremendous-rewards/tremendous-node/commit/26cceb1e87b25c3298368b03a94c47325d1d71cb))
* support `INVOICE` keyword in funding source ([26cceb1](https://github.com/tremendous-rewards/tremendous-node/commit/26cceb1e87b25c3298368b03a94c47325d1d71cb))

## [4.15.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.14.0...tremendous-v4.15.0) (2026-07-23)


### Features

* add `permission` request body to create API key ([f9f34aa](https://github.com/tremendous-rewards/tremendous-node/commit/f9f34aad61d95cfb2f3e14e5cae9342415ae842b))
* add `read_write`, `read_only` enum for API keys ([f9f34aa](https://github.com/tremendous-rewards/tremendous-node/commit/f9f34aad61d95cfb2f3e14e5cae9342415ae842b))
* add `state` field to connected org member sessions ([6d6bf56](https://github.com/tremendous-rewards/tremendous-node/commit/6d6bf563b44a800356bf334c9e789934d1e824f5))
* add delete member endpoint (`DELETE /members/{id}`) ([6d6bf56](https://github.com/tremendous-rewards/tremendous-node/commit/6d6bf563b44a800356bf334c9e789934d1e824f5))
* add update member endpoint (`PATCH /members/{id}`) ([6d6bf56](https://github.com/tremendous-rewards/tremendous-node/commit/6d6bf563b44a800356bf334c9e789934d1e824f5))

## [4.14.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.13.0...tremendous-v4.14.0) (2026-07-03)


### Features

* rename `kyb` to `kyb_prefill` in connected org create ([8d71686](https://github.com/tremendous-rewards/tremendous-node/commit/8d716864eebb712ad0516743fef9017bfbe51152))


### Bug Fixes

* remove `prefilled_kyb_details` from connected org responses ([8d71686](https://github.com/tremendous-rewards/tremendous-node/commit/8d716864eebb712ad0516743fef9017bfbe51152))

## [4.13.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.12.0...tremendous-v4.13.0) (2026-06-09)


### Features

* add `Apple Private Relay` fraud review reason ([d15d5ae](https://github.com/tremendous-rewards/tremendous-node/commit/d15d5aedfb4e107978cea0c45708493b9f023af0))
* add `prefilled_kyb_details` to connected org response ([d15d5ae](https://github.com/tremendous-rewards/tremendous-node/commit/d15d5aedfb4e107978cea0c45708493b9f023af0))
* add `skip_apple_private_relay` to VPN fraud rule ([d15d5ae](https://github.com/tremendous-rewards/tremendous-node/commit/d15d5aedfb4e107978cea0c45708493b9f023af0))
* add `wallet` product category ([d15d5ae](https://github.com/tremendous-rewards/tremendous-node/commit/d15d5aedfb4e107978cea0c45708493b9f023af0))
* add optional `kyb` prefill to connected orgs ([d15d5ae](https://github.com/tremendous-rewards/tremendous-node/commit/d15d5aedfb4e107978cea0c45708493b9f023af0))

## [4.12.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.11.0...tremendous-v4.12.0) (2026-05-12)


### Features

* add `auto_add_product_rule` to Campaign ([318330b](https://github.com/tremendous-rewards/tremendous-node/commit/318330ba7f48b6d5b5edeef2126549a8b906afa7))

## [4.11.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.10.0...tremendous-v4.11.0) (2026-05-01)


### Features

* add fraud reason `Allowed country` ([8c4a589](https://github.com/tremendous-rewards/tremendous-node/commit/8c4a5893d803168b74de3e7a7f370f372f10c785))
* add fraud reason `Device on a Tremendous fraud list` ([8c4a589](https://github.com/tremendous-rewards/tremendous-node/commit/8c4a5893d803168b74de3e7a7f370f372f10c785))


### Bug Fixes

* make campaign webpage style `message` nullable ([8c4a589](https://github.com/tremendous-rewards/tremendous-node/commit/8c4a5893d803168b74de3e7a7f370f372f10c785))

## [4.10.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.9.0...tremendous-v4.10.0) (2026-04-22)


### Features

* add `external_name`, `external_email`, `role` to connected org ([c77d3ec](https://github.com/tremendous-rewards/tremendous-node/commit/c77d3ecb8def39ed4a6b7cb04fbaecbfa32d18ac))

## [4.9.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.8.0...tremendous-v4.9.0) (2026-04-22)


### Features

* add `currency_code` to balance transactions ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to order payment details ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to payment refund details ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to organizations ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to create organization request ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to funding source meta ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to topups ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `currency_code` to fraud review related rewards ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `fee_charged_to` enum to campaigns ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `available_amount`, `pending_amount`, `credit_limit_amount` to funding source meta ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `instant_credit_amount`, `settled_amount`, `expected_settlement_at` to topups ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
* add `partially_credited` topup status ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))


### Bug Fixes

* make recipient `name` field nullable ([cd04278](https://github.com/tremendous-rewards/tremendous-node/commit/cd0427864062399b49efb808fdd18a798ac35171))
## [4.8.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.7.0...tremendous-v4.8.0) (2026-04-17)


### Features

* add `currency_code` field to invoices ([a8cc7b6](https://github.com/tremendous-rewards/tremendous-node/commit/a8cc7b6de752f0d6bc10af1ac5d2140501647de2))


### Bug Fixes

* deprecate `currency` field on invoices ([a8cc7b6](https://github.com/tremendous-rewards/tremendous-node/commit/a8cc7b6de752f0d6bc10af1ac5d2140501647de2))

## [4.7.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.6.0...tremendous-v4.7.0) (2026-04-16)


### Features

* add `currency_code` field to create invoice ([0e8103d](https://github.com/tremendous-rewards/tremendous-node/commit/0e8103d0d89a911c8788821b08e5e378365335d9))


### Bug Fixes

* deprecate `currency` in favor of `currency_code` ([0e8103d](https://github.com/tremendous-rewards/tremendous-node/commit/0e8103d0d89a911c8788821b08e5e378365335d9))

## [4.6.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.5.1...tremendous-v4.6.0) (2026-04-15)


### Features

* add delete connected organization endpoint ([02caf0a](https://github.com/tremendous-rewards/tremendous-node/commit/02caf0a16ea4eccbfe8b9e095cd5698538e5e866))
* add delete connected organization member endpoint ([02caf0a](https://github.com/tremendous-rewards/tremendous-node/commit/02caf0a16ea4eccbfe8b9e095cd5698538e5e866))

## [4.5.1](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.5.0...tremendous-v4.5.1) (2026-04-14)


### Bug Fixes

* remove obsolete currency codes `EEK`, `LTL`, `LVL`, `ZMK` ([b22a19c](https://github.com/tremendous-rewards/tremendous-node/commit/b22a19cf4860a24e094760ad55c2697c66b8918e))
* replace obsolete `BYR` currency code with `BYN` ([b22a19c](https://github.com/tremendous-rewards/tremendous-node/commit/b22a19cf4860a24e094760ad55c2697c66b8918e))

## [4.5.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.4.0...tremendous-v4.5.0) (2026-03-20)


### Features

* add `international_bank` to product category enum ([1c2ca3b](https://github.com/tremendous-rewards/tremendous-node/commit/1c2ca3b0b3ef419ba620c1da292414470f95d42f))
* add `PENDING SETTLEMENT` to order status enum ([1c2ca3b](https://github.com/tremendous-rewards/tremendous-node/commit/1c2ca3b0b3ef419ba620c1da292414470f95d42f))

## [4.4.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.3.0...tremendous-v4.4.0) (2026-02-27)


### Features

* rename order `status` enum `CART` to `OPEN` ([6ef954e](https://github.com/tremendous-rewards/tremendous-node/commit/6ef954e7da4dd4b45a97cf6284f337d0b31239b9))

## [4.3.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.2.0...tremendous-v4.3.0) (2026-02-25)


### Features

* add nullable `expires_at` field to Reward responses across all ([f014160](https://github.com/tremendous-rewards/tremendous-node/commit/f0141607110c875597ddc58a2a28cfe6cbdee4cb))


### Bug Fixes

* Remove `BGN` currency code reference ([f014160](https://github.com/tremendous-rewards/tremendous-node/commit/f0141607110c875597ddc58a2a28cfe6cbdee4cb))


## [4.2.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.1.0...tremendous-v4.2.0) (2026-02-07)


### Features

* add create field endpoint (POST /fields) ([0817971](https://github.com/tremendous-rewards/tremendous-node/commit/0817971273bed122ef728906556c429b3d708dee))
* regenerate SDK ([#250](https://github.com/tremendous-rewards/tremendous-node/issues/250)) ([0817971](https://github.com/tremendous-rewards/tremendous-node/commit/0817971273bed122ef728906556c429b3d708dee))


### Bug Fixes

* type field data as structured object instead of untyped record ([0817971](https://github.com/tremendous-rewards/tremendous-node/commit/0817971273bed122ef728906556c429b3d708dee))

## [4.1.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v4.0.0...tremendous-v4.1.0) (2026-01-28)


### Features

* add currency support to invoices (USD, EUR, GBP) ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))
* add new Topups API (create, get, list) ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))
* allow BALANCE keyword in get_funding_source ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))
* expand fraud review schema with additional fields ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))
* regenerate SDK ([#244](https://github.com/tremendous-rewards/tremendous-node/issues/244)) ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))


### Bug Fixes

* make funding source meta fields nullable ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))
* update redemption method enum values ([74af7fa](https://github.com/tremendous-rewards/tremendous-node/commit/74af7fa96c32d6ca7d93481e42acf284654b4ad3))

## [4.0.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.11.0...tremendous-v4.0.0) (2025-10-21)


### ⚠ BREAKING CHANGES

* require Node 20+ ([#218](https://github.com/tremendous-rewards/tremendous-node/issues/218))

### Features

* add `subcategory` enum to Products ([524c992](https://github.com/tremendous-rewards/tremendous-node/commit/524c9929c8903551b6137a5ae218087b2a321f6e))
* regenerate SDK ([#219](https://github.com/tremendous-rewards/tremendous-node/issues/219)) ([524c992](https://github.com/tremendous-rewards/tremendous-node/commit/524c9929c8903551b6137a5ae218087b2a321f6e))
* remove `pending_confirmation` status from Funding Sources ([524c992](https://github.com/tremendous-rewards/tremendous-node/commit/524c9929c8903551b6137a5ae218087b2a321f6e)), closes [#207](https://github.com/tremendous-rewards/tremendous-node/issues/207)


### Miscellaneous Chores

* require Node 20+ ([#218](https://github.com/tremendous-rewards/tremendous-node/issues/218)) ([39cac0f](https://github.com/tremendous-rewards/tremendous-node/commit/39cac0f379bd555aac07deb624b384000030b6af))

## [3.11.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.10.0...tremendous-v3.11.0) (2025-08-11)


### Features

* add Cash App as product category ([410c035](https://github.com/tremendous-rewards/tremendous-node/commit/410c0359cb3de7ae5d9952b4fbb697a24c97c5a8))
* make funding source's address fields nullable ([410c035](https://github.com/tremendous-rewards/tremendous-node/commit/410c0359cb3de7ae5d9952b4fbb697a24c97c5a8))
* regenerate SDK ([#200](https://github.com/tremendous-rewards/tremendous-node/issues/200)) ([410c035](https://github.com/tremendous-rewards/tremendous-node/commit/410c0359cb3de7ae5d9952b4fbb697a24c97c5a8))

## [3.10.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.9.0...tremendous-v3.10.0) (2025-07-28)


### Features

* add credit_limit_cents to funding source for commercial invoicing ([0b441ef](https://github.com/tremendous-rewards/tremendous-node/commit/0b441efbd075451874fe55e61e686a59d4165b7e))
* include invoice data in funding sources schema ([0b441ef](https://github.com/tremendous-rewards/tremendous-node/commit/0b441efbd075451874fe55e61e686a59d4165b7e))
* regenerate SDK ([#194](https://github.com/tremendous-rewards/tremendous-node/issues/194)) ([0b441ef](https://github.com/tremendous-rewards/tremendous-node/commit/0b441efbd075451874fe55e61e686a59d4165b7e))
* update limit param in List rewards ([0b441ef](https://github.com/tremendous-rewards/tremendous-node/commit/0b441efbd075451874fe55e61e686a59d4165b7e)), closes [#181](https://github.com/tremendous-rewards/tremendous-node/issues/181)


### Bug Fixes

* update amount_money to amount in topup api ([0b441ef](https://github.com/tremendous-rewards/tremendous-node/commit/0b441efbd075451874fe55e61e686a59d4165b7e))

## [3.9.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.8.0...tremendous-v3.9.0) (2025-06-09)


### Features

* add more fields to the Funding Source resource ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))
* add support for the Cancel Reward endpoint ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))
* add support for the Connected Organization and Connected ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))
* regen SDK code ([#179](https://github.com/tremendous-rewards/tremendous-node/issues/179)) ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))
* update fields regarding disclosures on the Products resource ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))


### Bug Fixes

* expect `200` instead of `201` when creating a Report or a Campaign ([1a316f7](https://github.com/tremendous-rewards/tremendous-node/commit/1a316f78b1bb7eb9b4165c43ea4114c8bb862beb))

## [3.8.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.7.0...tremendous-v3.8.0) (2024-12-03)


### Features

* add `DeliveryMetadata` to `POST /orders` ([#126](https://github.com/tremendous-rewards/tremendous-node/issues/126)) ([850e653](https://github.com/tremendous-rewards/tremendous-node/commit/850e6535678f6e00dda17acb07d2f47fe2c637c3)), closes [#120](https://github.com/tremendous-rewards/tremendous-node/issues/120)


### Bug Fixes

* add missing `FraudReviewReason` value ([850e653](https://github.com/tremendous-rewards/tremendous-node/commit/850e6535678f6e00dda17acb07d2f47fe2c637c3))
* fix typos ([850e653](https://github.com/tremendous-rewards/tremendous-node/commit/850e6535678f6e00dda17acb07d2f47fe2c637c3))

## [3.7.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.6.0...tremendous-v3.7.0) (2024-11-08)


### Features

* add `discount` to `Order` payment details ([c74239d](https://github.com/tremendous-rewards/tremendous-node/commit/c74239df35ddedaae0277766dcd818f960b1429a))
* add `risk` property to fraud reviews ([c74239d](https://github.com/tremendous-rewards/tremendous-node/commit/c74239df35ddedaae0277766dcd818f960b1429a))
* include `order` property when possible on balance transactions endpoint ([#114](https://github.com/tremendous-rewards/tremendous-node/issues/114)) ([c74239d](https://github.com/tremendous-rewards/tremendous-node/commit/c74239df35ddedaae0277766dcd818f960b1429a))


### Bug Fixes

* fix `POST /orders` "created" response schema ([#117](https://github.com/tremendous-rewards/tremendous-node/issues/117)) ([4cade2d](https://github.com/tremendous-rewards/tremendous-node/commit/4cade2dd9880ea902e21398210f9bcede6ba8092))

## [3.6.0](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.5.1...tremendous-v3.6.0) (2024-11-04)


### Features

* add /reports endpoints ([#112](https://github.com/tremendous-rewards/tremendous-node/issues/112)) ([eb7e536](https://github.com/tremendous-rewards/tremendous-node/commit/eb7e5360e3cfaede2a18725454fa7a3b032c9d4c))
* add support for updated_phone and updated_email on POST /api/v2/reward/:id/resend ([eb7e536](https://github.com/tremendous-rewards/tremendous-node/commit/eb7e5360e3cfaede2a18725454fa7a3b032c9d4c))

## [3.5.1](https://github.com/tremendous-rewards/tremendous-node/compare/tremendous-v3.5.0...tremendous-v3.5.1) (2024-09-26)


### Bug Fixes

* regenerate internal classes after spec cleanup ([#100](https://github.com/tremendous-rewards/tremendous-node/issues/100)) ([5ee0221](https://github.com/tremendous-rewards/tremendous-node/commit/5ee0221a6cb4ce33cd3f7d944cec49752984acc9))

## Changelog
