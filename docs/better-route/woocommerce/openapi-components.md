---
title: OpenAPI Components
---

The WooCommerce layer ships pre-built OpenAPI 3.1.0 component schemas that can be merged into your exported document.

## Minimal example

```php
$exporter = \BetterRoute\BetterRoute::openApiExporter();
$contracts = $router->contracts();

$document = $exporter->export($contracts, [
    'title'      => 'My Store API',
    'version'    => '1.0.0',
    'components' => \BetterRoute\BetterRoute::wooOpenApiComponents(),
    'strictSchemas' => true,
]);
```

## Schemas provided

`BetterRoute::wooOpenApiComponents()` returns a `components` array containing:

**Shared**
- `MetaDataEntry` — `{id?, key, value}`

**Orders**
- `WooOrderAddress` — billing/shipping address fields
- `WooOrderLineItemInput` — line item write payload
- `WooOrderLineItem` — line item response. In 2.2 its `meta_data` entries accept either the display shape (`key`, `label`, formatted HTML `value`) or the legacy raw shape. Both modes and `none` allow an empty array.
- `WooOrderInput` — order create/update payload
- `WooOrder` — full order response
- `WooOrderResponse` — `{data: WooOrder}`
- `WooOrderListResponse` — `{data: WooOrder[], meta: {page, perPage, total}}`

**Products**
- `WooProductInput` — product create/update payload
- `WooProduct` — full product response
- `WooProductResponse` / `WooProductListResponse`

**Customers**
- `WooCustomerAddress` — billing/shipping address fields
- `WooCustomerInput` — shared customer creation properties
- `WooCustomerUpdateInput` — update properties without username; non-empty payload
- `WooCustomerCreateInput` *(v1.1.0)* — `WooCustomerInput` with `email` required (used by the create route)
- `WooCustomer` — full customer response
- `WooCustomerResponse` / `WooCustomerListResponse`

**Coupons**
- `WooCouponInput` — coupon update payload
- `WooCouponCreateInput` *(v1.1.0)* — `WooCouponInput` with `code` required (used by the create route)
- `WooCoupon` — full coupon response
- `WooCouponResponse` / `WooCouponListResponse`

**Common**
- `DeleteResponse` — `{data: {id, deleted}}`
- `MetaDataInput` — entry-list, key/value-map or null input; native/security key restrictions still apply at runtime
- Twenty-four Analytics Result/Response components, accessed through `WooAnalyticsOpenApi::meta(report)`; see [Analytics](analytics)

In 1.1.2 projected DTO properties remain optional, even when response envelopes are
required. Customer detail and mutation responses include filtered public metadata by default. Customer lists and coupon lists/details omit metadata by default. Coupon input accepts native date clearing,
registered custom discount types and supported coercions. Generic metadata values use a
boolean true schema. ErrorResponse covers native WordPress and Better Route error shapes.

**Since 1.0.0:** monetary fields in these schemas are typed `string` (order `total` / `total_tax`, coupon `amount` / `minimum_amount` / `maximum_amount`, customer `total_spent`; line-item `total` / `subtotal` were already strings), matching how the API serializes money to avoid float drift.

**Since 1.1.0:** the schemas match runtime validation exactly — `WooOrderAddress` / `WooCustomerAddress` declare `additionalProperties: false` (unknown address keys are rejected at runtime), `WooOrderLineItemInput` marks `product_id` as required, and `WooProductInput` no longer lists the read-only `price` field. When the registrar's idempotency option is enabled, create/update operations automatically document the `Idempotency-Key` header parameter (marked required when `requireKey` is true).

## Security schemes

The `OpenApiExporter` supports declaring security schemes in the exported document:

```php
$document = $exporter->export($contracts, [
    'title'   => 'My Store API',
    'version' => '1.0.0',
    'components' => \BetterRoute\BetterRoute::wooOpenApiComponents(),
    'strictSchemas' => true,
    'securitySchemes' => [
        'bearerAuth' => [
            'type'         => 'http',
            'scheme'       => 'bearer',
            'bearerFormat' => 'JWT',
        ],
        'basicAuth' => [
            'type'   => 'http',
            'scheme' => 'basic',
        ],
        'apiKey' => [
            'type' => 'apiKey',
            'in'   => 'header',
            'name' => 'X-API-Key',
        ],
    ],
    'globalSecurity' => [
        ['bearerAuth' => []],
    ],
]);
```

Supported scheme types: Bearer (JWT), Basic, API Key, OAuth2, Cookie.

Per-route security can be set in route metadata via the `security` key, which overrides `globalSecurity` for that operation.

## Validation checklist

- Every `$ref` in the document resolves to a schema in `components`
- Custom components merged via `BetterRoute::wooOpenApiComponents()` do not collide with your own schema names
- Security scheme names used in route `security` metadata match keys in `securitySchemes`

## Quantity schemas (1.1.1)

`WooOrderLineItemInput.quantity` is `number` with `exclusiveMinimum: 0`; response line quantities are `number`. Product input/output `stock_quantity` permits `number` or `null`, including negative stock. Runtime additionally requires Woo's stock normalizer to preserve a requested value. Regenerate typed clients if they previously assumed integers.
