# Standard Library Hardening and Removed Facilities

## Topics
- **Library hardening**
  - Standard-library hardening modes
  - Precondition checking and hardened library contracts
  - Implementation-defined behavior and diagnostics
- **Removed or deprecated facilities**
  - Removal of deprecated `allocator::is_always_equal`
  - Removal of no-argument `basic_string::reserve()` overload
  - Removal of deprecated strstreams
  - Removal of deprecated shared_ptr atomic access APIs
  - Removal of `std::strtok` from freestanding support
- **Deprecations**
  - Deprecating `std::is_trivial` and `is_trivial_v`
  - Migration to more precise type traits
- **Compatibility and migration**
  - Source and binary compatibility
  - Replacement facilities
  - Feature-test and vendor support

## Relevant WG21 Papers
- P3471R4
- P3697R1
- P3878R1
- P2868R3
- P2870R3
- P2867R2
- P2869R4
- P2937R0
- P3247R2
