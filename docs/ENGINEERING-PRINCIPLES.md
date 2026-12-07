# Engineering Principles

## Correctness

- Correctness before optimization.
- Explicit contracts and invariants.
- Deterministic behavior where applicable.
- Validate all boundary conditions.
- Never silently discard critical evidence.

## Java Engineering

- Prefer immutable data structures.
- Minimize shared mutable state.
- Prefer composition over inheritance.
- Use appropriate algorithms and data structures.
- Avoid premature optimization.

## Concurrency

- Define thread-safety contracts.
- Avoid unbounded queues and caches.
- Validate concurrent access and lifecycle behavior.
- Preserve interruption and cancellation semantics.

## AI Engineering

- Model-aware token counting.
- Explicit context budgets.
- Measurable compression effectiveness.
- Evaluate response quality against baseline.
- Preserve system instructions and security boundaries.

## Security

- Deny by default.
- Enforce tenant isolation.
- Never expose secrets in logs.
- Treat external content as untrusted.
- Authorize original-context retrieval.

## Testing

- Unit tests.
- Boundary-condition tests.
- Regression tests.
- Concurrency tests.
- Integration tests.
- Performance benchmarks.
- Security tests.

## Production Readiness

- Observability by design.
- Bounded resource consumption.
- Explicit failure handling.
- Graceful degradation where safe.
- Reproducible builds and deployments.
