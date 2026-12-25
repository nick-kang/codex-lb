## ADDED Requirements

### Requirement: Codex Desktop client metadata does not block account-neutral replay

The account-neutral replay check MUST accept nonblank string values for `client_metadata.originator` and `client_metadata.parent_turn_id`. It MUST continue to reject unrecognized client metadata fields and non-string or blank values. Accepting these fields MUST NOT relax any other replay check.

#### Scenario: A portable Codex Desktop conversation loses its owner

- **GIVEN** a verified full resend with portable history carries `originator` and `parent_turn_id`
- **WHEN** its owner is unavailable because of a quota limit
- **THEN** a permitted replacement account receives the full history once

#### Scenario: Unrecognized metadata stays fail-closed

- **GIVEN** a full resend carries an unrecognized `client_metadata` field
- **WHEN** its owner is unavailable
- **THEN** the request is not dispatched to another account
