# Explanation

## What was the bug?

`Client.request()` should ensure API calls have a valid OAuth2 access token. When `oauth2_token`
was a plain Python `dict` (for example, loaded from JSON) instead of an `OAuth2Token`, the client
did not refresh/replace it and therefore never set the `Authorization` header. API requests went
out unauthenticated.

## Why did it happen?

The refresh logic only handled two cases: token missing (`None`/empty) or token is an
`OAuth2Token` and expired. A non-empty dict is truthy, so the “missing” check didn’t fire, and
`isinstance(dict, OAuth2Token)` is false, so the “expired OAuth2Token” check didn’t fire either.
Right after that, the code only adds the auth header when the token is an `OAuth2Token`, so dict
tokens produced no header.

## Why does your fix actually solve it?

The fix refreshes when the token is missing **or not an `OAuth2Token`** **or** expired. That
means any wrong-type token (including a dict) now triggers `refresh_oauth2()`, which replaces it
with a valid `OAuth2Token`. Once refreshed, `as_header()` runs and the request consistently
includes `Authorization: Bearer <token>`.

## What’s one realistic case / edge case your tests still don’t cover?

A token object with an empty access token, e.g. `OAuth2Token(access_token="", expires_at=future)`.
It’s the correct type and not expired, so no refresh happens, but the header would become
`"Bearer "` (invalid). The current tests wouldn’t catch that.
