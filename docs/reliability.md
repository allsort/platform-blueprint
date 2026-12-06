# Reliability and operations

## Health contracts

A health check should answer a narrow operational question. Separate process
liveness from readiness to receive traffic. Do not report healthy merely
because the web process started if the service cannot reach a required data
store or complete its startup work.

Health checks should be:

- inexpensive enough to run frequently;
- safe under partial dependency failure;
- explicit about which dependencies they cover;
- protected from leaking configuration or customer data;
- observable from the same network path used by the relevant caller.

Serving readiness and background convergence are different contracts. A queue
backlog, delayed synchronization, or stale replica needs a visible degradation
signal and an owner, but should not automatically remove an otherwise usable
service from routing. Conversely, a green process check must not hide an
unusable data path. Publish the signals separately and define which one each
caller uses.

## Monitoring and alerts

Monitor user-visible availability, certificate and DNS health, container or
process health, resource pressure, and product-specific failure signals. Alerts
need an owner and an action. A dashboard without a response path is not an
operational control.

For replicated or offline-capable products, monitor convergence age, deletion
or tombstone lag, retry exhaustion, and dead-letter work. Preserve enough
identity to reconcile a failed operation without placing customer content or
credentials in telemetry.

## Bounded external dependencies

An external provider is both a reliability boundary and a resource boundary.
Define per-operation deadlines, concurrency and spend limits, and whether a
fallback is allowed. Reserve scarce capacity before starting expensive work so
concurrent requests cannot all pass a stale budget check.

Fallbacks should be approved, ordered, and bounded rather than open-ended. Log
each attempt's provider, outcome, latency, and cost without sensitive payloads.
When no safe route remains, fail or degrade explicitly; do not let accounting
or telemetry errors hide the primary operation's result.

## Backup and restore

Backups are incomplete until restoration has been exercised.

For each product data store, document:

- owner and storage location;
- encryption and access boundary;
- backup cadence and retention;
- expected recovery point and recovery time;
- restoration procedure;
- last successful restore exercise;
- dependencies that must be restored in order.

Do not infer that a successful backup command produced a usable recovery point.
Automated validation and periodic restore drills answer different questions and
both are valuable.

## Incident response

Runbooks should optimize for decisions under pressure:

1. Confirm user impact and current release.
2. Stop concurrent changes.
3. Preserve logs and evidence.
4. Choose between mitigation, rollback, and forward repair.
5. If schema or durable data changed, classify whether restoration is required
   before moving an image pointer.
6. Verify recovery from outside the service boundary.
7. Record follow-up work with an owner.

Post-incident reviews should distinguish the triggering change from conditions
that allowed the impact to spread or remain undetected.
