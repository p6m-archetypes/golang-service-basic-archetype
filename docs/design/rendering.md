# What this archetype renders

This archetype renders a basic Go service: net/http, laid out as `cmd/` and `internal/`, with CI workflows and platform manifests,
and no domain. This page states what every render guarantees. Each claim below is an anchor that a
proof in `proofs/basic_service.prova.lua` covers, and CI runs `prova attest` (every claim proven)
and `prova specs backfill` (every proof backed by a claim).

The platform standards the rendered service meets at runtime (the environment contract, health,
metrics, structured logs, CI parity) are the `prova-p6m-standards` package's claims, held by
`proofs/standards.prova.lua`. They aren't restated here.

<!-- claim: bootable-layout -->
A render lays out a bootable service in a Go module named for the project: the server entry point,
its config and HTTP handler, a Makefile and Tiltfile, the build workflow and both Dockerfiles.
It renders no domain: no entity scaffold, no repository or persistence package, no migrations and no resource library
code.

<!-- claim: fully-rendered -->
No template marker survives a render, in any file or path.

<!-- claim: manifests-parse -->
Every Kubernetes manifest under `.platform/kubernetes`, and every workflow under
`.github/workflows`, parses as YAML.
