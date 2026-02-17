# Bug Fix Explanation

## What was the bug?

The `HttpClient.request()` method failed to refresh expired OAuth2 tokens when they were plain JavaScript objects (e.g., `{ accessToken: "stale", expiresAt: 0 }`). This caused API requests to proceed without valid authorization headers, resulting in `undefined` Authorization values.

## Why did it happen?

The token refresh logic only checked two conditions:

1. Whether the token was `null` or `undefined`
2. Whether the token was an `OAuth2Token` instance AND expired

Plain objects fell through both checks because they are truthy (not null) and fail the `instanceof OAuth2Token` check. Even when expired, plain object tokens were never refreshed.

## Why does your fix solve it?

The fix adds a third condition that specifically handles plain objects:

```typescript
!(this.oauth2Token instanceof OAuth2Token) &&
  typeof this.oauth2Token.expiresAt === "number" &&
  Math.floor(Date.now() / 1000) >= this.oauth2Token.expiresAt;
```

This checks if the token is NOT an OAuth2Token instance, has a numeric `expiresAt` property, and that property indicates expiration. Now all three token states (null, OAuth2Token instances, and plain objects) are properly handled.

## Edge case not covered

The tests don't cover the case where a plain object token has an `expiresAt` property that is NOT a number (e.g., `{ accessToken: "token", expiresAt: "invalid" }`). The current fix safely skips refresh for such malformed tokens, but there's no test verifying this defensive behavior.
