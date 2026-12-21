# The C++26 Execution Control Library

## Topics
- **Execution model**
  - Sender/receiver programming model
  - Asynchronous operation composition
  - Completion signatures: value, error, and stopped
  - Lazy versus eager execution
- **Core abstractions**
  - Senders, receivers, and operation states
  - Schedulers and execution resources
  - `start`, `connect`, and `get_env`
  - Completion-signal customization
- **Adaptors and algorithms**
  - `then`, `upon_error`, `upon_stopped`, and `let_*` families
  - `when_all`, `starts_on`, `continues_on`, and `transfer`
  - Bulk execution and split/share-related facilities as standardized
  - Environment and stop-token propagation
- **Execution environments**
  - Environment queries and customization
  - Creating execution environments
  - Scheduler properties and forward progress
- **Concurrency and lifecycle**
  - Cancellation and stopped completion
  - Operation-state lifetime
  - Error propagation and exception behavior
  - Composing concurrent work safely
- **Practical examples**
  - Thread-pool scheduling
  - Asynchronous I/O pipeline
  - Parallel data processing
  - Comparison with futures, coroutines, and callback APIs
- **Implementation and limitations**
  - Required implementation support
  - Diagnostics and compile-time complexity
  - Scheduler availability and portability

## Relevant WG21 Papers
- P2300R10
- P3325R5
- P3388R3
- P3396R1
- P3433R1
- P3481R5
- P3570R2
- P3682R0
- P3887R1
