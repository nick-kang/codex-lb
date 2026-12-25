## 1. Implementation

- [x] 1.1 Include `rate_limited` and `quota_exceeded` accounts when grouping accounts for the catalog refresh.

## 2. Regression coverage

- [x] 2.1 Unit: only `active`, `rate_limited` and `quota_exceeded` accounts are grouped.
- [x] 2.2 Unit: after a refresh, selecting a quota-limited owner does not report
  `continuity_owner_policy_conflict` and selects no account. Fails without the change.
