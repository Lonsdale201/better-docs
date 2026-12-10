---
title: WooCommerce Overview
---

The WooCommerce integration layer provides a full CRUD REST surface for Orders, Products, Customers, and Coupons on top of the `better-route` router.

Use the registrar for merchant CRUD, and register [Analytics reports](analytics) separately. For shopper-specific data, [extend the native Store API cart](../release-notes/v2.1.0#extend-the-shoppers-cart). A read callback supplies `extensions.<namespace>`. An optional update callback handles `POST /wc/store/v1/cart/extensions` with the shopper’s Store API nonce or Cart-Token.

## Minimal example

```php
add_action('rest_api_init', function () {
    $router = \BetterRoute\BetterRoute::wooRouteRegistrar()
        ->register('myplugin/v1');
});
```

This registers all four resource groups under `/wp-json/myplugin/v1/woo/`.

## What you get

- Orders, Products, Customers, Coupons: list / get / create / update / delete
- Strict query contracts with unknown-param rejection
- Sparse field selection via `?fields=id,name,status`
- Pagination with `page` / `per_page` and JSON `meta` (`page`, `perPage`, `total`); no `X-WP-Total` / `X-WP-TotalPages` headers
- Sortable lists with `?sort=-date_created` (prefix `-` for DESC)
- Optional HPOS guard on **order** routes: `503` if WooCommerce unavailable, `503` if HPOS required but disabled *(v1.0.0: was `409`; product / coupon / customer routes are not HPOS-gated)*
- Optional idempotency middleware on create/update endpoints (not generated DELETE routes) — *(v1.1.0)* atomic, lease-based, `wpdb`-backed by default (see [Configuration](configuration))
- OpenAPI component schemas via `BetterRoute::wooOpenApiComponents()`
- *(v0.3.0)* configurable `deleteMode` (`'force'` or `'trash'`) for orders / products / coupons
- *(v1.1.0)* strict write-payload validation before persistence — typed fields, unknown nested keys rejected with `400`
- *(v1.1.0)* order create/update runs inside a WooCommerce transaction (`wc_transaction_query`), covering database changes; emails/webhooks/external effects are not undone by rollback
- *(v1.1.0)* deterministic list pagination — every sort gets an `ID` tie-breaker, so rows with equal sort values cannot repeat or vanish across pages
- *(v1.1.0)* WordPress global REST parameters (`_fields`, `_locale`, `_embed`, `_envelope`, `_jsonp`) are accepted by the unknown-param check instead of returning `400`
- CustomerRolePolicy defaults to customer; 1.1.2 permits configured customer-like roles while excluding privileged users. Native mutation capabilities remain mandatory.
- Coupon management state/status filters and numeric usage/expiry sorts; customer detail and mutation responses include filtered public metadata by default. Customer lists and coupon lists/details omit it by default.
- *(v0.3.0)* protected meta keys (`_...`) hidden from output and rejected on write by default

## Architecture

Each resource has three layers:

1. **Service** (`WooOrderService`, `WooProductService`, etc.) — CRUD logic, field mapping
2. **QueryParser + Query DTO** — validates and normalizes list parameters
3. **WooRouteRegistrar** — wires services into the router with middleware

WooRouteRegistrar wires the CRUD groups. WooAnalyticsService is an opt-in separate surface;
register report-specific routes and helper contracts as described in [Analytics](analytics).

## Prerequisites

- Better Route 2.2 CI covers WooCommerce 10.9.4 on WordPress 6.9.4 and WooCommerce 11.3.1 on WordPress 7.2, with HPOS and legacy order storage.
- `better-route` installed via Composer

## Route map

| Resource   | List                | Get                    | Create              | Update                       | Delete                 |
|------------|---------------------|------------------------|---------------------|------------------------------|------------------------|
| Orders     | `GET /woo/orders`   | `GET /woo/orders/{id}` | `POST /woo/orders`  | `PUT\|PATCH /woo/orders/{id}` | `DELETE /woo/orders/{id}` |
| Products   | `GET /woo/products` | `GET /woo/products/{id}` | `POST /woo/products` | `PUT\|PATCH /woo/products/{id}` | `DELETE /woo/products/{id}` |
| Customers  | `GET /woo/customers`| `GET /woo/customers/{id}` | `POST /woo/customers` | `PUT\|PATCH /woo/customers/{id}` | `DELETE /woo/customers/{id}` |
| Coupons    | `GET /woo/coupons`  | `GET /woo/coupons/{id}` | `POST /woo/coupons` | `PUT\|PATCH /woo/coupons/{id}` | `DELETE /woo/coupons/{id}` |

The base path `/woo` is configurable via the `basePath` option.

## Validation checklist

- WooCommerce is active and functions like `wc_get_orders()` are available
- HPOS is enabled (if `requireHpos` is true)
- Unknown query parameters return `400`
- Unknown names in `?fields=` return `400 validation_failed` on lists and detail reads
