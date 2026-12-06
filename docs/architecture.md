# Platform architecture

## Design intent

The platform supports several independently deployable products without
turning a small operating environment into a miniature cloud provider. Shared
components handle cross-cutting concerns. Product repositories retain control
of application releases and product data.

## Responsibility map

| Layer | Owns | Does not own |
| --- | --- | --- |
| Edge | TLS termination, routing, request boundaries | Product authentication or business authorization |
| Identity gateway | Administrative access policy and second-factor enforcement | End-user product accounts |
| Product service | Application behavior, schema, migrations, health contract | Shared edge configuration |
| Product data | Product records, retention, backup, restoration | Data belonging to another product |
| Platform operations | Host posture, shared telemetry, platform runbooks | Undocumented application recovery |
| Delivery pipeline | Artifact integrity, candidate checks, cutover, live verification | Bypassing product acceptance criteria |
| Execution infrastructure | Per-job isolation, admission controls, ephemeral credentials, resource ceilings | Treating repository code as a trusted host administrator |

This separation makes failures easier to reason about. A product release should
not rewrite shared edge state, and a platform change should not silently mutate
product data.

## Trust boundaries

```mermaid
flowchart LR
    Public[Public network] -->|HTTPS| Edge[Edge boundary]
    Edge -->|public routes| Product[Product network]
    Edge -->|authenticated routes| Admin[Administrative network]
    Product -->|least-privilege identity| ProductDB[(Product database)]
    Product -->|bounded jobs| Worker[Worker]
    Worker -->|least-privilege identity| ProductDB
    Change[Repository change] -->|isolated job| CI[CI execution boundary]
    CI -->|artifact and evidence| Delivery[Delivery boundary]
    Ops[Operator] -->|audited promotion path| Delivery
    Delivery -->|versioned artifact| Product
```

Key constraints:

- Administrative interfaces are not protected only by obscurity or uncommon
  hostnames.
- Product services receive only the secrets and network access they require.
- Background workers cannot become an undocumented administrative path.
- Delivery credentials are available only to protected deployment contexts.
- Repository-controlled jobs cannot administer their execution host or reuse a
  previous job's workspace, credentials, or container daemon.
- A build artifact is immutable between candidate validation and live cutover.

## Product-owned delivery

Application repositories build and validate their own release artifacts. The
shared platform supplies edge routing, host-level constraints, and operational
contracts. This keeps product releases independent while preserving consistent
minimum controls.

Each service publishes:

- a health endpoint with a documented meaning;
- a version or release identifier;
- resource and filesystem expectations;
- migration and rollback constraints;
- backup and restoration ownership;
- background-work convergence and backlog signals;
- external dependency time, cost, fallback, and degradation policy;
- a list of required runtime secrets by name, never value.

## Failure containment

The desired failure unit is one product release. Separate networks, product
data stores, health contracts, and deployment concurrency controls reduce the
chance that a routine change becomes a platform-wide event.

The same rule applies to automation and dependencies. One failed CI job should
not leave credentials or writable state for the next job, and one slow or
expensive provider should not trigger an unbounded fallback chain. Admission,
resource, time, and spend limits make those failure units explicit.

See [Decision 0003](decisions/0003-isolate-self-hosted-ci-execution.md) for the
execution boundary.
