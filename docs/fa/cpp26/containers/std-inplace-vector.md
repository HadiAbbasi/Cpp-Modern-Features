# std::inplace_vector

## Topics
- **Container model**
  - Fixed-capacity, dynamically sized sequence container
  - Inline storage and absence of per-element dynamic allocation
  - Comparison with `std::vector`, `std::array`, and `std::static_vector`-style designs
- **API and behavior**
  - Capacity, size, and element access
  - Insertion, emplacement, erasure, and resizing operations
  - Capacity exhaustion and exception behavior
  - Iterator, reference, and pointer invalidation
- **Type and lifetime requirements**
  - Element construction, destruction, and move behavior
  - Non-trivial element support
  - Allocator model and storage ownership
- **Performance and design**
  - Stack/object-size trade-offs
  - Cache locality and deterministic allocation
  - Use in embedded, real-time, and bounded-resource systems
- **Examples and pitfalls**
  - Bounded work queues and small collections
  - Capacity checks and exception-safe insertion
  - Object lifetime and ABI considerations

## Relevant WG21 Papers
- P0843R14
- P3074R7
