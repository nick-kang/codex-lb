## 1. Implementation

- [x] 1.1 Add `originator` and `parent_turn_id` to the accepted account-neutral client metadata fields.

## 2. Regression coverage

- [x] 2.1 Unit: a Codex Desktop envelope is accepted unchanged; blank, non-string and unknown fields are refused.
- [x] 2.2 Integration: a verified full resend with Codex Desktop metadata moves from a
  rate-limited owner to a healthy account on `/v1/responses` and
  `/backend-api/codex/responses`. Fails without the change.
