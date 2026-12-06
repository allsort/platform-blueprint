# Decision 0004 Preserve data rollback safety

## Status

Accepted as a reference pattern.

## Context

Moving an application image back does not reverse migrations, data already
written by the failed release, secret rotations, or calls made to external
systems. Calling that operation a complete rollback can leave an older binary
running against an incompatible schema or incorrect durable state.

## Decision

Use expand-and-contract migrations and keep the previous application release
compatible for the declared rollback window. Applied migrations are immutable.
Automated checks prevent new destructive operations by default and require a
reviewed, documented exception when one is unavoidable.

Before recovery, classify changes since the known-good release:

- additive and backward-compatible changes may permit image rollback;
- recoverable destructive or incorrect changes usually require a forward fix;
- irreversible or uncertain data changes require an owned restore decision
  using a verified recovery point and an understood data-loss window.

## Consequences

- Schema removal takes more than one release.
- Release evidence must identify migrations and durable side effects.
- Backup freshness is checked before a rollback that could become a restore.
- Restore drills and migration checks are part of delivery safety, not separate
  documentation exercises.
