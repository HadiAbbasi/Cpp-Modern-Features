# Observable Checkpoints

## Topics
- **Observable behavior model**
  - Purpose of observable checkpoints
  - Relationship to optimization and observable side effects
  - Use in low-level and concurrent code
- **Language and library support**
  - Language-level checkpoint facility
  - Library support and naming (`std::observable_checkpoint`)
  - Feature-test macro and semantics
- **Use cases and constraints**
  - Benchmarking and performance measurement
  - Synchronization and externally observable operations
  - What checkpoints do not guarantee
- **Examples**
  - Preventing inappropriate optimization across observation points
  - Portable usage and implementation limitations

## Relevant WG21 Papers
- P1494R5
- P3641R0
