# Freestanding C++ Library Improvements

## Topics
- **Freestanding model**
  - Hosted versus freestanding implementations
  - Freestanding headers and facility guarantees
  - Embedded and kernel development implications
- **C++26 additions**
  - Freestanding support for selected `<algorithm>`, `<execution>`, `<memory>`, `<numeric>`, and `<random>` facilities
  - Freestanding `<charconv>`, C string, and wide-character facilities
  - Partial classes and freestanding `std::expected`/`std::span` support
- **C compatibility headers**
  - `<stdbit.h>` bit operations
  - `<stdckdint.h>` checked integer arithmetic
  - C and C++ interoperability
- **Implementation and portability**
  - Feature-test macros and implementation-defined availability
  - Library partitioning and ABI constraints
  - Testing on freestanding targets

## Relevant WG21 Papers
- P2013R5
- P2338R4
- P2198R7
- P2407R5
- P2833R2
- P2976R1
- P3370R1
