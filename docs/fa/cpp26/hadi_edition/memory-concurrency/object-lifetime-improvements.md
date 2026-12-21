# Object Lifetime and Memory Model Improvements

## Topics
- **Object lifetime fundamentals**
  - Storage duration, object lifetime, and storage reuse
  - Implicit-lifetime types and implicit object creation
  - Lifetime start and end in unions and raw storage
- **C++26 lifetime facilities**
  - `std::start_lifetime` and its exact overloads
  - `std::is_within_lifetime`
  - Interaction with `std::launder`, placement new, and implicit-lifetime rules
  - Lifetime-safe access to objects in allocated storage
- **Object model changes**
  - Erroneous behavior versus undefined behavior for uninitialized reads
  - `[[indeterminate]]` attribute
  - Static storage for braced initializers
  - Pointer validity and lifetime preconditions
- **Advanced considerations**
  - Aliasing, provenance, alignment, and representation
  - Lifetime in allocators and containers
  - Memory-mapped and serialized data
  - Concurrency and reclamation boundaries
- **Examples and pitfalls**
  - Raw storage and object construction
  - Union member transitions
  - Avoiding use-after-lifetime and uninitialized reads

## Relevant WG21 Papers
- P3726R2
- P2641R4
- P2795R5
- P3684R1
- P2752R3
