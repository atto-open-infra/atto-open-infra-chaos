# atto-open-infra-chaos

Controlled fault injection and recovery testing. Public project of [Atto Open Infra](https://github.com/atto-open-infra). Initial design; capabilities are planned, not verified.

## Architecture and deliverables

Define isolated test clusters, partition, process termination, disk fault and latency injection adapters; include safety guards, cleanup and recovery probes.

Use versioned interfaces and machine-readable artifacts where applicable. Document compatibility and resource bounds.

## Proposed dependencies

- [atto-open-infra-simulation](https://github.com/atto-open-infra/atto-open-infra-simulation)
- [atto-open-infra-conformance](https://github.com/atto-open-infra/atto-open-infra-conformance)

No private Atto Infra dependencies. Product control planes and billing are out of scope.

## Correctness and qualification

Require explicit test targets and bounded fault duration; verify cleanup and recovery, never target production by default. Document safety, liveness, failure assumptions and reproducible evidence. Include negative cases and explicit limitations.

## Security and resource management

Validate untrusted inputs, protect tenant data and secrets, bound execution and document cleanup. Do not run destructive tests against production systems.

## Language policy

Rust first for executable infrastructure and tooling; progressively adopt Atto as compiler and runtime support mature. Atto guest code must be fully AOT compiled and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable. Formal specification languages and declarative formats are permitted.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Roadmap

1. Specify interfaces, deliverables and invariants.
2. Establish initial artifacts and reproducible checks.
3. Qualify against representative components and failure cases.
4. Integrate Atto tooling as appropriate.
5. Publish versioned results and compatibility evidence.

## Contributing

Build instructions will be published when code exists. Use pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Do not claim production readiness without evidence.

## Language-native durable computing and self-hosting

Support fault injection, storage loss and failover qualification. Atto core/std-library semantics are normative in atto-spec. Stable typed actor identities partition computation and persistent state independently of physical placement. Support local execution first, then self-hosted multi-node sharding, fenced migration and recovery without application rewrites or hidden weakening of failure guarantees. Per-actor SQLite, incremental LTX or equivalent replication, local disk, bucket adapters (S3/R2/GCS and others), and peer replication are optional explicit durability profiles. Distinguish sharding, replication and ownership. No mandatory Kubernetes, OCI, external database or collector; integrate into a single-binary distribution where applicable. Public components never require private infrastructure.

## Implementation and telemetry gates

Rust first, progressively adopt Atto; full AOT, zero-GC capable deterministic reclamation, no interpreter fallback; JIT only for optimization/instrumentation. Python is blacklisted in source, tests, scripts, build and CI; enforce automatically. Pin dependencies, use least privilege, record AI provenance and qualify negative tests, cancellation and bounded resources. Use atto-telemetry.rs where applicable for bounded OpenTelemetry; propagate W3C context, link durable segments, redact secrets, bound cardinality and isolate tenants. Optional OTLP export must not compromise correctness. Distinguish planned, implemented and verified capabilities.
