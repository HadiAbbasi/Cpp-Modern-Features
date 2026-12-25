<div align="center">

[🇺🇸 English](./embed-directive.md) | [🇮🇷 فارسی](../../fa/cpp26/embed-directive.md)

</div>

---

# **The&#x20;**`#embed`**&#x20;Preprocessing Directive in C++26**

## **Introduction**

One common requirement in software development is embedding binary resources within an application. Files such as images, audio files, shaders, digital certificates, fonts, configuration files, and custom data files may be part of an application's required resources.

In traditional C++, the `#include` preprocessing directive is used to include the contents of files. However, this directive is fundamentally designed to include textual content and tokens that can be processed by the preprocessor. It does not provide a standard, direct mechanism for including raw binary data.

To address this issue, the new `#embed` feature was introduced in the C++26 standard. It allows programmers to convert the contents of a binary resource into a sequence of numeric values during preprocessing and place those values directly into the program's data structures.

The proposal to standardize this feature was presented in the paper **P1967R14 — #embed: a scannable, tooling-friendly binary resource inclusion mechanism**.

The primary goal of this feature is to provide a standard, tooling-friendly, and compiler-independent mechanism for including external resources in a program, without relying on implementation-specific solutions.

## **The Concept and Preprocessor Execution Model**

### **The Purpose of Embedding Binary Resources**

In many projects, files required by an application must be available when the application runs. For example, a graphics application may require shader files, or a network application may use an embedded digital certificate.

Traditional approaches to managing these resources generally include:

- Placing files alongside the executable and loading them at runtime.
- Using external tools to convert binary files into arrays of numeric values.
- Using compiler-specific features to include resources.
- Generating header files containing constant arrays through the build system.

Each of these approaches has limitations. For example, loading a file at runtime depends on the presence of an external file. Generating a header may also require an additional step in the build process.

The `#embed` feature makes it possible to place file contents directly into the program's translation process.

The main advantages of this approach include:

- **Resource integration:** Required data can be included alongside the executable.
- **Reduced runtime dependencies:** Accessing embedded resources does not require opening an external file.
- **Elimination of code-generation steps:** In many cases, there is no need to convert a binary file into C++ code.
- **Improved analyzability:** The directive's standardized structure can be recognized by preprocessors and development tools.
- **Use in initializers:** The directive's output can become part of array definitions and other data structures.

However, using `#embed` does not mean that runtime file management is entirely eliminated. This feature is suitable for resources that are available at compile time and whose contents are intended to be included in the program's output.

### **Differences Between&#x20;**`#include`**&#x20;and&#x20;**`#embed`

Despite their similar appearance, these two directives serve different purposes.

| Feature                             | `#include`                                        | `#embed`                                       |
| ----------------------------------- | ------------------------------------------------- | ---------------------------------------------- |
| Primary purpose                     | Including header or source-file contents          | Including a resource's contents                |
| Output                              | Preprocessing tokens                              | A sequence of numeric values                   |
| Typical use                         | Declarations, definitions, and macros             | Binary data                                    |
| File-content processing             | File contents are processed as preprocessor input | Resource contents are provided as numeric data |
| Use in array initializers           | Through declarations and file tokens              | Directly                                       |
| Need for external binary conversion | Usually yes, for raw binary data                  | No                                             |

For example, the following directives include the contents of header files:

```cpp
#include <cstdint>
#include <array>
```

However, the following directive converts the contents of a binary file into a sequence of numeric values:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin"
};
```

Suppose `resource.bin` contains the following four bytes:

```plaintext
48 65 6C 6C
```

The conceptual output of `#embed` is equivalent to the following sequence:

```cpp
constexpr unsigned char resource[] = {
    72, 101, 108, 108
};
```

Here, the generated numbers are the numeric values corresponding to the file's bytes.

An important point is that `#embed` does not interpret file contents as C++ code. Therefore, the presence of bytes that might become invalid characters or unacceptable tokens if interpreted as text does not prevent this feature from being used.

### **Behavior During Translation Phases**

The `#embed` feature is part of preprocessing and the C++ program translation model.

In the standard translation model, preprocessing directives are examined during the directive-processing phase. The `#embed` directive operates within this framework and produces a sequence of preprocessing tokens in its place.

The conceptual processing sequence is as follows:

1. The compiler recognizes the `#embed` directive.
2. The resource path and its associated parameters are examined.
3. The implementation attempts to locate the specified resource in the translation environment.
4. The accessible resource contents are read.
5. Each byte is converted into a corresponding integer literal.
6. The generated values, together with any tokens produced by `prefix`, `suffix`, or `if_empty`, are placed in the preprocessing token stream.
7. Subsequent translation phases process these tokens like other tokens in the program.

For example:

```cpp
constexpr unsigned char data[] = {
    #embed "data.bin"
};
```

If the file contains three bytes, the generated token sequence is conceptually similar to the following:

```cpp
constexpr unsigned char data[] = {
    10, 20, 30
};
```

It is important to understand that this representation is provided only to explain the directive's behavior. The compiler does not necessarily generate an intermediate file containing exactly this content.

Another important point is that `#embed` is not a runtime operation. The resource is read in the translation environment, and the resulting data becomes part of the translated program.

## **Syntax and Parameters**

### **General Syntax of&#x20;**`#embed`

The `#embed` directive has three main forms in the C++26 standard:

```cpp
#embed <resource-name> parameters
#embed "resource-name" parameters
#embed pp-tokens
```

In this syntax:

- `resource-name` is the name of the resource to be included.
- `parameters` contains standard parameters or implementation-specific parameters.
- `pp-tokens` is a sequence of preprocessing tokens that can become one of the first two forms after macro expansion.

The first two forms are structurally similar to `#include` and use `<>` or `""` to specify the resource.

The third form provides greater flexibility and allows the resource name and its parameters to be constructed through macro expansion.

For example:

```cpp
#define RESOURCE_FILE "assets/logo.png"

constexpr unsigned char logo[] = {
    #embed RESOURCE_FILE
};
```

In this example, the macro representing the file name is expanded first, after which the resulting directive is processed.

If the directive does not become a valid `#embed` form after macro expansion, the program is ill-formed.

### **The&#x20;**`limit`**&#x20;Parameter**

The `limit` parameter specifies the maximum number of bytes to be included from a resource.

Its syntax is as follows:

```cpp
#embed "resource.bin" limit(expression)
```

The expression inside the parentheses must be a valid integral constant expression whose value is greater than or equal to zero.

For example:

```cpp
constexpr unsigned char header[] = {
    #embed "large-resource.bin" limit(16)
};
```

In this example, at most the first 16 bytes of the resource are included in the array.

If the resource contains fewer than 16 bytes, only the available bytes are included.

An important point is that `limit` specifies an upper bound on the number of bytes, not a required output size.

For example, if the file contains only 10 bytes, using `limit(16)` does not cause 16 elements to be generated.

The value of `limit` also cannot exceed the accessible size of the resource.

A macro can also be used in this parameter:

```cpp
#define MAX_RESOURCE_SIZE 256

constexpr unsigned char resource[] = {
    #embed "resource.bin" limit(MAX_RESOURCE_SIZE)
};
```

The `limit` parameter may appear at most once in each `#embed` directive.

Several important rules apply to the expression used by this parameter:

- The expression must be evaluable during translation.
- Negative values are not permitted.
- Using `defined` in a `limit` expression makes the program ill-formed.
- The expressions `__has_include`, `__has_cpp_attribute`, and `__has_embed` are not evaluated in this context.
- If the expression evaluates to zero, the resource is considered empty for this directive.

For example:

```cpp
constexpr unsigned char empty_resource[] = {
    #embed "resource.bin" limit(0)
};
```

In this example, no bytes from the file are included in the array.

### **The&#x20;**`prefix`**&#x20;Parameter**

The `prefix` parameter specifies tokens to be placed before the sequence of binary values when the resource is non-empty.

Its syntax is as follows:

```cpp
#embed "resource.bin" prefix(tokens)
```

For example:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin" prefix(0xAA, 0xBB, )
};
```

If the file contains the following values:

```plaintext
0x10 0x20 0x30
```

the conceptual output will be:

```cpp
constexpr unsigned char resource[] = {
    0xAA, 0xBB, 0x10, 0x20, 0x30
};
```

The trailing comma in `prefix` is important in this example because the values generated by `#embed` are also separated by commas.

The `prefix` parameter is applied only when the resource is non-empty.

Therefore, if the resource is empty, the tokens inside `prefix` are ignored.

This parameter may appear at most once in each directive.

### **The&#x20;**`suffix`**&#x20;Parameter**

The `suffix` parameter is used to add tokens after the sequence of resource values.

Its syntax is as follows:

```cpp
#embed "resource.bin" suffix(tokens)
```

For example:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin" suffix(0xFF)
};
```

If the file contains three bytes, the conceptual output will be:

```cpp
constexpr unsigned char resource[] = {
    0x10, 0x20, 0x30, 0xFF
};
```

Like `prefix`, the `suffix` parameter is applied only when the resource is non-empty.

This behavior is useful when a specific value needs to follow the main data, such as adding a sentinel or a terminating value.

This parameter may also appear at most once in each directive.

### **The&#x20;**`if_empty`**&#x20;Parameter**

The `if_empty` parameter specifies tokens that replace the entire `#embed` directive when the resource is empty.

Its syntax is as follows:

```cpp
#embed "resource.bin" if_empty(tokens)
```

For example:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin" if_empty(0x00)
};
```

If the file is empty, the output will be:

```cpp
constexpr unsigned char resource[] = {
    0x00
};
```

However, if the file is non-empty, `if_empty` is ignored and the actual resource data replaces the directive.

The important difference between this parameter and `prefix` and `suffix` is that `if_empty` replaces the entire directive when the resource is empty, whereas the other two parameters take effect only when the resource is non-empty.

This parameter may also appear at most once in each directive.

Combining `if_empty` with `limit(0)` has an interesting use case:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin" limit(0) if_empty(0x42)
};
```

In this example, even if the original file contains data, `limit(0)` makes the number of usable elements zero, so the directive produces the value `0x42`.

### **Combining Parameters**

The four standard parameters can be combined to control the directive's behavior.

For example:

```cpp
constexpr unsigned char resource[] = {
    #embed "resource.bin" \
        limit(128) \
        prefix(0xAA, ) \
        suffix(, 0xBB) \
        if_empty(0x00)
};
```

In this example:

- At most 128 bytes are included from the file.
- If the file is non-empty, the value `0xAA` is placed before the data.
- If the file is non-empty, the value `0xBB` is placed after the data.
- If the resource output is empty, only the value `0x00` is generated.

The order in which the generated tokens are placed is important. In this example, `prefix` appears before the data, `suffix` appears after the data, and `if_empty` replaces the entire output when it is empty.

### **Implementation-Specific Parameters**

In addition to the standard parameters, the `#embed` directive allows implementation-specific parameters in its grammar.

The general syntax of these parameters is as follows:

```cpp
#embed "resource.bin" vendor::parameter
```

Or:

```cpp
#embed "resource.bin" vendor::parameter(arguments)
```

In this syntax, `vendor` is the implementation-specific namespace, and `parameter` is the parameter name.

For example, a compiler could provide a custom parameter for specifying an encoding or a method of accessing a resource.

However, this capability does not mean that such parameters are standardized.

Implementation-specific parameters have implementation-defined semantics, and their availability depends on the compiler.

Using a parameter that is not supported by the compiler may make the program ill-formed.

Therefore, in portable code, it is preferable to use the four standard parameters and rely on implementation-specific parameters only when a dependency on a particular implementation is acceptable.

## **Resource Identification and Status Checking**

### **Differences Between Resource Paths**

The `#embed` directive provides two main ways to specify a resource:

```cpp
#embed <assets/image.png>
```

And:

```cpp
#embed "assets/image.png"
```

The search behavior of these two forms follows a pattern similar to the one used by `#include`, but the details of the search paths are determined by the implementation.

With `<>`, the compiler searches for the resource according to the search paths defined for this form of resource naming.

With `""`, the compiler uses the search method for quoted names. If this method is unsupported or the search fails, the standard permits processing to continue in a manner equivalent to the `<>` form with the same resource name.

An important point is that the standard does not specify a single, universal algorithm for resource search paths.

Therefore, it should not be assumed that `#include` and `#embed` use exactly the same search paths in every compiler.

### **Checking Resource Availability with&#x20;**`__has_embed`

In addition to the `#embed` directive, the C++26 standard introduces the `__has_embed` preprocessing expression.

This feature is used to check whether a resource is accessible before attempting to use it.

Its general syntax is as follows:

```cpp
__has_embed("resource.bin")
```

This expression has three standard values:

| Value | Standard constant          | Meaning                                                      |
| ----- | -------------------------- | ------------------------------------------------------------ |
| `0`   | `__STDC_EMBED_NOT_FOUND__` | The resource was not found or the parameters are unsupported |
| `1`   | `__STDC_EMBED_FOUND__`     | The resource was found and is non-empty                      |
| `2`   | `__STDC_EMBED_EMPTY__`     | The resource was found but is empty                          |

For example:

```cpp
#if __has_embed("assets/icon.png") == __STDC_EMBED_FOUND__

constexpr unsigned char icon[] = {
    #embed "assets/icon.png"
};

#else

#error "The icon resource is unavailable or empty"

#endif
```

In this example, the array is defined only if the resource is found and is non-empty.

Note that `__has_embed` does not merely check whether a file exists. Whether the resource is empty and whether the specified parameters are supported also affect the result.

For example:

```cpp
#if __has_embed("resource.bin" limit(0)) == __STDC_EMBED_EMPTY__
    // Resource is considered empty because the limit is zero.
#endif
```

Conceptually, this feature is similar to `__has_include`, but it is designed for resources that can be embedded.

### **Checking the Feature Test Macro**

The standard feature test macro can be used to determine whether a compiler supports the `#embed` feature.

Its name is:

```cpp
__cpp_pp_embed
```

The standard value associated with the `#embed` feature in C++26 is:

```cpp
202502L
```

Compiler support can be checked as follows:

```cpp
#if defined(__cpp_pp_embed) && __cpp_pp_embed >= 202502L

constexpr unsigned char data[] = {
    #embed "data.bin"
};

#else

#error "#embed support is required"

#endif
```

This approach is more reliable than checking the compiler's name or version because it directly checks support for the required language feature.

However, the feature test macro does not guarantee that all project resources will be accessible. File availability, implementation limitations, and build settings must still be managed correctly.

### **Resource Size Limitations**

The standard defines a concept called `implementation-resource-width` for resources.

This value represents the size of a resource in bits and is determined by the implementation.

Dividing this value by `CHAR_BIT` gives the number of accessible bytes in the resource.

If the resource size in bits is not an integer multiple of `CHAR_BIT`, the program is ill-formed.

For example, if an implementation provides a resource with a width of 6 bits and `CHAR_BIT` is 8, using that resource as a valid resource is subject to the standard's restrictions.

The standard also does not guarantee that a compiler can process resources of unlimited or extremely large size.

Consequently, limitations may include:

- The maximum file size that can be embedded.
- The maximum number of elements that can be generated.
- Memory limitations during preprocessing.
- Memory limitations during parsing and object-file generation.
- Restrictions imposed by the file system or resource provider.

Using `limit` can restrict the number of bytes read, but it does not replace limitations related to access time, timeouts, or operating-system resource management.

## **Integration with C++ Data Structures**

### **Creating Fixed-Size Arrays**

One of the most important applications of `#embed` is the direct creation of fixed-size arrays.

For example:

```cpp
constexpr unsigned char embedded_data[] = {
    #embed "assets/data.bin"
};
```

In this example, each byte in the file is converted into an integer literal, and the array is initialized with the resulting values.

Using `unsigned char` to represent byte data is generally a suitable choice because it stores byte values without signed interpretation.

In C++, `unsigned char` guarantees that its values can be represented from zero through `UCHAR_MAX`.

However, the standard does not require `CHAR_BIT` to be exactly 8 in every implementation. Therefore, if an application depends on the precise concept of an octet, that assumption should be checked explicitly.

For example:

```cpp
#include <climits>

static_assert(CHAR_BIT == 8,
              "This application requires 8-bit bytes");

constexpr unsigned char embedded_data[] = {
    #embed "assets/data.bin"
};
```

### **Creating an Array with a Determined Size**

In some projects, the resource size must be known during translation.

Since the output of `#embed` depends on the number of accessible bytes, array size can be determined through deduction.

```cpp
constexpr unsigned char embedded_data[] = {
    #embed "assets/data.bin"
};

constexpr unsigned long embedded_size = sizeof(embedded_data);
```

In this example, the array size is automatically determined from the number of generated values.

Note that this approach is suitable for an array whose element type is `unsigned char`, with each element storing one value of that type.

### **Creating a&#x20;**`std::array`

If standard containers are preferred, the directive's output can be placed in a `std::array`.

```cpp
#include <array>
#include <cstddef>

constexpr std::array<unsigned char, 4> signature = {
    #embed "signature.bin" limit(4)
};
```

This example assumes that the file contains at least four bytes.

If the file contains fewer than four bytes, the generated values will not be sufficient to initialize the entire `std::array`, and the program will be invalid.

To prevent this problem, the resource size should be checked during the build process, or an appropriate method for handling variable sizes should be used.

### **Creating a&#x20;**`std::vector`

The output of `#embed` can also be placed in the initializer of a dynamic container.

```cpp
#include <vector>

const std::vector<unsigned char> resource = {
    #embed "assets/data.bin"
};
```

In this example, the data is placed into a `std::vector` when the program starts running.

An important distinction is that embedding itself takes place during translation, while constructing the dynamic container and allocating its memory happen at runtime.

If resizing or dynamic management is unnecessary, using a fixed-size array is generally simpler and less expensive.

### **Differences Between Byte Data and the&#x20;**`char`**&#x20;Type**

The standard output of `#embed` consists of integer literals of type `int`.

These values are generated numerically and correspond to the bytes in the resource.

Therefore, the destination type matters.

For example:

```cpp
constexpr char text_data[] = {
    #embed "text.bin"
};
```

This code is suitable for values within the representable range of `char`. However, `char` may be either signed or unsigned in a given implementation.

For storing general binary data, using `unsigned char` is usually a safer choice.

Also, the file contents should not be assumed to become a string automatically. The `#embed` directive performs no encoding, decoding, or null-termination operation.

### **Adding a Null Terminator**

A common use of `prefix` and `suffix` is creating an array with a null terminator.

For example:

```cpp
constexpr unsigned char text_data[] = {
    #embed "message.txt" suffix(,)
    0
};
```

In this example, the value zero is placed at the end of the array.

An important point is that `suffix(,)` causes a comma to be generated after non-empty resource data. If the resource is empty, `suffix` is ignored, and the following zero value remains valid.

Therefore, this approach creates an array with a terminating zero for both empty and non-empty files.

However, if the data contains embedded zero bytes, it should not be treated as an ordinary null-terminated string without taking its actual length into account.

## **Practical Applications in C++ Projects**

### **Embedding Images**

One important application of `#embed` is including images such as PNG, JPEG, BMP, and other binary formats.

For example:

```cpp
constexpr unsigned char application_icon[] = {
    #embed "assets/icon.png"
};
```

In this case, the PNG contents are included in the program without requiring manual conversion into a numeric array.

This approach is useful for:

- Application icons.
- Small textures.
- User-interface images.
- Graphics resources required by embedded systems.
- Static graphical resources.

However, `#embed` performs no graphics processing. The data is simply included as bytes.

Decoding the image still requires an appropriate library or a custom decoder.

### **Embedding Shader Files**

In graphics engines, shaders are usually stored in separate files.

Using `#embed`, a shader file can be included directly in the program:

```cpp
constexpr unsigned char vertex_shader[] = {
    #embed "shaders/vertex.spv"
};
```

This example is suitable for a binary shader such as SPIR-V.

If a shader is stored as GLSL text, its bytes can also be included:

```cpp
constexpr unsigned char fragment_shader[] = {
    #embed "shaders/fragment.glsl" suffix(,)
    0
};
```

The resulting data can then be passed to a graphics API or a shader compiler system.

Note that `#embed` does not replace shader compilation or validation. Choosing the appropriate type for the target API and managing the data length are also important.

### **Embedding Certificates**

Network applications may need to include a certificate or a collection of cryptographic data alongside the program.

For example:

```cpp
constexpr unsigned char root_certificate[] = {
    #embed "certificates/root-ca.der"
};
```

In this example, the DER file is included in the program as binary data.

This approach can be useful for:

- Built-in certificates.
- Static public keys.
- Data associated with a custom trust store.
- Public keys required for signature verification.

However, including a certificate or public key in a program does not automatically make it valid.

The program must still check properties such as expiration, signatures, certificate-chain validation, and trust policies.

Also, placing a private key or secret in an executable does not make it secure. Embedded data can generally be extracted by analyzing the executable.

### **Embedding Firmware Data**

In embedded systems, firmware may need to store data such as a bootloader image, calibration table, or static configuration file alongside the application.

For example:

```cpp
constexpr unsigned char firmware_image[] = {
    #embed "firmware/device.bin"
};
```

This approach can simplify firmware distribution because the required file is compiled into the program.

However, limitations involving Flash memory, executable size, and the placement of data in memory sections must be considered.

The `#embed` feature alone does not guarantee that data will be placed at a specific address or in a particular section.

For such requirements, a linker script, compiler-specific attributes, or platform-specific settings may still be necessary.

### **Embedding Configuration Files**

Static configuration files can also be included in a program using this directive.

For example:

```cpp
constexpr unsigned char default_config[] = {
    #embed "config/default.json" suffix(,)
    0
};
```

In this case, the application can access the default configuration without having to read an external file.

This approach is suitable for small, static configurations.

However, for files that users must be able to modify, using an external file at runtime is generally a more appropriate choice.

## **Interaction with Modules and Build Systems**

### **Using&#x20;**`#embed`**&#x20;in Modules**

The `#embed` directive is a preprocessor directive and is not, by itself, part of the modules system.

Modules were introduced in C++20 to manage dependencies between translation units. However, binary resources still require a mechanism for entering the translation process.

`#embed` can be used in module-related files, and the resulting data can be made available to consumers through suitable declarations.

For example:

```cpp
export module application_resources;

export constexpr unsigned char application_logo[] = {
    #embed "assets/logo.png"
};
```

In this example, the image data is placed in the module interface and made available to importers as an exported variable.

However, this design may increase the size of the module interface and the costs associated with module generation and processing.

For large resources, it is preferable to separate the data definition from the public interface and expose only the required API through the module.

For example, the data can be kept in an implementation unit while only a declaration or suitable access function is exported.

An important point is that a module importer should not depend on the original resource file being present when the program runs. After translation, the data is included in the relevant program outputs.

### **Resource Management in Build Systems**

One of the main design goals of `#embed` is compatibility with common build systems.

Because the resource name is specified directly in a preprocessing directive, build tools can identify the dependency between a source file and its resource.

For example:

```cpp
constexpr unsigned char embedded_font[] = {
    #embed "assets/fonts/regular.bin"
};
```

In this example, the source file depends on `assets/fonts/regular.bin`.

Therefore, if the resource changes, the build system must recompile the translated file.

Tools such as CMake, Ninja, Make, and distributed build systems can use dependency information generated by the compiler. However, the quality and details of this support depend on the compiler and its integration with the build system.

### **Configuring Resource Paths in the Compiler**

Resource search paths are part of implementation-defined behavior.

For this reason, compilers may provide implementation-specific options for specifying `#embed` search paths.

For example, options such as the following are available in certain versions of GCC and Clang:

```bash
g++ -std=c++26 --embed-dir=assets -c main.cpp
```

```bash
clang++ -std=c++26 --embed-dir=assets -c main.cpp
```

These options are compiler-specific and should not be considered part of standard C++ syntax.

For projects that support multiple compilers, it is preferable to manage resource-path configuration centrally in the build configuration.

For example, in CMake, compiler options can be configured according to the compiler ID:

```cmake
add_executable(application main.cpp)

target_compile_features(application PRIVATE cxx_std_26)

if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    target_compile_options(application PRIVATE
        --embed-dir=${CMAKE_CURRENT_SOURCE_DIR}/assets
    )
elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(application PRIVATE
        --embed-dir=${CMAKE_CURRENT_SOURCE_DIR}/assets
    )
endif()
```

In this example, compiler options are configured for resource paths.

An important point is that the names and syntax of compiler options may change between versions. Therefore, they should be checked against the documentation for the version being used.

### **Dependencies in Reproducible Builds**

One important issue when using external resources is accurate dependency management.

For example, if a PNG file changes but the build system does not detect the change, the executable may be built using an outdated version of the image.

To prevent such problems:

- Define resources as explicit build inputs.
- Enable compiler dependency tracking.
- Ensure that resource paths are predictable across environments.
- Add generated files correctly to the build graph.
- If generated resources are used, define the execution order of the generator and compiler.

In large projects, it is preferable to generate resources in a clearly defined build step and then use them as `#embed` inputs.

## **Portability and Security Considerations**

### **Cross-Compiler Portability**

One of the main advantages of `#embed` is that it standardizes a common method for including resources.

Before its introduction, different projects used approaches such as:

- GNU Assembler and the `.incbin` directive.
- Header-generation tools such as `xxd`.
- Custom resource compiler tools.
- Large string literals.
- Arrays generated from integer literals.

These approaches may depend on a particular compiler, linker, operating system, or external tool.

The `#embed` feature provides standardized syntax, but this does not mean that all implementation details are identical across implementations.

For example, the following aspects may still be implementation-defined:

- Resource search paths.
- Methods of identifying resources.
- Resource size limitations.
- Support for implementation-specific parameters.
- Details of accessing external files.

Therefore, portability of syntax should not be confused with identical build environments.

### **Managing Resource Paths**

One of the most common problems in cross-platform projects is dependence on relative paths and the build environment.

For example:

```cpp
constexpr unsigned char resource[] = {
    #embed "../shared/assets/data.bin"
};
```

This code may work in one build environment but fail in another because the search paths differ.

To reduce these problems:

- Use a well-defined and stable directory structure.
- Manage resource paths in the build configuration.
- Avoid absolute paths that depend on a developer's machine.
- Configure search paths explicitly in CI.
- Use unique names for resources belonging to different libraries.

Name collisions between files in multiple search paths should also be avoided, since the compiler might select a different resource than the one expected.

### **Security of Embedded Resources**

Using `#embed` does not mean that resource contents are secure.

In fact, embedded data provides the program with exactly the same contents as the original file, and no automatic validation of its structure or meaning is performed.

For example, if a binary file contains malicious data or an invalid structure, that data may still be passed to the application's decoder or parser after embedding.

To reduce security risks, the following practices should be followed:

- Obtain resources from trusted sources.
- Verify file hashes during the build process.
- Validate digital signatures when necessary.
- Limit resource sizes.
- Validate data before using it with a parser or decoder.
- Avoid placing sensitive secrets in the executable.
- Detect unexpected resource changes in CI.

### **Validating Binary Data**

The `#embed` feature only converts bytes into integer literals.

For example, if a file is expected to contain a specific header, the standard does not guarantee that the header is valid.

Therefore, data-structure validation must be performed at the appropriate layer.

For example:

```cpp
#include <cstddef>

constexpr unsigned char image_data[] = {
    #embed "assets/image.png"
};

static_assert(sizeof(image_data) >= 8,
              "Image resource is too small");

static_assert(
    image_data[0] == 0x89 &&
    image_data[1] == 0x50 &&
    image_data[2] == 0x4E &&
    image_data[3] == 0x47,
    "Invalid PNG signature"
);
```

In this example, part of the standard PNG signature is checked.

This check is not sufficient to identify every valid PNG file, but it demonstrates how embedded data can be used for initial compile-time validation.

More complete validation requires checking the file's internal structure, chunk lengths, checksums, and format-specific restrictions.

### **Impact on Executable Size**

One of the most important considerations when using `#embed` is the size of the program's output.

If a 10 MB file is embedded in a program, its data must be present in the final output or its associated sections, unless the compiler and linker can remove it through optimization or because the data is unused.

Consequently, using `#embed` for very large resources can increase:

- Executable or library size.
- The size of generated object files.
- Application distribution size.
- Memory consumption when the program is loaded.
- Build and linking costs.

However, this increase is not always exactly equal to the original file size, since alignment, padding, sections, and the binary format's structure also have an effect.

### **Impact on Compilation Time**

One of the main motivations behind this feature's design was to reduce problems associated with traditional embedding methods.

When large arrays of integer literals are generated, the compiler must process a large number of tokens and initializer-related nodes.

For example, converting a multi-megabyte file into millions of numbers in a header can increase memory consumption and parsing time.

The `#embed` feature allows the compiler to read a resource directly from the translation environment and avoid some of the costs associated with generating and processing large source files.

However, it should not be concluded that `#embed` is faster than every other method in all circumstances.

Actual performance depends on:

- Compiler implementation.
- Resource size.
- Number of times the resource is used.
- How the data is stored in the object file.
- Linker capabilities.
- Build-system structure.

### **Creating Reproducible Builds**

To produce reproducible builds, compilation output must be repeatable when the same inputs and a controlled environment are used.

When using `#embed`, resource contents become part of the translation input.

Therefore, if a resource changes, the program's output may also change, even if the source code remains unchanged.

To improve reproducibility:

- Track resource versions in version control.
- Verify file hashes during the build process.
- Avoid generated files with nondeterministic contents.
- Keep resource search paths and compiler versions fixed.
- Remove temporary files and dependencies outside the project's control.
- Keep the CI environment consistent with the development environment.

An important point is that `#embed` does not guarantee reproducible builds by itself. It only provides a standardized mechanism for including resources in the translation process.

## **Limitations and Common Mistakes**

### **Misconceptions About Null Termination**

One common mistake is assuming that `#embed` automatically converts text data into a string.

This directive only generates a sequence of numeric values and does not add a null terminator.

For example:

```cpp
constexpr unsigned char text[] = {
    #embed "message.txt"
};
```

This array is not necessarily null-terminated.

If the program requires a null terminator, it must be added explicitly:

```cpp
constexpr unsigned char text[] = {
    #embed "message.txt" suffix(,)
    0
};
```

### **Incorrect Use of&#x20;**`limit`

The `limit` parameter specifies the maximum number of bytes, not the exact resource size.

For example:

```cpp
constexpr unsigned char data[128] = {
    #embed "data.bin" limit(128)
};
```

This code is valid only when the number of generated values can initialize the array correctly. In this example, if the file contains fewer than 128 bytes, the remaining elements are zero-initialized.

Therefore, the difference between the destination array's size and the actual number of resource bytes must be taken into account.

### **Incorrect Assumptions About Encoding**

The output of `#embed` is not converted into any particular encoding.

For example, if a file contains UTF-8 data, the output still consists of UTF-8 bytes.

Similarly, if a file contains UTF-16 data or another binary format, the compiler does not convert it into UTF-8 or any other encoding.

Therefore, decoding the data is the application's responsibility.

### **Confusing a Resource with a Header File**

Despite their similar syntax, `#embed` is not a replacement for `#include`.

Using `#embed` to include ordinary headers or C++ declarations is not its intended purpose.

Conversely, using `#include` to include raw binary files can cause preprocessing problems.

Each directive should be used for its intended purpose.

### **Ignoring Compiler Limitations**

A project may build correctly with a particular compiler but fail with another because of missing support or differences in resource search paths.

To prevent this problem, compiler support should be checked in CI, and required compiler versions should be documented explicitly in the project.

### **Excessive Use of Embedding**

Embedding every project file into an executable is not always a good decision.

For example, the following files are generally suitable candidates for embedding:

- Small icons.
- Fixed and limited data.
- Public certificates required by the application.
- Small shaders.
- Constant tables and firmware data.

However, the following files are generally better managed as external resources:

- Large video files.
- Large audio libraries.
- Files that users can edit.
- Data that changes frequently.
- Resources that must be updated without rebuilding the application.

The appropriate choice should be based on size, lifetime, update requirements, and deployment constraints.

## **Compiler Support**

### **GCC Support**

The GCC compiler supports the `#embed` feature starting with version 15 in C++26 mode.

To enable C++26 mode, the following command can be used:

```bash
g++ -std=c++26 -c main.cpp
```

To specify a resource search path, the following option can also be used:

```bash
g++ -std=c++26 --embed-dir=assets -c main.cpp
```

The support status of this feature can be checked in the official [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com) documentation.

### **Clang Support**

According to the official Clang support table, the `#embed` feature is supported starting with Clang 24.

The following command can be used to access this feature:

```bash
clang++ -std=c++26 -c main.cpp
```

Support status can also be checked in [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com) and the LLVM project's release notes.

### **MSVC Support**

According to information published for 2026, native MSVC support for `#embed` was not yet available.

Therefore, if a project depends on this feature, compiler support should be checked in the build environment. Enabling C++26 mode alone should not be assumed to make MSVC accept the directive.

The [MSVC #embed support report](https://github.com/microsoft/vscode-cpptools/issues/13705?utm_source=chatgpt.com) can be used to follow the status of this feature.

### **Compiler Support Comparison**

| Compiler | Support status                                | Notes                            |
| -------- | --------------------------------------------- | -------------------------------- |
| GCC      | Starting with version 15                      | Supported in C++26 mode          |
| Clang    | Starting with version 24                      | Supported in C++26 mode          |
| MSVC     | No native support in the information reviewed | Newer versions should be checked |

Note that support for `#embed` does not necessarily mean complete support for all C++26 features.

Newer compiler versions may also include fixes and improvements to their implementations of this feature.

## **Comparison with Traditional Embedding Methods**

### **Comparison with Header Generation**

One common method used before the introduction of `#embed` was to use tools such as `xxd` to convert a binary file into a header containing a numeric array.

For example, an external tool could convert a binary file into code similar to the following:

```cpp
constexpr unsigned char resource[] = {
    0x10, 0x20, 0x30, 0x40
};
```

This method is still usable, but it requires managing a header-generation step.

In contrast, `#embed` includes the original file directly in the translation process.

| Feature                           | Header generation         | `#embed`                 |
| --------------------------------- | ------------------------- | ------------------------ |
| Need for an external tool         | Usually yes               | No                       |
| Need for a generated file         | Yes                       | No                       |
| Need for an additional build step | Usually yes               | Usually no               |
| Standardized syntax               | Depends on generated code | C++26                    |
| Resource management               | Through a generator       | Through the preprocessor |
| Suitable for binary data          | Yes                       | Yes                      |

### **Comparison with Linkers and Assemblers**

Another method used in professional projects is to include a binary file directly in an object file through linker or assembler capabilities.

For example, the `.incbin` directive is used for this purpose in some GNU Assembler environments.

This method provides greater control over how data is placed in specific sections.

However, it is usually dependent on a particular architecture, assembler, or linker.

In contrast, `#embed` is part of the C++ language, and its output can be used in translation and optimization like ordinary program data.

Therefore:

- For ordinary, portable resources, `#embed` is a suitable choice.
- For precise control over sections, addresses, and memory layout, linker-based methods may be more appropriate.
- For resources that change at runtime, loading external files is generally a better choice.

## **Design Considerations for Professional Projects**

### **Choosing the Appropriate Data Type**

For storing binary data, `unsigned char` is generally a suitable choice.

If a project requires exact 8-bit octets, the value of `CHAR_BIT` should be checked.

The data type should also be compatible with the target API.

### **Separating Resources from the API**

It is preferable not to expose embedding details directly throughout every part of an application.

The resource can be kept in an internal section, with a clearly defined API provided for accessing the data.

For example:

```cpp
#include <cstddef>

namespace resources {

constexpr unsigned char icon_data[] = {
    #embed "assets/icon.png"
};

constexpr const unsigned char* icon() noexcept {
    return icon_data;
}

constexpr std::size_t icon_size() noexcept {
    return sizeof(icon_data);
}

}
```

With this design, other parts of the application use a defined resource API instead of depending directly on file-specific details.

### **Version Control and Resource Changes**

Embedded files should be treated like source code and included in the project's version-control and review processes.

For sensitive projects, checking hashes and recording resource versions can help prevent unwanted changes.

It is also preferable to make resource changes visible and reviewable in pull requests.

### **Managing Large Resources**

For large resources, the costs associated with memory, compilation time, and output size should be evaluated before using `#embed`.

In some cases, it may be better to store data in an external file, a shared library, or a separate resource package.

Embedding should not be chosen solely because its syntax is simpler.

## **Summary**

The `#embed` feature in C++26 provides a standardized way to include binary data in a program during translation.

By converting resource contents into a sequence of integer literals, this feature reduces the need for many indirect methods and custom tools used to generate binary arrays.

The main features of this capability include:

- Direct inclusion of binary resources.
- Support for specifying resource names using `<>` and `""`.
- The ability to use macro expansion.
- Control over the number of bytes through `limit`.
- Addition of conditional tokens through `prefix` and `suffix`.
- Management of empty resources through `if_empty`.
- Resource-status checking through `__has_embed`.
- The ability to use data in array initializers and standard containers.
- A standardized foundation for improved interaction with build systems.

Despite these advantages, `#embed` is not a suitable replacement for every resource-management method.

In projects where data is small, static, and part of the program's final output, this feature can be a simple and effective choice.

However, for large, changeable, or runtime-dependent resources, the costs of embedding and alternative approaches should also be considered.

Ultimately, `#embed` is an important step toward standardizing how binary resources are used in C++, and it can simplify the architecture of projects that depend on fixed external resources.

## **References**

### **WG21 Standardization Papers**

\- [**P1967R14 — #embed: a scannable, tooling-friendly binary resource inclusion mechanism**](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p1967r14.html?utm_source=chatgpt.com)

The main standardization paper for `#embed`, explaining its design motivation, syntax, parameters, implementation considerations, and proposed standard wording.

### **Standard and Language Reference Documentation**

- [cppreference — Resource Inclusion](https://en.cppreference.com/w/cpp/preprocessor/embed?utm_source=chatgpt.com)

  A reference for the syntax, parameters, `__has_embed` behavior, and practical examples.
- [GCC — C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)

  Official documentation on the implementation status of C++ standard features in GCC.
- [Clang — C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)

  Official documentation on the implementation status of C++ standard features in Clang.

### **Additional Documentation**

- [P1967R14 — Implementation Experience and Design](https://thephd.dev/_vendor/future_cxx/papers/d1967.html?utm_source=chatgpt.com)

  Additional explanations of the design motivation, performance, limitations of older approaches, and implementation experience.
- [WG21 — C++ Standards Committee](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)

  The official reference for the activities and documentation of the C++ standardization committee.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>