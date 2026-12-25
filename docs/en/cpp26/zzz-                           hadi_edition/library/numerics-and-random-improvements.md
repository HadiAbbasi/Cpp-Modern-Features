# Numerics and Random Library Improvements

## Topics
- **Random number generation**
  - `std::philox_engine` counter-based engine
  - New specification for `std::generate_canonical`
  - Support for signed and unsigned char in random generation
  - `std::ranges::generate_random`
- **SI prefixes**
  - `std::quecto`, `std::ronto`, `std::ronna`, and `std::quetta`
  - Use in `std::ratio` and chrono-related quantities
- **Math and complex**
  - Additional constexpr support for `<cmath>` and `<complex>`
  - Tuple protocol for `std::complex`
- **Examples and quality**
  - Reproducible parallel random generation
  - Precision and distribution considerations
  - Compile-time numerical computation

## Relevant WG21 Papers
- P2075R6
- P0952R2
- P4037R1
- P2734R0
- P1383R2
- P2819R2
