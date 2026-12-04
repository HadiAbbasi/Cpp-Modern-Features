# std::rcu and Read-Copy-Update

## Topics
- **RCU model**
  - Read-mostly data structures
  - Read-side critical sections and grace periods
  - Copy-update-publish-retire lifecycle
- **C++26 API**
  - `<rcu>` header
  - Reader and updater participation
  - Read-side guards and synchronization operations
  - Retirement and reclamation facilities
- **Memory ordering and correctness**
  - Publication and visibility
  - Grace-period guarantees
  - Safe pointer replacement and object destruction
- **Design trade-offs**
  - Read-path overhead versus update cost
  - Memory retention and writer latency
  - Comparison with hazard pointers, locks, and shared ownership
- **Practical examples**
  - Immutable configuration snapshots
  - Read-mostly routing tables
  - Correct shutdown and reclamation

## Relevant WG21 Papers
- P2545R4
