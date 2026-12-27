<div align="center">

[🇺🇸 English](./static-assert-dynamic-messages.md) | [🇮🇷 فارسی](../../fa/cpp26/static-assert-dynamic-messages.md)

</div>

---

# **User-Generated static_assert Messages in C++26**

## **Introduction**

One of the important C++26 improvements to the developer experience is the ability to generate compile-time diagnostic messages for the `static_assert` declaration. This capability was introduced through the standardization proposal **P2741R3 – User-generated static_assert messages** and removes the previous restriction that required the message to be a fixed string literal.

Before this change, the second argument of `static_assert` had to be a specific, fixed string in the source code:

```cpp
template <typename T>
struct Container {
    static_assert(
        sizeof(T) <= 64,
        "Type is too large"
    );
};
```

This approach works well for simple checks, but it has significant limitations in generic libraries and complex template code.

For example, suppose a template library needs to report the actual size of a type, a template parameter value, or an invalid index in its diagnostic message. With the traditional model, generating such a message directly at compile time was not possible.

As a result, developers generally had to settle for generic messages:

```cpp
static_assert(
    sizeof(T) <= MaxSize,
    "Type exceeds maximum size"
);
```

This message does not explain:

- Which type caused the assertion to fail.
- What the actual size of the type is.
- What the maximum allowed size is.
- How much the actual value differs from the expected value.

C++26 allows a `static_assert` message to be provided through a constant expression with a string-like interface. This makes it possible to include type-dependent and value-dependent information in diagnostic messages.

For example, using a compile-time formatting facility, a message could conceptually be generated as follows:

```cpp
static_assert(
    sizeof(T) <= MaxSize,
    std::format(
        "Type size is {}, maximum allowed size is {}",
        sizeof(T),
        MaxSize
    )
);
```

The important distinction is that `P2741R3` does not introduce a new formatting API. Instead, it allows `static_assert` to accept string-like messages generated at compile time.

This capability has been adopted into the C++26 Working Draft. It should be distinguished from library facilities such as `std::format`.

## **The Problem and Design Motivation**

### **Limitations of Fixed Messages in Previous C++ Versions**

Since its introduction in C++11, `static_assert` has provided a mechanism for checking conditions that must hold at compile time.

Its traditional syntax is:

```cpp
static_assert(condition, "Error message");
```

Before C++26, the second argument had to be an unevaluated string according to the language rules. In practice, the most common and expected form was a string literal.

This restriction is not a major problem in ordinary application code, but it becomes an obstacle in several areas:

- Template-heavy libraries.
- Generic container implementations.
- Metaprogramming libraries.
- Compile-time numeric validation.
- Type traits and concepts.
- APIs that need to produce diagnostics based on template arguments.

For example, suppose a function needs to compare a type's size against an expected value:

```cpp
template <typename T, std::size_t Expected>
constexpr bool ensure_size() {
    static_assert(
        sizeof(T) == Expected,
        "Unexpected type size"
    );

    return true;
}
```

If the condition fails, the diagnostic only displays a generic message.

However, the information needed to generate a more useful message, such as `sizeof(T)` and `Expected`, is already available to the compiler.

### **Traditional Workarounds and Their Problems**

Before this feature was introduced, developers used several alternative approaches.

**Using Macro Stringification**

In limited cases, macro stringification can convert token sequences into strings:

```cpp
#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

static_assert(
    sizeof(int) == 8,
    STRINGIFY(int)
);
```

This technique only converts the textual representation of tokens into a string. It cannot evaluate a constant expression and convert its resulting value into a string.

**Encoding Information in Template Arguments**

Another approach is to place information in template parameters so that the compiler may display their values when reporting an error.

```cpp
template <std::size_t Actual, std::size_t Expected>
struct SizeCheck {
    static_assert(
        Actual == Expected,
        "Size mismatch"
    );
};

SizeCheck<4, 8> check;
```

In this case, the compiler may display `4` and `8` in additional diagnostic messages. However, this behavior is not a substitute for a user-controlled diagnostic message, and its output format depends on the compiler.

**Using Compile-Time Formatting Tools**

Libraries such as `fmt` provide facilities for generating strings at compile time. However, before P2741R3, the output of such tools could not be used directly as a `static_assert` message.

The new approach separates two responsibilities:

- Message generation at compile time, which can be performed by tools and libraries.
- Acceptance of the generated message by the language in `static_assert`, which is the responsibility of the new language feature.

This separation is one of the important design decisions behind P2741R3.

## **The New Message Model in C++26**

### **The Updated static_assert Syntax**

In C++26, `static_assert` has two primary forms:

```cpp
static_assert(condition);

static_assert(condition, message);
```

The first form checks a condition without providing a custom message.

The second form can now accept either the traditional unevaluated string or an expression with a string-like interface.

The relevant grammar introduces the concept of `static_assert-message`:

```cpp
static_assert-message:
    unevaluated-string
    conditional-expression
```

Consequently, the second argument is no longer restricted to a string literal.

For example, a `constexpr std::string_view` can be used:

```cpp
#include <string_view>

constexpr std::string_view message =
    "The specified type is not supported";

static_assert(
    sizeof(int) == 4,
    message
);
```

This example is compatible with the new message model. However, because the assertion succeeds, the message does not need to be produced as a diagnostic.

### **Compile-Time Message Object Requirements**

An important aspect of P2741R3 is that the standard does not restrict messages to a particular type such as `std::string` or `std::string_view`.

Instead, it defines a minimal interface for a message object.

A compatible message expression must provide the following two operations:

- A `size()` member function whose result is implicitly convertible to `std::size_t`.
- A `data()` member function whose result is implicitly convertible to `const char*`.

Additionally, the referenced data must satisfy the constant-evaluation requirements specified by the standard.

In simplified form, the expected interface looks like this:

```cpp
struct DiagnosticMessage {
    constexpr std::size_t size() const {
        return 12;
    }

    constexpr const char* data() const {
        return "Invalid type";
    }
};
```

The object can then be used as a message:

```cpp
static_assert(
    sizeof(int) == 4,
    DiagnosticMessage{}
);
```

Because the condition succeeds, no diagnostic message is produced, and the message-extraction requirements are not exercised in this case.

The important point is that merely providing `size()` and `data()` is not sufficient. When the assertion fails, the results of these functions and the referenced data must satisfy the relevant constant-expression requirements.

### **Understanding the size() and data() Requirements**

When a `static_assert` fails, the standard specifies the following requirements for extracting the message:

- The result of `M.size()` must be a converted constant expression of type `std::size_t`.
- The result of `M.data()`, after conversion to `const char*`, must be a core constant expression.
- Every character code unit in the range `[data(), data() + size())` must be an integral constant expression.
- The message consists of exactly `size()` code units.

Consequently, the message is not automatically extracted by scanning for a null terminator. Its length is determined directly by `size()`.

This is an important design distinction because a message can contain data that is not necessarily terminated by a null character.

For example:

```cpp
#include <cstddef>

struct DiagnosticMessage {
    constexpr std::size_t size() const {
        return 5;
    }

    constexpr const char* data() const {
        return "Hello";
    }
};

static_assert(
    sizeof(int) == 4,
    DiagnosticMessage{}
);
```

In this example, the message contains exactly five code units.

Therefore, `size()` specifies the message length, while `data()` provides the beginning of the character sequence.

### **String-Like Objects Versus Null-Terminated Strings**

One of the design decisions in P2741R3 is to use the `size()` and `data()` model instead of relying on null-terminated strings.

With a null-terminated string, determining the end of the string requires scanning the data until a `'\0'` character is encountered.

In the new model, the length is provided explicitly.

This design offers several advantages:

- No need to search for a null character.
- Ability to use `std::string_view`.
- Ability to represent a substring of a character array.
- Support for custom string types.
- No dependency on a particular string implementation.

However, this does not mean that every range can be used directly.

The message type must provide the expected interface, and its data must satisfy the constant-evaluation requirements.

### **Generating Messages with constexpr and consteval**

This feature does not mean that the compiler automatically converts the required information into a string.

The responsibility for constructing the message remains with the programmer or a compile-time library.

Several mechanisms can be used to generate messages:

- `constexpr` functions.
- `consteval` functions.
- `std::string_view`.
- `std::array`.
- Custom fixed-size string types.
- Compile-time string concatenation.
- Compile-time formatting libraries.

The distinction between `constexpr` and `consteval` is also important here.

A `constexpr` function can be evaluated at compile time or runtime, depending on the context. A `consteval` function, however, must be evaluated at compile time when invoked through an immediate invocation.

Therefore, `consteval` can be an appropriate choice when generating messages that must be constructed at compile time.

The following example demonstrates a simple message object:

```cpp
#include <cstddef>

template <std::size_t N>
struct FixedMessage {
    char buffer[N];

    constexpr std::size_t size() const {
        return N - 1;
    }

    constexpr const char* data() const {
        return buffer;
    }
};

consteval auto make_message() {
    return FixedMessage<19>{
        "Invalid dimension"
    };
}

static_assert(
    sizeof(int) == 8,
    make_message()
);
```

In this example, the message is generated at compile time, and the resulting object provides the required interface.

Using a dedicated message type also makes it possible to extend the implementation with concatenation, numeric conversion, and more sophisticated diagnostic generation.

### **Converting Message Data into Diagnostic Text**

It is important to distinguish between generating a message object and displaying the final diagnostic text.

The overall process can be represented as follows:

**Compile-Time Expression**

The expression that generates the message

**Message Object**

An object providing size() and data()

**Constant Evaluation**

Extracting the valid length and contents

**Diagnostic Text**

The text made available to the compiler for reporting the error

The language specifies the requirements for extracting the text. However, the final diagnostic format, formatting details, and even the display of certain special characters may depend on the compiler.

Therefore, identical output should not be expected from every compiler.

## **Generating Template-Dependent Messages**

### **Displaying Template Parameter Values in Diagnostics**

One of the primary applications of this feature is generating messages that depend on template arguments.

In generic libraries, many restrictions can only be evaluated after template instantiation.

For example, a library may support only types whose sizes do not exceed a particular limit.

With the traditional approach, the diagnostic message was fixed:

```cpp
template <typename T>
struct SmallObject {
    static_assert(
        sizeof(T) <= 8,
        "Object is too large"
    );
};
```

With the new model, the actual size can be included in the message.

To achieve this, we first need a utility that converts a number into a string.

The following example implements a compile-time message builder for non-negative integers:

```cpp
#include <array>
#include <cstddef>
#include <string_view>

template <std::size_t N>
struct NumericMessage {
    std::array<char, N> buffer;
    std::size_t length;

    constexpr std::size_t size() const {
        return length;
    }

    constexpr const char* data() const {
        return buffer.data();
    }
};

consteval auto make_size_message(
    std::size_t actual,
    std::size_t expected
) {
    std::array<char, 64> buffer{};
    std::size_t pos = 0;

    constexpr std::string_view prefix = "Actual: ";
    constexpr std::string_view middle = ", Expected: ";

    for (char c : prefix) {
        buffer[pos++] = c;
    }

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(actual);

    for (char c : middle) {
        buffer[pos++] = c;
    }

    append_number(expected);

    return NumericMessage<64>{buffer, pos};
}

template <typename T, std::size_t Expected>
struct SmallObject {
    static_assert(
        sizeof(T) <= Expected,
        make_size_message(sizeof(T), Expected)
    );
};
```

In this example, `make_size_message` converts numeric information into a character array at compile time.

If the type exceeds the size limit, the generated diagnostic can contain both the actual and expected values.

For example:

```cpp
struct LargeType {
    char data[32];
};

SmallObject<LargeType, 16> object;
```

The expected logical message is:

```plaintext
Actual: 32, Expected: 16
```

Note that this example uses a separate builder. P2741R3 does not introduce a standard function for converting numbers into strings.

Additionally, the buffer must be large enough for the longest possible message. A more general implementation should calculate its required capacity based on the lengths of its input data.

### **Building Concepts and Constraints with More Informative Diagnostics**

The new feature can improve the experience of using generic libraries alongside concepts and constraints.

However, an important distinction must be made:

`static_assert`**&#x20;is not a replacement for constraint diagnostics.**

Introduced in C++20, concepts provide a mechanism for defining semantic requirements on template parameters.

For example:

```cpp
#include <concepts>
#include <type_traits>

template <typename T>
concept Numeric =
    std::integral<T> ||
    std::floating_point<T>;
```

An API can then be constrained using this concept:

```cpp
template <Numeric T>
void process(T value);
```

If a type does not satisfy the constraint, the template cannot be used because its constraints are not satisfied.

However, the compiler generates the constraint diagnostic. `static_assert` does not automatically replace that mechanism.

One suitable approach is to use `static_assert` inside a template implementation to provide an additional explanation:

```cpp
#include <concepts>
#include <type_traits>

template <typename T>
void process(T value) {
    constexpr bool supported =
        std::integral<T> ||
        std::floating_point<T>;

    static_assert(
        supported,
        "process requires an integral or floating-point type"
    );

    if constexpr (supported) {
        // Process supported values
    }
}
```

In this example, the template declaration itself is not directly constrained. Therefore, the function can be instantiated for different types, and the assertion is responsible for reporting the restriction.

If the goal is to design a constrained API, concepts should be preferred.

If the goal is to provide an additional diagnostic after selecting an implementation path, `static_assert` is appropriate.

### **Combining Diagnostic Messages with Reflection**

One important area for this feature is its combination with reflection.

P2741R3 was designed with the idea that other language capabilities, such as reflection, could provide additional information for constructing diagnostics.

For example, imagine a library that wants to include the name of an unsupported type in its diagnostic:

```plaintext
Unsupported type: CustomWidget
```

With the traditional model, extracting a type's name in a portable and standardized way was not straightforward.

Reflection can provide structured access to type information.

C++26 also introduces new reflection capabilities. However, reflection APIs and their details must be evaluated according to the final standard and the features actually implemented by a compiler.

An important point is that P2741R3 does not depend on reflection and can be used independently.

Combining these two capabilities can be useful for:

- Generating messages containing type names.
- Reporting invalid members of a struct.
- Explaining why a type is incompatible with an interface.
- Displaying information about enumerations.
- Generating diagnostics for DSLs and code generators.

### **Compile-Time Computation for Message Generation**

In metaprogramming, a diagnostic message may sometimes depend on the result of several computations.

For example, a compile-time algorithm may calculate an index and then compare it against an allowed range.

In such cases, the computation can be separated from message generation:

```cpp
constexpr std::size_t calculate_limit(
    std::size_t count
) {
    return count * 2;
}
```

The result can then be passed to a message builder.

This separation allows the computational logic to remain independent of how the diagnostic is formatted.

For large libraries, it is advisable to implement diagnostic generation in a separate utility so that messages can be reused.

## **Language Rules and Limitations**

### **Constant-Evaluation Requirements**

The most important limitation of this feature is its dependence on constant evaluation.

A `static_assert` message must be generated from an expression that can satisfy the required compile-time evaluation rules.

For example, the following code is unsuitable for generating a dynamic message:

```cpp
#include <string>

std::string runtime_message() {
    return "Invalid configuration";
}

static_assert(
    sizeof(int) == 8,
    runtime_message()
);
```

The problem is that `runtime_message` is an ordinary runtime function, and its result cannot satisfy the compile-time message requirements.

Even if a function is declared `constexpr`, not every invocation is necessarily a valid constant expression in every context.

Therefore, simply adding `constexpr` to a function does not guarantee that its generated message is valid.

### **Message Evaluation and Template Instantiation**

One subtle aspect of P2741R3 is the distinction between instantiating the message expression and evaluating it.

Under this feature's design, the message-generating expression must be checked and, when necessary, instantiated according to the language rules. However, it is evaluated to extract the message text only when the assertion fails.

For example:

```cpp
#include <string_view>

template <auto N>
consteval std::string_view make_message() {
    return N ? "Valid" : "Invalid";
}

void test() {
    static_assert(
        true,
        make_message<false>()
    );
}
```

In this example, the `static_assert` condition is true, so the message expression is not evaluated to extract diagnostic text.

However, this does not mean that the expression is completely ignored.

For templates, the following situations must be distinguished:

- When checking the template definition, the message may remain unevaluated.
- During instantiation, the message expression must still be valid according to the language rules, even if the assertion ultimately succeeds.

This behavior prevents errors in diagnostic-generating code from remaining hidden.

Therefore, it should not be assumed that an invalid message builder will only be diagnosed when the assertion fails.

### **Type and Storage Limitations**

The new model is not tied to a specific type, but it has several structural requirements.

| Feature                                           | Status                                         |
| ------------------------------------------------- | ---------------------------------------------- |
| `std::string_view`                                | Supported when the requirements are satisfied  |
| Custom string type                                | Supported                                      |
| `std::array<char, N>` with the required interface | Supported                                      |
| Runtime `std::string`                             | Unsuitable for compile-time message generation |
| Non-contiguous range                              | Not directly supported                         |
| Null-terminated string without `size()`           | Insufficient by itself                         |
| `wchar_t`                                         | Not supported by P2741R3                       |
| `char16_t` and `char32_t`                         | Not supported by the proposal                  |

An important distinction is that `std::array<char, N>` alone is not a complete message object. The expected `size()` and `data()` member functions must also be available.

Additionally, the message length must be consistent with the valid range of the referenced data.

### **Unevaluated Strings Versus Message Objects**

The new model supports two message forms.

**Form 1: Unevaluated String**

```cpp
static_assert(
    sizeof(int) == 4,
    "Invalid integer size"
);
```

In this case, the text is treated as an unevaluated string.

**Form 2: String-Like Expression**

```cpp
#include <string_view>

constexpr std::string_view message =
    "Invalid integer size";

static_assert(
    sizeof(int) == 4,
    message
);
```

In this case, the message is an expression, and the rules for extracting its data apply.

These two forms look similar, but they are not identical in terms of language rules and message processing.

### **Encoding and Character Type Rules**

One important topic in the design of P2741R3 is message encoding.

The proposal supports messages using `char`, with their contents interpreted according to the ordinary literal encoding.

An important detail is that the final R3 proposal dropped support for `char8_t`. Therefore, it should not be treated as a guaranteed capability of this proposal.

The proposal also does not provide support for:

- `wchar_t`.
- `char16_t`.
- `char32_t`.

Consequently, if a message contains non-ASCII characters, the encoding used by the literals and the compiler's diagnostic-display behavior must be considered.

The standard also does not specify a completely uniform diagnostic-output encoding for all compilers.

As a result, the display of special characters may differ between compiler implementations.

For portable libraries, it is preferable to use diagnostic messages containing characters that can be represented in the ordinary literal encoding.

### **Limitations of std::format**

One of the motivating examples for P2741R3 is using `std::format` to generate more informative messages.

However, an essential point must be understood:

**P2741R3 does not make&#x20;**`std::format`**&#x20;constexpr.**

The proposal only enables `static_assert` to accept a compile-time-generated message object.

Therefore, the following code should not be considered portable C++26 without verifying the capabilities of the compiler and standard library being used:

```cpp
#include <format>

static_assert(
    sizeof(int) == 8,
    std::format(
        "Actual size: {}",
        sizeof(int)
    )
);
```

Compile-time formatting is a separate capability from P2741R3.

Third-party libraries such as `{fmt}` also provide compile-time formatting facilities, but their capabilities must be checked against the relevant library version and API.

For more portable examples, implementing a custom compile-time string builder is a safer choice.

## **Practical Examples**

### **Reporting Invalid Array Dimensions**

One suitable application of this feature is validating array and multidimensional structure dimensions.

Suppose a library creates matrices only when their dimensions are positive and the total number of elements does not exceed a specified limit.

In this situation, a fixed diagnostic message does not provide enough information.

A message builder can include the input dimensions in the diagnostic.

```cpp
#include <array>
#include <cstddef>
#include <string_view>

template <std::size_t Rows, std::size_t Cols>
consteval auto make_dimension_message() {
    constexpr std::string_view prefix = "Invalid dimensions";

    std::array<char, 64> buffer{};
    std::size_t pos = 0;

    for (char c : prefix) {
        buffer[pos++] = c;
    }

    buffer[pos++] = ':';
    buffer[pos++] = ' ';

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(Rows);

    buffer[pos++] = 'x';

    append_number(Cols);

    struct Message {
        std::array<char, 64> buffer;
        std::size_t length;

        constexpr std::size_t size() const {
            return length;
        }

        constexpr const char* data() const {
            return buffer.data();
        }
    };

    return Message{buffer, pos};
}

template <std::size_t Rows, std::size_t Cols>
struct Matrix {
    static_assert(
        Rows > 0 && Cols > 0,
        make_dimension_message<Rows, Cols>()
    );

    static constexpr std::size_t element_count =
        Rows * Cols;

    std::array<int, element_count> elements{};
};
```

In this example, the message is generated from the template parameter values.

For example:

```cpp
Matrix<0, 5> invalid_matrix;
```

The expected message is:

```plaintext
Invalid dimensions: 0x5
```

An important design consideration is that integer overflow in the `Rows * Cols` calculation must also be considered.

For example, if the dimensions are very large, calculating the number of elements may exceed the range of `std::size_t`.

Therefore, a real library should check the following condition before performing the multiplication:

```cpp
Cols == 0 || Rows <= MaxSize / Cols
```

This prevents an invalid calculation.

### **Reporting Invalid Indices**

Another important application is reporting out-of-range indices.

Suppose a library uses template parameters for compile-time access to tuple or array elements.

When an index is invalid, it is useful to display both the requested value and the valid range in the diagnostic.

```cpp
#include <cstddef>
#include <array>

template <std::size_t Index, std::size_t Count>
consteval auto make_index_message() {
    std::array<char, 48> buffer{};
    std::size_t pos = 0;

    constexpr char prefix[] = "Invalid index: ";

    for (char c : prefix) {
        if (c == '\0') {
            break;
        }

        buffer[pos++] = c;
    }

    auto append_number = [&](std::size_t value) {
        char digits[20]{};
        std::size_t count = 0;

        do {
            digits[count++] =
                static_cast<char>('0' + value % 10);
            value /= 10;
        } while (value != 0);

        while (count > 0) {
            buffer[pos++] = digits[--count];
        }
    };

    append_number(Index);

    constexpr char middle[] = ", count: ";

    for (char c : middle) {
        if (c == '\0') {
            break;
        }

        buffer[pos++] = c;
    }

    append_number(Count);

    struct Message {
        std::array<char, 48> buffer;
        std::size_t length;

        constexpr std::size_t size() const {
            return length;
        }

        constexpr const char* data() const {
            return buffer.data();
        }
    };

    return Message{buffer, pos};
}

template <std::size_t Index, std::size_t Count>
struct StaticIndex {
    static_assert(
        Index < Count,
        make_index_message<Index, Count>()
    );
};
```

For example:

```cpp
StaticIndex<10, 5> invalid_index;
```

The expected message is:

```plaintext
Invalid index: 10, count: 5
```

This type of diagnostic is useful for libraries that perform compile-time indexing.

However, if the index is determined at runtime, `static_assert` is not the appropriate validation mechanism because it only checks conditions that can be evaluated at compile time.

### **Explaining Failed Type Requirements**

In generic libraries, it is sometimes necessary to explain why a type is incompatible with a particular API.

For example, a serializer may accept only types that provide a specific operation.

In C++20, this requirement can be expressed using concepts:

```cpp
#include <concepts>

template <typename T>
concept Serializable =
    requires(const T& value) {
        { value.serialize() } -> std::convertible_to<bool>;
    };
```

If we want to provide an additional message in the implementation, we can use `static_assert`:

```cpp
template <typename T>
constexpr void serialize_object(const T& object) {
    constexpr bool has_serialize =
        requires(const T& value) {
            { value.serialize() } ->
                std::convertible_to<bool>;
        };

    static_assert(
        has_serialize,
        "Type must provide serialize() returning a bool-compatible value"
    );

    if constexpr (has_serialize) {
        object.serialize();
    }
}
```

In this design, `if constexpr` prevents the invalid implementation path from being instantiated.

This is important because if an invalid operation is performed directly on a type after a failed `static_assert`, the compiler may report additional errors alongside the intended message.

In a more advanced implementation, additional information could be included in the message, such as:

- The type name.
- The actual return type.
- The expected type.
- The required operation name.
- The reason for interface incompatibility.

Reflection can also be used to extract the actual type name, provided that the standardized capabilities and APIs required by the implementation are available.

### **Generating Value-Dependent Diagnostics**

Sometimes the problem is not related to the type itself, but to the value of a template parameter.

For example, a library may accept only powers of two.

```cpp
#include <cstddef>

constexpr bool is_power_of_two(std::size_t value) {
    return value != 0 &&
           (value & (value - 1)) == 0;
}

template <std::size_t Alignment>
struct AlignedStorage {
    static_assert(
        is_power_of_two(Alignment),
        "Alignment must be a non-zero power of two"
    );

    alignas(Alignment) char storage[Alignment];
};
```

In this example, the message is fixed, but the condition depends on the value of a template parameter.

With the new capability, the invalid value can also be included in the message.

For this purpose, the same compile-time integer-formatting approach can be reused:

```cpp
template <std::size_t Alignment>
struct AlignedStorage {
    static_assert(
        is_power_of_two(Alignment),
        make_size_message(Alignment, 16)
    );

    alignas(Alignment) char storage[Alignment];
};
```

This example demonstrates how a message builder can receive value-dependent information. However, the text produced by `make_size_message` is only a demonstration of reporting a value; the expression `Expected: 16` is not an actual requirement of the algorithm.

In a real implementation, the message should be designed to reflect the relevant restriction.

### **Generating Type- and Value-Dependent Diagnostics**

In more advanced cases, both types and values can be used in the same diagnostic.

For example, a library may accept only types whose sizes match a specified value.

```cpp
template <typename T, std::size_t Expected>
struct TypeSizeValidator {
    static_assert(
        sizeof(T) == Expected,
        make_size_message(sizeof(T), Expected)
    );
};
```

In this example:

- `T` is the type being checked.
- `Expected` is the expected value.
- `sizeof(T)` calculates the actual value.
- The message builder displays the difference between the actual and expected values.

Reflection could also be used to include the actual name of `T`.

This pattern is useful in serialization libraries, memory management, SIMD, and low-level programming.

## **Designing Diagnostic Libraries**

### **Separating Message Generation Logic**

In a professional library, diagnostic generation should preferably be implemented separately from the main template logic.

For example, instead of repeating integer-to-string conversion in every template, a library can provide a collection of utilities:

```cpp
namespace diagnostics {

template <typename T>
constexpr auto make_type_error();

constexpr auto make_index_error(
    std::size_t index,
    std::size_t count
);

constexpr auto make_size_error(
    std::size_t actual,
    std::size_t expected
);

}
```

This structure offers several advantages:

- Less duplicated code.
- Consistent diagnostic messages.
- Easier library maintenance.
- Reusable message builders.
- Separation of validation logic from diagnostic formatting.

### **Designing a Fixed-Size String**

One useful pattern is implementing a fixed-size string type.

Such a type can provide the following capabilities:

- Storing strings in `std::array`.
- Maintaining the actual text length.
- Compile-time concatenation.
- Integer-to-string conversion.
- Adding prefixes and suffixes.
- Producing output suitable for `static_assert`.

A simple example:

```cpp
#include <array>
#include <cstddef>

template <std::size_t N>
struct FixedString {
    char value[N]{};

    constexpr FixedString(const char (&text)[N]) {
        for (std::size_t i = 0; i < N; ++i) {
            value[i] = text[i];
        }
    }

    constexpr std::size_t size() const {
        return N - 1;
    }

    constexpr const char* data() const {
        return value;
    }
};

template <std::size_t N>
FixedString(const char (&)[N]) -> FixedString<N>;

constexpr FixedString message{"Unsupported operation"};

static_assert(
    sizeof(int) == 4,
    message
);
```

This pattern can serve as the foundation for a compile-time string library.

Note that this implementation only stores a fixed string. It does not yet support concatenation or numeric conversion.

### **Managing Compile-Time Costs**

Generating complex messages can increase the cost of constant evaluation.

In libraries with many template instantiations, this overhead may become significant.

To avoid unnecessarily increasing compilation time, consider the following recommendations:

- Generate messages only when necessary.
- Avoid repeated calculations.
- Keep message builders simple and predictable.
- Avoid unnecessary recursive metaprogramming.
- Choose string capacities as precisely as possible.
- Do not include unnecessary information in diagnostics.

P2741R3 also discusses recursion. If message generation depends on deeply nested chains of `static_assert` evaluations, compiler implementation limits may prevent evaluation from completing.

Therefore, diagnostic generation should also be designed with computational depth in mind.

## **Common Mistakes and Important Considerations**

### **Incorrect Message Object Implementations**

A common mistake is assuming that every object with `size()` and `data()` is suitable for `static_assert`.

In practice, both functions must be usable in the required constant-evaluation context, and the referenced data must also remain valid during compile-time evaluation.

For example, using memory that is only valid at runtime cannot produce a valid compile-time diagnostic message.

### **Incorrect Message Length Calculation**

The value returned by `size()` must represent the actual message length in code units.

If the length exceeds the range of valid referenced data, message extraction will be invalid.

It should also not be assumed that `size()` must include a null terminator. It must specify exactly the length of the text that should be extracted as the message.

### **Using Runtime Functions**

A function that depends on runtime resources is not suitable for generating a compile-time message.

For example, the following are generally incompatible with the requirements of this feature:

- `std::cin`.
- Runtime file operations.
- Dynamic memory operations that are not permitted in the relevant constant-evaluation context.
- Network input.
- Data that depends on the program's runtime state.

It is preferable to obtain all required information from template parameters, constant expressions, or compile-time computations.

### **Expecting Identical Compiler Output**

The standard specifies that the diagnostic should contain the message text, but the exact output format is not necessarily identical across compiler implementations.

Therefore, the complete diagnostic output should not be treated as a reliable interface for automated tools.

### **Using Overly Long Messages**

Long messages can make it more difficult to identify the actual cause of an error.

A diagnostic should contain information that directly helps developers resolve the problem.

For example, displaying the actual value and expected value is usually more useful than providing a lengthy generic explanation.

### **Using static_assert for Runtime Validation**

This feature remains limited to compile-time evaluation.

For runtime validation, mechanisms such as exceptions, error codes, or `std::expected` should be used.

Using `static_assert` to validate values that are only known during program execution is not an appropriate design.

## **Feature Test Macro and Compiler Compatibility**

### **Detecting Standard Support**

The following feature test macro can be used to check support for user-generated `static_assert` messages in C++26:

```cpp
#if defined(__cpp_static_assert) && \
    __cpp_static_assert >= 202306L

#define HAS_USER_GENERATED_STATIC_ASSERT 1

#else

#define HAS_USER_GENERATED_STATIC_ASSERT 0

#endif
```

The relevant values are:

| Feature Test Macro    | Value     | Standard |
| --------------------- | --------- | -------- |
| `__cpp_static_assert` | `200410L` | C++11    |
| `__cpp_static_assert` | `201411L` | C++17    |
| `__cpp_static_assert` | `202306L` | C++26    |

The value `202306L` indicates support for user-generated diagnostic messages.

### **Checking Implementation Status**

Because support for new language features can differ across compiler and standard library versions, the actual capability should be tested directly.

When using this feature, consider the following:

- Whether C++26 mode is enabled.
- The value of the feature test macro.
- Whether the compiler actually supports P2741R3.
- Whether the library provides the constant-evaluation capabilities required.
- The distinction between compiler support and standard library facilities.

The following resources can be used to track implementation progress:

- [P2741R3 implementation in Clang](https://reviews.llvm.org/?utm_source=chatgpt.com)
- [P2741R3 implementation in GCC](https://gcc.gnu.org/?utm_source=chatgpt.com)
- [cppreference – static_assert declaration](https://en.cppreference.com/w/cpp/language/static_assert?utm_source=chatgpt.com)

## **Comparison of the Traditional and New Models**

| Feature                              | Traditional Model               | New C++26 Model                      |
| ------------------------------------ | ------------------------------- | ------------------------------------ |
| String literal messages              | Supported                       | Supported                            |
| Compile-time-generated messages      | No direct support               | Supported                            |
| Using `std::string_view`             | No direct support               | Supported                            |
| Custom message types                 | Not supported                   | Supported                            |
| Displaying template parameter values | Not directly possible           | Possible                             |
| Converting numbers into text         | Requires alternative approaches | Possible with a compile-time builder |
| Constant evaluation of the message   | Not required                    | Required when the assertion fails    |
| Direct support for runtime strings   | Not supported                   | Not supported                        |

## **Recommended Applications in Professional Projects**

### **Generic Libraries**

In libraries that use complex templates, this feature can provide additional information about why a constraint or validation check failed.

For example, the actual type size, template parameter values, or allowed range can be included in the diagnostic.

### **Serialization Libraries**

Type and data-structure validation are important in serialization libraries.

Compile-time-generated messages can provide information about incompatible types, unsupported operations, or structural restrictions.

### **Compile-Time Parsing Libraries**

Libraries that parse strings, expressions, or configurations at compile time are among the most important potential users of this feature.

For example, a compile-time regex engine could provide information about an invalid pattern and the location of the problem.

This is one of the motivating use cases discussed in P2741R3.

### **Code Generation Libraries**

In code-generation tools, validating inputs and compile-time structures is important.

Using data-dependent messages can simplify debugging of DSLs and code generators.

### **Low-Level and Embedded Systems**

In embedded projects, memory constraints and type sizes are particularly important.

Actual values can be displayed in diagnostics when checking alignment, structure sizes, and memory restrictions.

## **The P2741R3 Standardization Proposal**

### **Document and Its Objective**

The proposal [P2741R3 – User-generated static_assert messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.html?utm_source=chatgpt.com) was authored by Corentin Jabot and published on June 16, 2023.

Its primary objective was to allow user-generated string-like objects to be used as the second argument of `static_assert`.

The proposal was selected at the 2023 Varna meeting and incorporated into the C++26 Working Draft.

### **Important Design Decisions**

The most important design decisions in this proposal include:

- Not restricting messages to a specific Standard Library type.
- Defining an interface based on `size()` and `data()`.
- Using constant evaluation to extract message contents.
- Supporting custom string types.
- Not introducing a new formatting API.
- Not requiring reflection.
- Not directly supporting non-contiguous ranges.
- Restricting the supported character types according to the proposed model.

### **Related Proposals**

This feature is part of a broader effort to improve compile-time diagnostics in C++.

Several related proposals include:

| Proposal | Subject                                                        |
| -------- | -------------------------------------------------------------- |
| P2741R3  | User-generated messages for `static_assert`                    |
| P2758    | Emitting diagnostic messages at compile time                   |
| P3423    | Extending user-generated messages to other language mechanisms |

An important distinction is that, after P2741R3 was accepted, P2758 removed the part concerning user-generated messages in `static_assert` and focused on other capabilities.

Additionally, P3423 explores extending this model to attributes such as `[[nodiscard]]` and `[[deprecated]]`, as well as `= delete` messages. However, this proposal should not be considered part of the functionality standardized by P2741R3.

## **Conclusion**

User-generated `static_assert` messages in C++26 are an important improvement for developers working with generic libraries and metaprogramming.

The main benefit is the removal of the fixed-message restriction and the ability to use compile-time-generated strings as diagnostic messages.

With this feature, information such as actual type sizes, template parameter values, invalid indices, and other compile-time-computed data can be included directly in error messages.

However, several important points must always be considered:

- The message must provide an interface based on `size()` and `data()`.
- Message data must satisfy the constant-evaluation requirements when the assertion fails.
- This feature does not introduce a string-formatting facility.
- `std::format` does not become a compile-time formatting API merely because of P2741R3.
- Generated messages must satisfy encoding and storage requirements.
- The final diagnostic format also depends on the compiler implementation.

From a software design perspective, the best use of this feature is when compile-time validation is accompanied by a precise and understandable diagnostic.

In particular, libraries that use templates, concepts, reflection, and compile-time computation can significantly improve their developer experience with this capability.

Ultimately, P2741R3 is not a new message-generation tool. It is a language feature that allows existing tools to provide their compile-time-generated output directly as `static_assert` messages.

## **References**

- **Original standardization proposal:** [P2741R3 – User-generated static_assert messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.html?utm_source=chatgpt.com)
- **Language documentation:** [cppreference – static_assert declaration](https://en.cppreference.com/w/cpp/language/static_assert?utm_source=chatgpt.com)
- **Feature test macros:** [cppreference – Feature testing](https://en.cppreference.com/w/cpp/feature_test?utm_source=chatgpt.com)
- **Related compile-time diagnostics proposal:** [P2758R1 – Emitting messages at compile time](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2758r1.html?utm_source=chatgpt.com)
- **Proposal for extending user-generated messages:** [P3423R1 – Extending User-Generated Diagnostic Messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3423r1.html?utm_source=chatgpt.com)
- **GCC implementation:** [GCC](https://gcc.gnu.org/?utm_source=chatgpt.com)
- **Clang implementation:** [LLVM / Clang](https://clang.llvm.org/?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>