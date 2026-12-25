# Filesystem Library Improvements

## Topics
- **Path string representation**
  - `std::filesystem::path::display_string()`
  - `native_encoded_string()`
  - Native encoding versus display encoding
- **Formatting**
  - `std::formatter<std::filesystem::path>`
  - Format specifications and portable path display
- **Interoperability**
  - Platform-native paths
  - Unicode and locale considerations
  - Logging and diagnostic output
- **Examples and portability**
  - Cross-platform path display
  - Avoiding assumptions about native encoding

## Relevant WG21 Papers
- P2319R5
- P2845R8
