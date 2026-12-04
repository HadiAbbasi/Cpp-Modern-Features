# Input/Output and Stream Improvements

## Topics
- **File stream native handles**
  - Native handles in file streams
  - Ownership, validity, and lifetime of native handles
  - Interoperation with OS APIs
- **String streams**
  - Interfacing string streams with `std::string_view`
  - Input/output buffer and lifetime considerations
- **Output formatting**
  - Printing blank lines with `std::println`
  - Efficient `std::print` behavior
- **Input stream behavior**
  - Making `std::istream::ignore()` less surprising
- **Examples and safety**
  - Mixing standard streams with native handles
  - Buffer synchronization and lifetime
  - Error handling

## Relevant WG21 Papers
- P1759R6
- P2495R3
- P3142R0
- P3107R5
- P3223R2
