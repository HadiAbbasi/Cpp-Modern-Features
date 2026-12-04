# User-Generated static_assert Messages

## Topics
- **New message model**
  - Compile-time message object requirements
  - Using constexpr strings and user-generated message content
  - Conversion of message data to diagnostic text
- **Template diagnostics**
  - Embedding template parameter values in diagnostics
  - Building reusable concepts and constraints with informative errors
  - Combining `static_assert` with reflection and compile-time computation
- **Rules and limitations**
  - Constant evaluation requirements
  - Message encoding and storage constraints
  - Differences from the traditional string-literal form
- **Examples**
  - Reporting invalid dimensions or indices
  - Explaining failed type requirements
  - Producing type- or value-dependent diagnostics

## Relevant WG21 Papers
- P2741R3
