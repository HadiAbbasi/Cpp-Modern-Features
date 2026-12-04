# Asynchronous Scopes

## Topics
- **Structured concurrency**
  - Why asynchronous work needs lexical or structured scopes
  - Parent/child task relationships
  - Scope completion and joining
- **C++26 facilities**
  - Async scope types and operations
  - Launching work within a scope
  - Completion, cancellation, and error aggregation
- **Integration**
  - Sender/receiver execution model
  - Resource and environment propagation
  - Lifetime-safe asynchronous operations
- **Examples and limitations**
  - Concurrent request handling
  - Parallel child operations
  - Shutdown and cancellation
  - Failure propagation

## Relevant WG21 Papers
- P3149R11
- P3815R1
