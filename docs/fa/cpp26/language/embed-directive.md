# The #embed Preprocessing Directive

## Topics
- **Preprocessor model**
  - Purpose of embedding binary resources
  - Difference between `#include` and `#embed`
  - Translation-phase behavior
- **Syntax and parameters**
  - `#embed` directive grammar
  - `limit`, `prefix`, `suffix`, and `if_empty` parameters
  - Resource lookup and implementation-defined limits
- **C++ integration**
  - Embedding images, shaders, certificates, and binary blobs
  - Constructing arrays and byte sequences
  - Interaction with modules and build systems
- **Portability and security**
  - Resource path resolution
  - Reproducible builds and binary size
  - Validation of embedded content
  - Compiler support

## Relevant WG21 Papers
- P1967R14
