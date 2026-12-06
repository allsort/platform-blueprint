# Decision 0003 Isolate self-hosted CI execution

## Status

Accepted as a reference pattern.

## Context

A self-hosted runner executes repository-controlled programs on a long-lived
machine. Persistent workspaces, shared privileged container daemons, durable
registration credentials, and broad host permissions turn one compromised or
malformed job into a platform-wide failure.

Runner labels describe routing intent. They do not prove that isolation or
resource controls are effective on the host that accepted a job.

## Decision

Treat every CI job as an untrusted workload. Use disposable per-job execution
state, ephemeral registration and job credentials, least privilege, and
verified resource controls. Separate untrusted change validation from the
protected promotion and deployment context.

Admit work only when current host evidence satisfies the execution contract.
Introduce new runner profiles through staged canaries, retain the previous path
until acceptance evidence is complete, and make cleanup and interrupted-job
recovery part of that evidence.

## Consequences

- Jobs cannot rely on state left by earlier jobs.
- Host capability and pressure checks become part of scheduling rather than
  documentation.
- Runner startup takes longer and cleanup failures need explicit handling.
- Maintenance can stop new work without terminating an assigned job.
- Stronger isolation, such as a virtual machine boundary, remains appropriate
  when the workload or contributor trust model exceeds a rootless process
  boundary.
