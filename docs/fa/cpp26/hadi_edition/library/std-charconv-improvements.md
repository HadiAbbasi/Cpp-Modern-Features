# std::charconv Improvements

## Topics
- **Success/failure testing**
  - New facility for testing `to_chars`/`from_chars` result status
  - Relationship to `std::errc` and `std::to_chars_result`/`from_chars_result`
- **Parsing and formatting behavior**
  - Error categories and pointer results
  - No allocation and locale-independent behavior
  - Numeric type coverage and edge cases
- **Practical use**
  - Robust parsing loops
  - Serialization and protocol parsing
  - Feature-test macros and compatibility

## Relevant WG21 Papers
- P2497R0
