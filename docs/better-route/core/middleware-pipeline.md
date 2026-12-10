---
title: Middleware Pipeline
---

Pipeline execution is deterministic and test-backed.

## Order guarantee

Execution order is:

1. global middleware
2. group middleware
3. route middleware
4. handler

Global and group middleware are captured when each route is declared. Add them before the route definitions they should protect.

## Accepted middleware forms

- class implementing `BetterRoute\Middleware\MiddlewareInterface`
- callable `(RequestContext $context, callable $next): mixed`
- class-string resolvable via `middlewareFactory` or zero-arg constructor

## Short-circuit behavior

A middleware may return early and skip downstream calls. This is used for:

- auth rejection
- cached response replay
- rate-limit rejection

## Factory-based resolution example

```php
$router->middlewareFactory(function (string $class) use ($verifier): mixed {
    if ($class === JwtAuthMiddleware::class) {
        return new JwtAuthMiddleware($verifier, ['content:read'], new WpClaimsUserMapper());
    }

    return null;
});
```

## Common mistakes

- Returning non-callable from factory
- Not handling constructor dependencies for class-string middleware
- Mutating context without returning `$next($newContext)`

## Validation checklist

- middleware with ctor args is resolved by factory
- short-circuit does not execute handler
- thrown exceptions are normalized to error envelope

## Identity-aware default keys (v0.3.0, reworked in v1.1.0)

`CachingMiddleware`, `IdempotencyMiddleware`, `AtomicIdempotencyMiddleware`, and `RateLimitMiddleware` derive default keys from the request identity.

*(v1.1.0)* Identity resolution is centralized in `BetterRoute\Support\RequestIdentity` and the resolution order is:

1. `auth.userId > 0` → provider-scoped user identity
2. `auth.subject` (non-empty) → provider-scoped subject identity
3. `userId` attribute (positive int)
4. **native WordPress user** — `get_current_user_id()`, so a logged-in user is scoped correctly even when no auth middleware is attached to the route
5. `hmac.keyId` — HMAC callers are scoped per key id
6. otherwise → `"guest"` (`RateLimitMiddleware` falls back to the resolved client IP before giving up)

Resolved identities are emitted as `identity:<sha256 of canonical JSON>` hashes rather than raw `provider:user:id` strings, so identity material does not appear verbatim in cache/transient keys.

Pass an explicit `keyResolver` to keep custom keys.

## Namespace and URL isolation (1.1.1)

`CachingMiddleware` and both idempotency middleware now scope default keys to router namespace, registered template, concrete request route and separately captured URL parameters. Idempotency fingerprints use this scope too. Query/body fields that shadow a path ID cannot collapse two URL targets into one record. Identity and request parameters remain part of the respective defaults.

`RequestContext::routePath` stays the template; `attributes['routeNamespace']` carries the router namespace. Keep authentication before cache/replay lookup. Rate-limit buckets, optimistic-lock scope and single-use token semantics are unchanged.

Old response-cache entries become cold; default idempotency records require the [coordinated migration](../getting-started/migration#coordinate-idempotent-writers), including rollback. Custom resolvers own equivalent isolation.
