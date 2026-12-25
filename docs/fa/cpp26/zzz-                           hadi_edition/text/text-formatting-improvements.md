# Text and String Improvements

## Topics
- **String operations**
  - Concatenation of strings and string views
  - `std::string::subview()` and `std::string_view::subview()`
  - Interfacing string streams with `std::string_view`
  - Interfacing `std::bitset` with `std::string_view`
- **Numeric conversion**
  - `std::to_string` and `std::to_wstring` using `std::format`
  - `std::charconv` success/failure testing facilities
- **Filesystem text representation**
  - `std::filesystem::path::display_string()`
  - `native_encoded_string()` and encoding considerations
- **Unicode and migration**
  - Removal of deprecated `<codecvt>` conversion facets
  - Removal of `std::wstring_convert`
  - Code-unit formatting corrections
  - Migration away from deprecated Unicode conversion APIs

## Relevant WG21 Papers
- P2591R5
- P3044R2
- P2495R3
- P2697R1
- P2587R3
- P2497R0
- P2319R5
- P2871R3
- P2872R3
- P2909R4
