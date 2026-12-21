<div align="center">

[🇺🇸 English](../../en/cpp26/compile-time-programming.md) | [🇮🇷 فارسی](./compile-time-programming.md)

</div>

---

# Compile-Time Programming in C++26

## Introduction

Compile-time programming in C++ refers to a collection of techniques that perform some computations, checks, value generation, or even code construction before a program executes. The goal is not merely to make programs faster. These techniques can expose errors earlier, enforce design invariants, turn type information into executable code, and reduce the need for repetitive manual coding.

The modern model of these capabilities has evolved over several language versions:

- C++11 introduced `constexpr` expressions and functions.
- C++14 made `constexpr` function bodies more flexible and enabled ordinary control flow.
- C++17 added features such as `if constexpr` and expanded the use of `constexpr`.
- C++20 enabled dynamic memory allocation during constant evaluation, introduced `consteval` and `constinit`, added `constexpr` lambdas, and made substantial parts of algorithms and containers usable in constant expressions.
- C++23 expanded the set of `constexpr` standard-library functions.
- C++26 introduces features such as Pack Indexing, Expansion Statements, Reflection, user-generated `static_assert` messages, and fewer restrictions on constant evaluation, taking compile-time programming to a new level.

These capabilities are not a complete replacement for runtime execution. The right design is usually a combination of early computation and validation, together with runtime execution for operations that depend on actual runtime input.

## Foundations of Constant Evaluation

### Constant Expressions and Constant Evaluation

A constant expression is an expression that, according to the language rules, can be evaluated in a context where a constant value is required at translation time. Common examples of such contexts include:

- Initializing a `constexpr` variable
- A non-type template parameter (NTTP)
- A `static_assert` condition
- An array bound that requires a constant value
- Certain values required in type definitions or program structure

The term constant evaluation refers to the process of evaluating an expression in a constant-evaluation environment. This does not necessarily mean that the code is executed by an optimizing compiler. An implementation must follow the standard's semantic rules and may use an internal interpreter or another implementation technique.

```cpp
constexpr int square(int x) {
    return x * x;
}

constexpr int compile_time_value = square(12);

int runtime_input();

int main() {
    int runtime_value = square(runtime_input());
}
```

In this example, `compile_time_value` must be computed during constant evaluation. The second call, however, is not necessarily evaluated at compile time merely because the function is declared `constexpr`; its argument is obtained at runtime.

The important point is that `constexpr` makes constant evaluation possible. It does not force every invocation to be evaluated at compile time.

### Constant-Expression Contexts and Optional Evaluation

In a context where a constant value is mandatory, an expression that cannot satisfy the constant-expression rules makes the program ill-formed. For example:

```cpp
constexpr int value = square(5);
static_assert(value == 25);
```

By contrast, an ordinary call to a `constexpr` function may be evaluated at runtime. A function that performs operations permitted only at runtime on some execution paths may still be eligible for constant evaluation on another path, provided the selected path is valid for constant evaluation.

The standard distinguishes between an expression being *eligible* for constant evaluation and constant evaluation being *required*. When designing an API, this distinction should be clear: adding `constexpr` alone does not guarantee that the computation will be removed from runtime execution.

### The Role of constexpr

The `constexpr` keyword, introduced in C++11, declares a variable or function that can participate in a constant expression. For a variable, initialization must be constant, and its type and value must satisfy the applicable requirements.

```cpp
constexpr int max_buffer_size = 4096;

constexpr int clamp_to_range(int value, int low, int high) {
    if (value < low) {
        return low;
    }

    if (value > high) {
        return high;
    }

    return value;
}
```

In earlier language versions, `constexpr` function bodies were subject to significant restrictions. Starting with C++14, local variables, loops, conditional statements, and multiple return statements became possible. C++20 also made many operations involving dynamic memory and standard containers usable in constant evaluation.

For a `constexpr` function, not every possible execution path must be constant-evaluable for every invocation. However, the path selected during constant evaluation must consist of permitted operations.

### The Role of consteval and Immediate Functions

The `consteval` keyword was introduced in C++20 to define an immediate function. A call to an immediate function must produce a constant evaluation in an immediate invocation context. This is useful when an API must explicitly guarantee that a computation takes place during translation.

```cpp
consteval int checked_power_of_two(unsigned exponent) {
    if (exponent >= 31) {
        throw "exponent is out of range";
    }

    return 1 << exponent;
}

constexpr int buffer_size = checked_power_of_two(10);
```

In this example, an invalid invocation cannot be deferred to runtime. A failure during constant evaluation makes the program ill-formed. In C++20, using `throw` in this pattern was a common way to make constant evaluation fail; however, the ability to throw and catch exceptions during constant evaluation is a separate topic that is expanded in C++26.

The main differences among these three keywords are:

| Keyword | Primary purpose | Requires constant evaluation |
|---|---|---|
| `constexpr` | Enables a function or value to be used in a constant expression | No; a call may execute at runtime |
| `consteval` | Defines an immediate function | Yes, for an immediate invocation |
| `constinit` | Guarantees static initialization for a variable with static or thread storage duration | No; it does not make the variable `constexpr` |

### The Role of constinit

The `constinit` keyword, introduced in C++20, prevents unintended dynamic initialization of variables with static or thread storage duration. It is neither `const` nor `constexpr`; therefore, the variable can still be modified after the program starts.

```cpp
int initialize_counter() {
    return 7;
}

constinit int global_counter = 7;

int main() {
    ++global_counter;
}
```

`constinit` is useful when an initial value must be available through static initialization, while the variable itself must remain modifiable at runtime. If the value must remain constant throughout the object's lifetime and must also be usable in constant expressions, `constexpr` is the more appropriate choice.

Using `constinit` for an ordinary local variable is not permitted; it is restricted to variables with static or thread storage duration.

### Detecting Constant Evaluation with is_constant_evaluated

The `std::is_constant_evaluated` function, introduced in C++20, determines whether the current invocation is taking place during constant evaluation. It can be used to implement different paths, such as a simpler compile-time path and a more optimized runtime path.

```cpp
#include <cmath>
#include <type_traits>

constexpr double approximate_sqrt(double x) {
    if (std::is_constant_evaluated()) {
        double guess = x > 1.0 ? x : 1.0;

        for (int i = 0; i < 32; ++i) {
            guess = (guess + x / guess) / 2.0;
        }

        return guess;
    }

    return std::sqrt(x);
}
```

This technique should be used carefully. Both paths should have compatible semantics, and differences in precision, boundary behavior, or overflow must not create hidden differences between compile time and runtime. An implementation should also not assume that every invocation of a `constexpr` function will execute during translation.

## C++26 Language Features

### Pack Indexing

Pack Indexing, standardized through paper P2662R3, provides direct access to a selected element of a parameter pack. Before this feature, selecting a type or value from a pack usually required techniques such as `std::tuple_element`, recursive templates, or helper lambdas.

An example selecting a type:

```cpp
#include <concepts>

template <typename... Types>
struct type_list {
    using first_type = Types...[0];
    using second_type = Types...[1];
};

static_assert(std::same_as<
    type_list<int, double, char>::first_type,
    int
>);
```

An example selecting an expression from a pack:

```cpp
template <auto... Values>
consteval auto first_value() {
    return Values...[0];
}

static_assert(first_value<10, 20, 30>() == 10);
```

The pack index must be valid and must identify an element that is usable in the relevant context. Indexing an empty pack or using an out-of-range index is invalid. Generic templates should check the pack size or an appropriate constraint before indexing.

```cpp
template <typename... Types>
consteval bool has_first_type() {
    if constexpr (sizeof...(Types) == 0) {
        return false;
    } else {
        return sizeof(Types...[0]) > 0;
    }
}
```

Pack Indexing makes type-level code more readable, but it does not replace every pack operation. Fold expressions, expansions, or Expansion Statements are more suitable when every pack element must be processed. Also, P2662R3 concerns type and expression packs; support for packs of template names is a separate related topic and should not be assumed without checking the relevant standard version and compiler.

### Expansion Statements

Paper P1306R5 introduces Expansion Statements for structured repetition over a set of values or pack elements. This is a language feature, not a standard-library algorithm. Its familiar form uses `template for`.

```cpp
#include <cstddef>

template <typename... Types>
consteval std::size_t total_size() {
    std::size_t result = 0;

    template for (typename T : {Types...}) {
        result += sizeof(T);
    }

    return result;
}

static_assert(total_size<char, int, double>() ==
              sizeof(char) + sizeof(int) + sizeof(double));
```

An Expansion Statement expands its body over the elements of the specified template-time range. It can simplify many repetitive patterns based on index sequences, immediate lambdas, and pack expansion.

Important use cases include:

- Performing an independent check for every type in a pack
- Generating compile-time registries or metadata
- Building a tuple or array of member information
- Applying an operation to reflection members
- Producing precise diagnostics for multiple types

An Expansion Statement is not a replacement for a runtime loop. Its purpose is to perform translation-time repetition over a set whose structure is known at compile time. When runtime input must be traversed, an ordinary loop or a standard algorithm is the right choice.

For production code, verify the range type, expansion rules, and compiler support against the current standard draft and the corresponding feature-test macro. Compiler implementations of this feature may not be released at the same time or with the same level of maturity.

### Reflection and the std::meta Namespace

Reflection, covered by paper P2996R13, is one of the most fundamental changes in C++26. It allows a program to obtain structural information about language entities such as types, members, functions, variables, and templates during translation.

In this proposal's model, a reflection is represented by a value of type `std::meta::info`. The `^^` operator reflects an entity, while the splice operator, `[: ... :]`, injects a reflected entity into the program text. Reflection operations are performed through constant evaluation in the contexts permitted by the feature.

A conceptual example of inspecting a type's members:

```cpp
#include <meta>
#include <string_view>
#include <vector>

struct User {
    int id;
    bool active;
};

consteval std::vector<std::string_view> member_names() {
    std::vector<std::string_view> result;

    template for (constexpr auto member : std::meta::nonstatic_data_members_of(
                         ^^User, std::meta::access_context::current())) {
        result.push_back(std::meta::identifier_of(member));
    }

    return result;
}
```

This example illustrates the general interaction between Reflection and Expansion Statements. The final `std::meta` APIs and their overloads must be checked against the exact standard-library and compiler version in use. During the transition to implementation, the names or details of some APIs may change as the standard and defect reports evolve.

#### Reflection and Splicing

Reflection does not generate new code by itself. It first makes information about a language entity available to the program as meta-information. That information can then be inspected, compared, or injected into a permitted language context using the appropriate operations.

These two concepts should be kept separate:

- **Reflection:** Converting a reference to a language entity into a meta-level value.
- **Splicing:** Using a reflection to form part of the program in a permitted context.

This architecture differs from preprocessor macros. The preprocessor primarily manipulates tokens before syntactic analysis, whereas Reflection operates on entities recognized by the language and benefits from the language's type and access rules.

#### Practical Uses of Reflection

Important applications include:

- Building serializers and deserializers from a struct's members
- Generating metadata for ORMs and data-access layers
- Generating bindings for C APIs or other languages
- Building schemas for messages and protocols
- Checking type contracts and attributes
- Generating comparison, printing, or structural-inspection functions
- Automatically registering handlers and commands
- Building diagnostic tools with precise type and member information

Reflection should not be an excuse to ignore API design or encapsulation. Access to members remains subject to the language's access rules and the relevant context. In addition, generating complex code at compile time can increase build times and make failures harder to diagnose.

#### Reflection Limitations

Reflection does not mean that every implementation detail is observable. It exposes the information provided by the language model; internal layout, optimizer decisions, and ABI details are not necessarily available.

Reflection is also not a complete serialization system by itself. Converting data into a stable format requires separate policies for schema versioning, field names, backward compatibility, encoding, input security, and error handling.

### User-Generated static_assert Messages

Paper P2741R3 relaxes the old restrictions on `static_assert` messages. Before this change, the message had to be a string literal. In C++26, the message can be constructed from a string-like object with the required interface and compile-time-evaluable content.

```cpp
#include <string>

template <typename T>
consteval std::string type_error_message() {
    return "The selected type does not satisfy the required contract";
}

template <typename T>
struct message_holder {
    constexpr std::size_t size() const {
        return type_error_message<T>().size();
    }

    constexpr const char* data() const {
        return "The selected type does not satisfy the required contract";
    }
};
```

A conceptual use looks like this:

```cpp
template <typename T>
struct serializer {
    static_assert(
        requires { typename T::serialization_tag; },
        message_holder<T>{}
    );
};
```

To produce a message that actually depends on a type's name, Reflection or a compile-time string-generation facility can be used. The example above only illustrates the required string-like shape and intentionally uses a fixed message. For a production implementation, check the exact standard requirements for `size()`, `data()`, character type, and lifetime.

The main benefit is that a diagnostic can be closer to the cause of the failure. A library can provide information about a template parameter, an invalid value, or a violated contract instead of a generic message. However, diagnostics should not become so elaborate that compiler output is difficult to use.

### Exceptions During Constant Evaluation

Paper P3068R6 expands the ability to throw exceptions during constant evaluation. Previously, `throw` during constant evaluation could make a constant expression fail, but constructing and catching exceptions in the usual way was not available in `constexpr` code.

In C++26, `try` and `catch` can be used in `constexpr` code, provided the executed path and the involved objects satisfy the requirements for constant evaluation.

```cpp
#include <stdexcept>

constexpr int parse_small_value(int value) {
    try {
        if (value < 0) {
            throw std::invalid_argument("negative value");
        }

        return value;
    } catch (const std::invalid_argument&) {
        return -1;
    }
}

static_assert(parse_small_value(5) == 5);
static_assert(parse_small_value(-2) == -1);
```

This capability allows code shared between compile time and runtime to use a more natural error-handling model. However, catching an exception during constant evaluation should not be confused with converting every error into a default value. In sensitive APIs, failures should remain clearly observable, and invalid paths should not silently become valid values.

This feature also does not mean that every exception type, every runtime operation, or every side effect becomes permitted during constant evaluation. The rules for object lifetime, memory allocation, and other core constant-expression requirements still apply.

### constexpr Placement New

Paper P2747R2 permits placement new during constant evaluation. This is important for implementing containers and algorithms that need to construct objects in previously allocated storage.

```cpp
#include <cstddef>
#include <memory>
#include <new>

struct Record {
    int value;

    constexpr explicit Record(int v) : value(v) {}
};

constexpr int construct_in_storage() {
    alignas(Record) std::byte storage[sizeof(Record)];

    void* address = storage;
    Record* record = ::new (address) Record(42);

    int result = record->value;
    std::destroy_at(record);

    return result;
}

static_assert(construct_in_storage() == 42);
```

Placement new is not the same as allocating new memory. It constructs an object in storage supplied by the caller. This distinction matters for low-level containers and memory-oriented code.

In real code, alignment, storage size, object lifetime, the number of constructed objects, and destruction must all be managed precisely. Incorrect pointer arithmetic or accessing storage before an object's lifetime begins can still result in invalid behavior. `std::construct_at` is also a higher-level interface and is preferable for many use cases; placement new is useful when more direct control over object construction is required.

### constexpr Virtual Inheritance

Paper P3533R2 removes restrictions on using virtual inheritance in `constexpr` functions and constructors. This matters for class hierarchies containing virtual bases and makes some more complex structures eligible for constant evaluation.

```cpp
struct Base {
    int value;

    constexpr explicit Base(int v) : value(v) {}
};

struct Left : virtual Base {
    constexpr Left() : Base(10) {}
};

struct Right : virtual Base {
    constexpr Right() : Base(10) {}
};

struct Final : Left, Right {
    constexpr Final() : Base(42), Left(), Right() {}
};

constexpr Final object{};
static_assert(object.value == 42);
```

In this example, `Final` is responsible for initializing the virtual base. This rule also applies at runtime; making the constructors `constexpr` does not change it.

This feature does not make every form of polymorphism valid in a constant expression. Virtual calls, dynamic types, pointers, and object lifetimes must still satisfy constant-evaluation rules. Virtual inheritance should not be introduced solely to take advantage of `constexpr`; the complexity of the hierarchy and its layout should be evaluated independently of when it is executed.

### constexpr Structured Bindings

Paper P2686R5 enables `constexpr` use with structured bindings and addresses issues involving references produced by bindings.

```cpp
#include <array>

constexpr auto values = std::array{10, 20, 30};

constexpr auto [first, second, third] = values;

static_assert(first == 10);
static_assert(second == 20);
static_assert(third == 30);
```

This is particularly useful in code that decomposes tuple-like objects, arrays, or aggregates during translation. The differences between bindings to arrays, classes, and tuple-like types remain important. In the tuple-like case, bindings may refer to subobjects of a backing object. The lifetime rules and restrictions on references in constant expressions must not be overlooked.

## Standard Library Support

### constexpr Algorithms and Stable Sorting

Starting with C++20, many algorithms in `<algorithm>` and `<ranges>` became `constexpr`. Paper P2562R1 extends this support to a family of stable sorting algorithms:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- Their ranges counterparts

An example of sorting during translation:

```cpp
#include <algorithm>
#include <array>

constexpr auto sorted_values() {
    std::array values{7, 2, 5, 2, 9};

    std::stable_sort(values.begin(), values.end());

    return values;
}

constexpr auto result = sorted_values();

static_assert(result[0] == 2);
static_assert(result[1] == 2);
static_assert(result[2] == 5);
```

Stability means that the relative order of equivalent elements, according to the comparator, is preserved. This matters when sorting records by one key while retaining their original order as a secondary criterion.

During constant evaluation, an implementation may use a different algorithmic path from the one used at runtime, such as a path that does not require additional dynamic storage. Therefore, runtime complexity or memory consumption should not be inferred directly from the compile-time implementation path.

### constexpr Containers and Memory Management

Broader support for dynamic memory allocation during constant evaluation began in C++20. This made it possible to use containers such as `std::vector` and `std::string` in compile-time computations, provided that allocated memory is properly released before constant evaluation ends and the final result meets the applicable requirements.

```cpp
#include <algorithm>
#include <vector>

constexpr int sum_sorted_values() {
    std::vector values{8, 3, 5, 1};

    std::sort(values.begin(), values.end());

    int sum = 0;
    for (int value : values) {
        sum += value;
    }

    return sum;
}

static_assert(sum_sorted_values() == 17);
```

In C++26, paper P3372R3 expands `constexpr` support for containers and adaptors. The exact support for each container and overload must be checked using feature-test macros and library documentation. Making containers `constexpr` does not mean that every API of every container is usable in constant expressions.

#### Memory Rules During Constant Evaluation

Dynamic allocation is permitted during constant evaluation, but a pointer to allocated storage cannot be carried across the boundary of constant evaluation arbitrarily. Memory allocated during an evaluation must be released according to the standard's rules, unless its ownership and storage duration fall under another permitted case.

As a result, a function that creates a local `std::vector`, uses it, and returns only a number or a `std::array` is an appropriate pattern. Returning a pointer or reference to temporary memory allocated during constant evaluation is generally not permitted.

### Memory Algorithms and Object Lifetimes

Functions such as `std::construct_at`, `std::destroy_at`, and the uninitialized-memory algorithm family are important to the development of `constexpr` support. They help construct and destroy objects in raw storage and form the foundation of containers that must themselves be usable during compile time.

```cpp
#include <cstddef>
#include <memory>

struct Item {
    int value;

    constexpr explicit Item(int v) : value(v) {}
};

constexpr int use_raw_storage() {
    alignas(Item) std::byte storage[sizeof(Item)];

    Item* item = std::construct_at(
        reinterpret_cast<Item*>(storage),
        73
    );

    int result = item->value;
    std::destroy_at(item);

    return result;
}
```

Low-level examples like this depend on details of object lifetime and pointer conversion rules. In production code, ensure that every operation used is permitted during constant evaluation for the target language and implementation versions. If constructing an object in raw storage is not necessary, standard containers are usually a safer and simpler choice.

### constexpr Mathematical Functions

Some mathematical standard-library functions became `constexpr` in C++23. Papers P0533R9 and P1383R2 expanded this support across functions in `<cmath>` and `<complex>`.

These capabilities are useful for computing coefficients, geometric transformations, range checks, fixed numerical calculations, and lookup tables.

```cpp
#include <cmath>

constexpr double diagonal(double width, double height) {
    return std::hypot(width, height);
}

static_assert(diagonal(3.0, 4.0) == 5.0);
```

Floating-point calculations require attention to precision, rounding, input domains, and possible implementation differences. Direct floating-point equality is not always appropriate for assertions; where necessary, define a tolerance suitable for the algorithm.

### constexpr Formatting and Paper P3391R2

Paper P3391R2, titled `constexpr std::format`, is intended to make formatting usable during constant evaluation. Architecturally, this capability works well with user-generated `static_assert` messages and Reflection because it simplifies the generation of diagnostic text and metadata at translation time.

However, the paper's title should not be taken to mean that every overload, every user-defined formatter, every locale, or every formatting path is `constexpr` in every implementation. Restrictions involving locales, formatter types, and library support must be checked.

A targeted example for a standard library implementation that supports P3391R2:

```cpp
#include <format>
#include <string>

constexpr auto make_message() {
    return std::format("value = {}", 42);
}

constexpr auto message = make_message();
static_assert(message == "value = 42");
```

This example requires actual library support for P3391R2. The presence of `-std=c++26` alone does not guarantee that the standard-library implementation provides this feature.

### std::constant_wrapper

The `std::constant_wrapper` type, which was standardized for C++26 through P2781 and its subsequent revisions, is designed to carry a constant value as a type. It can be useful in generic APIs, especially when a function parameter must be represented in a way that keeps its value available at the type level.

```cpp
#include <utility>

template <auto Value>
using constant_value = std::constant_wrapper<Value>;

template <typename T, auto Value>
struct fixed_setting {
    static constexpr auto value = Value;
};

template <typename T>
constexpr auto make_setting(std::constant_wrapper<42>) {
    return fixed_setting<T, 42>{};
}
```

This fragment illustrates the idea of transferring a constant value through a wrapper. The exact aliases, constructors, and usage details should be checked against the final form of `std::constant_wrapper` in the target library. In a real design, it is generally better for the wrapper's value to participate directly in deduction or overload resolution rather than manually repeating the value.

#### std::constant_wrapper Compared with integral_constant

`std::integral_constant`, introduced in C++11, provides a standard way to represent a constant value as a type. It remains useful for numeric and boolean values. `std::constant_wrapper` has a more general scope and can wrap values usable as template arguments through an interface better suited to generic programming.

This does not mean that the language has gained genuine `constexpr` function parameters. An ordinary function parameter does not become a constant expression inside the function body merely because the argument at the call site was constant. A wrapper provides a way to carry the value in the type and use template-related semantics.

### Type Ordering at Compile Time

C++ does not provide a general, independent mechanism for semantically ordering all types. Types cannot simply be sorted like numbers merely because they have corresponding `std::meta::info` values, and such an ordering should not be used to determine domain-level priority or ABI behavior.

In Reflection-based code, a collection of meta-information values can be gathered and sorted using explicit, program-defined keys. Examples include an identifier name, an annotation, a trait value, or declaration order, where the relevant API and standard rules provide that information. This is different from having a standard-defined, inherent total ordering for every type.

For reliable ordering, define the key yourself. For example, each type can provide a `static constexpr int rank`, and an algorithm can sort by that value. This avoids dependence on implementation details or incorrect assumptions about reflection ordering.

## Practical Design Patterns

### Compile-Time Validation and Diagnostics

One of the most valuable uses of compile-time programming is moving errors from runtime to translation time. Examples include checking dimensions, constant ranges, type compatibility, duplicate identifiers, string formats, and fixed schemas.

```cpp
#include <cstddef>

template <std::size_t... Dimensions>
consteval std::size_t element_count() {
    static_assert(sizeof...(Dimensions) > 0);

    std::size_t result = 1;

    ((result *= Dimensions), ...);

    return result;
}

constexpr auto matrix_elements = element_count<4, 8, 16>();

static_assert(matrix_elements == 512);
```

When designing validators, keep conditions small and independent. An error message should identify the violated contract rather than merely state that a type is invalid. In C++26, user-generated messages and Reflection can make these diagnostics more precise.

### Type and Schema Inspection

Systems such as serialization frameworks, ORMs, RPC systems, and message brokers usually have a schema that must remain compatible with C++ types. Traditionally, schema information is maintained through traits, macros, or manual registration. Reflection can eliminate much of this duplication.

A reliable design should make the following policies explicit:

- Which members are included in the schema?
- Can private members be used, and how is access handled?
- Are wire-format names separate from C++ member names, or are they identical?
- How are schema versions handled when a field is renamed or removed?
- How are unknown fields or default values handled?
- Is declaration order part of the contract, or do field names alone matter?

Reflection is a tool for extracting metadata. Decisions about compatibility and semantics remain the responsibility of the library design.

### Code Generation and Static Registration

Combining Reflection, Pack Indexing, and Expansion Statements can generate boilerplate during translation. For example, a list of descriptors can be generated from a type's members, or a registration entry can be generated for every handler.

```cpp
#include <array>
#include <string_view>

struct CommandA {};
struct CommandB {};
struct CommandC {};

template <typename... Commands>
struct command_registry {
    static constexpr std::array<std::string_view, sizeof...(Commands)>
        names = { "CommandA", "CommandB", "CommandC" };
};

constexpr auto command_names =
    command_registry<CommandA, CommandB, CommandC>::names;
```

The example above illustrates simple pack-based registration. In a Reflection-based implementation, names could be extracted from actual type metadata, eliminating the need to maintain the strings manually.

Compile-time registration is appropriate for lists that are entirely known from the program's source code. If plugins are loaded at runtime or modules are discovered during execution, static registration is not a replacement for a runtime mechanism.

### Separating Compile-Time and Runtime Work

A useful division of responsibilities is:

| Task | Appropriate phase |
|---|---|
| Checking type-level and constant contracts | Compile time |
| Generating fixed tables and metadata | Compile time |
| Validating a fixed schema | Compile time |
| Reading files, networks, or user input | Runtime or a separate build step |
| Processing large or variable data sets | Runtime |
| Loading plugins and discovering capabilities | Runtime |
| Repeated computations dependent on input | Runtime, unless the input is genuinely constant |

Executing a computation at compile time is not free. Its cost is moved to build time and can affect parallel builds, incremental compilation, and the developer experience.

## Limitations and Tooling

### Constant-Evaluation Limits

The standard imposes semantic restrictions on constant evaluation, and compilers may also impose implementation and resource limits. Important cases include:

- Not all I/O, operating-system, and network operations are permitted during constant evaluation.
- Runtime objects and non-constant state cannot be accessed arbitrarily at compile time.
- Pointers and references must refer to permitted objects with suitable lifetimes.
- Dynamic allocation must follow the applicable lifetime and deallocation rules.
- Some operations involving unions, pointers, type punning, and raw memory have special restrictions.
- Calling a function whose operations are only valid at runtime makes the selected constant-evaluation path invalid.
- Very large computations may exceed compiler limits on recursion depth, evaluation steps, memory, or evaluation time.

Numeric limits such as the number of permitted evaluation steps or template recursion depth are generally implementation-dependent. They should not be presented as fixed values mandated by the standard.

### Feature-Test Macros and Support Detection

Use language and library feature-test macros to detect support. Language feature macros usually have the `__cpp_` prefix, while library feature macros use `__cpp_lib_`. Library macros can be obtained from `<version>` or the relevant header.

An example of checking feature support:

```cpp
#include <version>

#if defined(__cpp_lib_constexpr_algorithms) && \
    __cpp_lib_constexpr_algorithms >= 202306L
#define HAS_CONSTEXPR_STABLE_SORT 1
#else
#define HAS_CONSTEXPR_STABLE_SORT 0
#endif
```

Macro values should be verified against current WG21 documentation and the target implementation. A macro value indicates a feature version in the working draft; it does not guarantee the absence of bugs or complete support for every edge case.

Some related macros and references worth checking:

| Feature | Detection macro or reference |
|---|---|
| Pack Indexing | `__cpp_pack_indexing` |
| Expansion Statements | `__cpp_expansion_statements` |
| Reflection | `__cpp_reflection` and related library macros |
| constexpr stable algorithms | `__cpp_lib_constexpr_algorithms` |
| constexpr exceptions | `__cpp_lib_constexpr_exceptions` |
| constexpr math | `__cpp_lib_constexpr_cmath` |
| constexpr format | `__cpp_lib_format` or a version-specific library macro |
| constexpr containers | Container-specific macros, such as `__cpp_lib_constexpr_deque` |

This table is a starting point, not a definitive list of every macro. For each feature, check the final name and value against SD-6, `<version>`, and compiler documentation. Some proposals may change during standardization.

### Compiler Implementation Status

C++26 support is being introduced gradually across compilers and standard libraries. A compiler may recognize a feature's syntax while the accompanying library does not yet provide the related APIs. A feature may also be available in an experimental version or development branch without being enabled in a stable release.

To evaluate a project reliably:

- Record the exact compiler version.
- Check the standard-library version separately.
- Use the appropriate standard-mode option, such as `-std=c++2c` or the equivalent for the toolchain; the option name may change with the final standard release.
- Check feature-test macros in the same build configuration.
- Compile a minimal test for each feature in CI.
- Run tests across all supported toolchains.

The presence of `-std=c++2c` or `-std=c++26` alone does not guarantee that every language and library feature has been implemented.

### Debugging Compile-Time Failures

Compile-time programming failures generally fall into three categories: violations of language rules, failures during constant evaluation, and compiler resource-limit exhaustion.

Practical debugging techniques include:

- First, extract a complex expression into a small `constexpr` function.
- Store intermediate values in `constexpr` variables and check them with `static_assert`.
- In multi-stage templates, separate conditions with `if constexpr` so that an invalid branch is not instantiated.
- Use `requires` and concepts to constrain template domains.
- Keep `static_assert` messages short, precise, and close to the cause of the failure.
- For Reflection, first inspect the list of meta-information values, then add splicing or code generation.
- If the compiler exceeds a step or depth limit, simplify the algorithm or make it iterative first; increasing the limit should be a last resort.
- To identify compiler or library differences, test the minimal example with more than one toolchain.

A common mistake is assuming that a branch of an ordinary `if` statement must be discarded during translation. Even if its condition is always false at runtime, the branch generally still needs to be syntactically and semantically valid. `if constexpr` is more appropriate when a template-dependent branch must not be instantiated.

### Optimizing Build Costs

Compile-time programming can increase build time and compiler memory consumption. Useful strategies include:

- Avoid unnecessarily repeating shared constant computations in frequently included headers.
- Avoid deeply nested templates and unnecessary recursion.
- For large data sets, compare generating a file in a separate build step with computing the data inside templates.
- Keep Reflection code within well-defined library boundaries.
- Convert generated output into simple structures that can be used at runtime whenever possible.
- Measure build time and memory consumption just as you would benchmark runtime performance.

Sometimes an independent code-generation tool in the build process is better than performing a very expensive computation inside the compiler, especially when the input comes from an external file or the generated output should be cacheable.

## Summary

C++26 evolves compile-time programming from a collection of techniques based on `constexpr` and templates into a more powerful model for inspecting, generating, and composing program information. Pack Indexing and Expansion Statements simplify generic code; Reflection enables structured introspection; user-generated `static_assert` messages improve diagnostics; and expanded `constexpr` support for exceptions, memory operations, and the standard library increases the range of code that can execute during translation.

Despite these advances, the design principles remain the same: use compile-time computation for invariants, metadata, and genuinely constant inputs; keep operations that depend on the environment or variable data at runtime; and measure build costs. Good compile-time code should be not only faster or safer, but also understandable, debuggable, and maintainable.

## References and WG21 Papers

The following papers are useful for studying the design rationale and wording of the features discussed. The revision numbers specified in the request are included alongside direct links to the papers. For precise details, consult the latest revision and the current working draft.

- [P2662R3 — Pack Indexing](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf)
- [P1306R5 — Expansion Statements](https://wg21.link/P1306R5)
- [P2996R13 — Reflection for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html)
- [P2741R3 — User-Generated `static_assert` Messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.pdf)
- [P3068R6 — Allowing Exception Throwing in Constant Evaluation](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p3068r6.html)
- [P2747R2 — `constexpr` Placement New](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2747r2.html)
- [P3533R2 — `constexpr` Virtual Inheritance](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html)
- [P2686R5 — `constexpr` Structured Bindings and References to `constexpr` Variables](https://wg21.org/mailing/2024-12/p2686r5/)
- [P2562R1 — `constexpr` Stable Sorting](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/p2562r1.pdf)
- [P3391R2 — `constexpr std::format`](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3391r2.html)

### Additional Related Papers

Several related topics are not directly covered by the papers listed above. The following additional references are also recommended to avoid attributing features to the wrong proposals:

- [P2781R9 — `std::constant_wrapper`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2781r9.html): The paper related to `std::constant_wrapper`; this feature is not the subject of P3391R2.
- [P3372R3 — constexpr Containers and Adaptors](https://wg21.link/P3372R3): Expanded `constexpr` support for containers and adaptors.
- [P0533R9 — constexpr for `<cmath>` and `<cstdlib>`](https://wg21.link/P0533R9): Expanded support for mathematical functions in constant evaluation.
- [P1383R2 — More constexpr for `<cmath>` and `<complex>`](https://wg21.link/P1383R2): Additional mathematical and complex-number functions usable during constant evaluation.
- [SD-6 — Feature-Test Recommendations](https://isocpp.org/std/standing-documents/sd-6): A reference for standard feature-test macros.

**Reference accuracy note:** P3391R2 concerns making `std::format` `constexpr`, not `std::constant_wrapper`. The primary paper for `std::constant_wrapper` is P2781 and its subsequent revisions. Also, a general, inherent ordering of all types during constant evaluation should not be treated as an independent, guaranteed standard feature. If such an ordering is needed, the program should define an explicit sorting key and its semantics.


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>