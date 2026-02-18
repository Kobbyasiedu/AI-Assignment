# Bug Explanation

## What was the bug?

In `HttpClient.request()`, the condition that decides whether to call `refreshOAuth2()` was:

```ts
if (!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired))
```

This fails when `oauth2Token` is a **plain object** (`Record<string, unknown>`). A plain object is truthy, so `!this.oauth2Token` is `false`. It is also not an `instanceof OAuth2Token`, so the second branch is also `false`. The refresh is never triggered, and the subsequent `instanceof` guard means no `Authorization` header is ever set — the request goes out unauthenticated.

## Why did it happen?

The type `TokenState` intentionally allows three states: a valid `OAuth2Token`, `null`, and a plain object (representing a partially-hydrated or deserialized token). The original condition only handled the `null` and `OAuth2Token` cases, silently ignoring the plain-object case.

## Why does the fix solve it?

The fix simplifies the condition to:

```ts
if (!(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired)
```

Now **any** state that is not a live `OAuth2Token` instance (including `null` and plain objects) triggers a refresh. This correctly covers all three states without touching any other logic.

## Edge case not covered

The tests don't cover **concurrent requests**: if two `request()` calls fire simultaneously while the token is stale, `refreshOAuth2()` will be called twice, potentially causing a race condition where the second call overwrites a token that was just written by the first. A real-world fix would require a refresh-in-progress lock or promise deduplication.
