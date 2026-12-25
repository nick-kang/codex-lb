## ADDED Requirements

### Requirement: Quota-limited accounts keep their model catalog

The model catalog refresh MUST treat `rate_limited` and `quota_exceeded` accounts as members of the active account set for catalog fetching, retention, and plan indexing. Paused, deactivated, and reauthentication-required accounts MUST remain excluded. Catalog membership MUST NOT make an account without available quota selectable for inference.

#### Scenario: The only account of a plan exhausts its quota

- **GIVEN** the only Plus account is `rate_limited` or `quota_exceeded` and a Pro account is active
- **WHEN** the model catalog refreshes
- **THEN** models advertised by the Plus account remain mapped to the Plus plan
- **AND** a conversation owned by the Plus account does not fail with `continuity_owner_policy_conflict`
- **AND** the request is not dispatched to the Plus account

#### Scenario: An unusable account leaves the catalog

- **GIVEN** the only account of a plan is paused, deactivated, or requires reauthentication
- **WHEN** the model catalog refreshes
- **THEN** the refresh does not fetch or retain a catalog for that account
