---
title: Configuration
---

`WooRouteRegistrar::register()` accepts an options array that controls every aspect of the WooCommerce layer.

Run the registrar examples inside the host’s `rest_api_init` callback.

## Minimal example

```php
$router = \BetterRoute\BetterRoute::wooRouteRegistrar()
    ->register('myplugin/v1');
```

## Full options

```php
$router = \BetterRoute\BetterRoute::wooRouteRegistrar()
    ->register('myplugin/v1', [
        'basePath'       => '/woo',
        'requireHpos'    => true,
        'defaultPerPage' => 20,
        'maxPerPage'     => 100,
        'deleteMode'     => 'force', // v0.3.0; 'force' (default) or 'trash'
        'permissions'    => [
            'orders.list' => 'manage_woocommerce',
            'orders.create' => 'manage_woocommerce',
            'customers.get' => 'manage_woocommerce',
        ],
        'actions' => [
            'orders'    => ['list', 'get', 'create', 'update', 'delete'],
            'products'  => ['list', 'get', 'create', 'update', 'delete'],
            'customers' => ['list', 'get'],
            'coupons'   => [], // v1.1.0: empty list disables the resource entirely
        ],
        'idempotency' => [
            'enabled'    => false,
            'requireKey' => false,
            'ttlSeconds' => 300,
            'store'      => null,
            'resources'  => [
                'orders'    => true,
                'products'  => true,
                'customers' => true,
                'coupons'   => true,
            ],
        ],
    ]);
```

## Option reference

**basePath** (string, default `'/woo'`)
URL prefix for all WooCommerce routes. Set to `/shop` to get `/wp-json/vendor/v1/shop/orders`.

**requireHpos** (bool, default `true`)
When true, the HPOS guard returns `503 hpos_required` if HPOS is not enabled. Set to `false` if you support legacy post-based orders.

**Since 1.0.0:** `requireHpos` gates only the **order** routes. Product, coupon, and customer routes are not moved by HPOS, so they only require WooCommerce to be available and never return `hpos_required`. The HPOS-unavailable status is now `503` (was `409`).

**defaultPerPage** (int, default `20`)
Default number of items returned by list endpoints when `per_page` is not specified.

**maxPerPage** (int, default `100`)
Upper cap for per_page. Values above it return 400; they are not clamped. Native WordPress
validation can return rest_invalid_param before Better Route's own validation runs.

**permissions** (array)
Keys use resource.action, for example orders.list or customers.update. Rules may be a
capability string, any-of capability list, boolean or callable. Missing rules default to
manage_woocommerce; invalid/empty rules deny. Native customer mutation capabilities apply too.

**customerRoles** (CustomerRolePolicy, 1.1.2)
Configures immutable customer-like role visibility and privileged-role exclusions across
list/detail/mutations. Requests only narrow it; see [Customers](customers).

Configure order line-item metadata on the [injected order service](orders#line-item-metadata). The service accepts `display`, `raw` or `none`.

**operationIdPrefix** (string, default empty, 1.1.2)
Prefixes generated OpenAPI operation IDs when combining multiple registrations. PUT IDs
end Update; PATCH IDs end Patch. Choose a distinct prefix for each registration.

**actions** (array)
Per-resource list of enabled actions. Within a configured resource, omit an action to disable its route. Omitting the resource itself enables all its default actions. Valid values: `list`, `get`, `create`, `update`, `delete`.

**Since 1.1.0:** an explicit empty list (`'coupons' => []`) disables the resource entirely — no coupon routes are registered. (Before 1.1.0 an empty list silently fell back to the full action set.) Unknown action names and non-array values are now rejected with an `InvalidArgumentException` at registration time instead of being silently ignored.

**idempotency** (array)
Controls the idempotency middleware on POST/PUT/PATCH routes. **Since 1.1.0** this is the [`AtomicIdempotencyMiddleware`](../write-safety/atomic-idempotency) (reservation-based, safe for side-effectful writes), and it is attached to **all four** resources' create/update routes — before 1.1.0 the `customers` / `coupons` toggles existed but no middleware was wired to those routes.

- `enabled`: master switch (default `false`)
- `requireKey`: if true, POST/PUT/PATCH without `Idempotency-Key` header returns `400` (default `false`)
- `ttlSeconds`: how long a reservation/response is kept (default `300`)
- `store`: an `AtomicIdempotencyStoreInterface` instance *(v1.1.0; was `IdempotencyStoreInterface`)*. See the default-store note below.
- `resources`: per-resource toggle — set to `false` to disable idempotency for a specific resource

**Default idempotency store *(v1.1.0)*:** when `store` is omitted and `$wpdb` is available, the registrar uses the lease-aware `WpdbAtomicIdempotencyStore` and installs/migrates its table via `installSchema()`. A versioned option (`better_route_atomic_idempotency_schema_version`) prevents repeated DDL/schema checks once install succeeded; a schema/install failure is reported as an error instead of silently degrading to a request-local store. `ArrayAtomicIdempotencyStore` (request-local, for tests/non-WP runtimes) is used only when no `$wpdb` exists. When idempotency is enabled, the write routes' OpenAPI meta automatically documents the `Idempotency-Key` header parameter (marked required when `requireKey` is true).

**deleteMode** (string, default `'force'`) *(v0.3.0)*
Applies to orders, products, and coupons. `'force'` permanently deletes the entity; `'trash'` moves it to the trash so it can be restored.

## v0.3.0 security defaults

- **Customer endpoints default to users with the `customer` role.** Lookups outside the configured customer-role policy return `404`.
- **Customer create/update/delete require WordPress user-management capabilities** (`create_users` / `edit_user` / `delete_user`) in addition to the configured `permissions` capability.
- **Protected meta keys (starting with `_`) are not returned and not writable** by default. The lower-level metadata helper’s `$allowProtected` argument is outside the registrar and HTTP options.

## Declaring HPOS compatibility (host plugin) *(v1.0.0)*

A library cannot declare HPOS (custom order tables) compatibility on behalf of the plugin that embeds it. Any plugin that exposes these order routes touches orders and must declare compatibility on `before_woocommerce_init`, or WooCommerce flags it incompatible and blocks HPOS enablement. Call the helper from your plugin's main file:

```php
\BetterRoute\Integration\Woo\HposGuard::declareCompatibility(__FILE__);
```

This registers a `before_woocommerce_init` callback that calls `FeaturesUtil::declare_compatibility('custom_order_tables', __FILE__, true)`. The runtime `requireHpos` guard does not remove this obligation.

## Read-only store example

```php
$router = \BetterRoute\BetterRoute::wooRouteRegistrar()
    ->register('myplugin/v1', [
        'actions' => [
            'orders'   => ['list', 'get'],
            'products' => ['list', 'get'],
            'customers' => [],
            'coupons' => [],
        ],
    ]);
```

This exposes only GET endpoints. No create/update/delete routes are registered.

## Common mistakes

- Omit `basePath` to use `/woo`. Supply a nonempty prefix to override it.
- Enabling `requireHpos` on a site without WooCommerce — the guard returns `503` before any handler runs
- Forgetting that `maxPerPage` must be >= `defaultPerPage`
