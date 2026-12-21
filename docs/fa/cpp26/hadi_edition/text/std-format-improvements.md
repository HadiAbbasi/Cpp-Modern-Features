# std::format and std::print Improvements

## Topics
- **Format argument checking**
  - Compile-time checking of format strings and argument types
  - Custom formatter interaction and diagnostics
- **Formatting values**
  - Pointer formatting specifications
  - Formatting `std::filesystem::path`
  - Formatting code units as integers
  - Formatting chrono and other standard types
- **Dynamic format strings**
  - Runtime format-string APIs
  - Safety distinction between compile-time and runtime format strings
  - Handling untrusted or externally supplied format strings
- **Output facilities**
  - `std::println` blank-line printing
  - `std::print` implementation efficiency and output behavior
  - `std::to_string` integration with formatting
- **Compatibility and examples**
  - Custom formatters
  - Error handling for invalid format strings
  - Migration from streams and printf-style formatting

## Relevant WG21 Papers
- P2757R3
- P2510R3
- P2918R2
- P3953R3
- P2845R8
- P3142R0
- P3107R5
- P3235R3
- P2587R3
- P2909R4
