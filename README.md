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
