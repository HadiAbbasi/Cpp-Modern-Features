# std::text_encoding

## Topics
- **Encoding concepts**
  - Character set versus character encoding
  - Execution character sets and locale-independent identification
  - Encoding names, aliases, and implementation-defined values
- **C++26 API**
  - `<text_encoding>` header
  - `std::text_encoding` class and encoding identification
  - Name, MIBenum, and related properties
  - Implementation-defined and unknown encodings
- **Interoperability**
  - Mapping platform encodings
  - File and network boundary considerations
  - Unicode encodings versus legacy encodings
- **Limitations and examples**
  - Identification is not transcoding
  - Validation and conversion remain separate concerns
  - Portable encoding detection examples

## Relevant WG21 Papers
- P1885R12
- P2862R1
