---
title: Entry Points
---

## BetterRoute facade

### `BetterRoute::router(string $vendor, string $version): Router`

Usage:

```php
use BetterRoute\BetterRoute;

$router = BetterRoute::router('better-route', 'v1');
```

### `BetterRoute::openApiExporter(): OpenApiExporter`

Usage:

```php
$exporter = BetterRoute::openApiExporter();
$document = $exporter->export($contracts, ['version' => 'v1.1.0']);
```

### `BetterRoute::wooRouteRegistrar(): WooRouteRegistrar`

Usage:

```php
add_action('rest_api_init', static function (): void {
    BetterRoute::wooRouteRegistrar()->register('myapp/v1');
});
```

### `BetterRoute::wooAnalyticsService(): WooAnalyticsService`

Creates the service used by [opt-in Analytics report routes](../woocommerce/analytics).

### `BetterRoute::wooOpenApiComponents(): array`

Returns pre-built OpenAPI component schemas for all WooCommerce resources.

```php
$components = BetterRoute::wooOpenApiComponents();
```

## WooCommerce HPOS compatibility *(v1.0.0)*

### `HposGuard::declareCompatibility(string $pluginFile): void`

A host plugin that embeds the WooCommerce order routes must declare `custom_order_tables` (HPOS) compatibility on `before_woocommerce_init`. Call this from the host plugin's main file — the library cannot declare on the host's behalf:

```php
use BetterRoute\Integration\Woo\HposGuard;

HposGuard::declareCompatibility(__FILE__);
```

## Version marker

Run `composer show better-route/better-route` to identify the installed release. The legacy `BetterRoute\Support\Version::VERSION` constant in 2.2.0 still reports `1.1.1`.
