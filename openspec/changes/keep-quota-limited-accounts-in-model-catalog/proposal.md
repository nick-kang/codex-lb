## Why

The model catalog refresh only includes `active` accounts. When the only account of a plan
becomes `rate_limited`, the next refresh removes that plan from every model. Continuity-owner
checks filter by plan, so a conversation owned by that account fails with 503
`continuity_owner_policy_conflict`, "Required continuity owner is outside the eligible account
policy". The routing policy is not involved: the owner is only waiting for a quota reset.

Observed with one Plus and one Pro account: the refresh went from two plans to one within five
minutes of the Plus account reaching its five-hour limit, and errors changed from 502
`previous_response_owner_unavailable` to the 503 at the same time.

## What Changes

- The refresh fetches and retains catalogs for `rate_limited` and `quota_exceeded` accounts as
  well as `active` ones. Quota exhaustion pauses inference; it does not change entitlement.
- Paused, deactivated and reauthentication-required accounts stay excluded.
- Selection still refuses to dispatch to an account without quota.

## Impact

- Affected spec: `model-catalog-compat`
- Affected code: `app/core/openai/model_refresh_scheduler.py`
- One catalog request per refresh for each quota-limited account.
- Models offered only by a quota-limited plan stay listed until its quota resets.
