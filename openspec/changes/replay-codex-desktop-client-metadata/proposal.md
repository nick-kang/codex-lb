## Why

Codex Desktop sends `originator` in `client_metadata` on every request, and `parent_turn_id` on
subagent turns. The account-neutral replay check accepts a closed set of metadata fields that
contains neither, so it refuses every Codex Desktop conversation as `account_scoped_input`. When
the owning account runs out of quota, a portable conversation stays stuck even though a healthy
account is available.

## What Changes

- Accept `originator` and `parent_turn_id` as account-neutral client metadata. The first names the
  client application. The second is a client-generated turn ID, like the already accepted
  `turn_id` and `root_turn_id`.
- The field set stays closed, and values must still be nonblank strings.
- History that depends on its owner, such as encrypted agent messages, is still refused.

## Impact

- Affected spec: `responses-api-compat`
- Affected code: `app/modules/proxy/replay_safety.py`
