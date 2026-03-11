# Explanation

## What was the bug?

In `app/http_client.py`, the `request()` method failed to refresh the
OAuth2 token when `oauth2_token` was set to a plain `dict` instead of
an `OAuth2Token` instance. The Authorization header was never added to
the request in that case.

## Why did it happen?

The refresh condition was:
```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
```

A non-empty dict is truthy, so `not self.oauth2_token` evaluated to
`False`. The second clause also evaluated to `False` because a dict is
not an `OAuth2Token` instance. The refresh was never triggered.

Subsequently, the header-setting block also checked
`isinstance(self.oauth2_token, OAuth2Token)` — again `False` for a
dict — so no Authorization header was set at all.

## Why does the fix solve it?

Adding `isinstance(self.oauth2_token, dict)` as an explicit condition
forces a refresh whenever the token is a raw dict, regardless of its
contents. After refresh, `oauth2_token` is always a proper
`OAuth2Token` instance, and the header is set correctly.

## One edge case the tests still don't cover

A dict token where `expires_at` is still in the future — a "valid
looking" dict. The current fix refreshes all dict tokens unconditionally,
which is correct, but a test confirming that even a non-expired dict
triggers a refresh would make that intent explicit.