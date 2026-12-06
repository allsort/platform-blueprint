# Delivery and rollback

## Release contract

A release is a versioned artifact plus the information required to verify and
operate it. Rebuilding during deployment creates a second, unreviewed artifact
and breaks that contract.

```mermaid
flowchart LR
    Change[Reviewed change] --> Checks[Tests and policy checks]
    Checks --> Package[Immutable artifact]
    Package --> Candidate[Candidate environment]
    Candidate --> Verify[Candidate verification]
    Verify --> Cutover[Atomic cutover]
    Cutover --> Live[Live verification]
    Live -->|pass| Retain[Retain release]
    Live -->|fail| Rollback[Restore previous release]
```

## Gates

### Before packaging

- Unit, integration, and static checks appropriate to the service pass.
- Dependency and secret scans run in a context that cannot deploy.
- Workflow dependencies are pinned to immutable revisions.
- Generated artifacts are reproducible from the reviewed revision.
- Applied migrations are immutable, and an automated check rejects newly
  introduced destructive schema operations unless a reviewed exception names
  the reason and recovery plan.

### Before cutover

- Configuration is complete and contains no placeholder values.
- The candidate starts with its production runtime identity and filesystem
  restrictions.
- Health checks pass and expected routes return the correct status.
- Every migration remains backward compatible with the previous application
  release for the full rollback window.
- The operator knows whether recovery from each schema or data change is an
  image rollback, a forward fix, or a restore from a named recovery point.

### After cutover

- Verify the externally served release identifier and critical paths.
- Compare served static artifacts when byte-for-byte verification is feasible.
- Confirm monitoring sees the new release.
- Preserve the previous known-good release until verification completes.

## Rollback principles

Rollback is a first-class release operation, not an improvised response.

- Deploy and rollback share a concurrency control.
- Operators select a known release identifier rather than an arbitrary path.
- The rollback process validates the target before changing traffic.
- The previous release remains available for a bounded retention window.
- Data migrations preserve application rollback safety until the previous
  release leaves the retention window.
- An image rollback is never described as undoing schema changes, data writes,
  secret rotations, or external side effects. Those require an explicit
  forward-fix or restoration decision.

## Migration safety

Prefer expand and contract over a one-release replacement:

1. Add the new shape without removing the old one.
2. Backfill in a bounded, resumable operation.
3. Switch readers and writers only after compatibility is verified.
4. Remove the old shape after the rollback window closes and a usable recovery
   point has been confirmed.

Never edit a migration that may already have run. Correct it with a new
migration. A baseline or ratchet can make legacy destructive statements
visible while preventing the count from growing; when debt is removed, lower
the baseline so it cannot silently return.

Before rollback, compare the migrations between the known-good and failed
revisions. Additive changes normally permit image rollback. Destructive or
uncertain changes require a deliberate forward-fix or restore decision that
accounts for the recovery point and the data-loss window.

See [Decision 0004](decisions/0004-preserve-data-rollback-safety.md).

## Evidence

A useful release record answers:

1. What source revision produced the artifact?
2. Which checks passed?
3. Who or what initiated deployment?
4. Which release was previously live?
5. What did live verification observe?
6. Which migrations or external side effects occurred?
7. Was rollback, forward repair, or restoration required?

The record should help an operator make a decision during an incident, not only
satisfy an audit after the fact.
