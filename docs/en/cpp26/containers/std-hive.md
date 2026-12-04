# std::hive

## Topics
- **Container design**
  - Bucket-based node/container organization
  - Reusing erased element storage
  - Stable element addresses and iterator model
- **API and behavior**
  - Insertion, emplacement, erasure, clearing
  - Iteration and iterator invalidation
  - Capacity, allocation, and bucket controls
- **Comparison**
  - `std::hive` versus `std::vector`, `std::list`, and `std::deque`
  - Memory overhead and locality
  - When stable addresses matter
- **Practical concerns**
  - Fragmentation and memory reuse
  - Performance characteristics
  - Use in entity/component storage and object registries
  - Limitations and invalidation rules

## Relevant WG21 Papers
- P0447R28
