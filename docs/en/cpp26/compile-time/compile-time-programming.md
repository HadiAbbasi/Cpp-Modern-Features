<div align="center">

[🇺🇸 English](./compile-time-programming.md) | [🇮🇷 فارسی](../../fa/cpp26/compile-time-programming.md)

</div>

---

# **Compile-Time Programming in C++26**

## **Introduction**

Compile-time programming in C++ refers to a collection of techniques that perform part of a program's computations, checks, value generation, or even code construction before the program executes. The goal is not merely to make programs faster. These techniques can expose errors earlier, enforce design invariants, turn type information into executable code, and reduce the need for repetitive manual coding.

The modern model of compile-time programming has evolved through several stages:

- In C++11, `constexpr` expressions and functions were introduced.
- In C++14, the bodies of `constexpr` functions became more flexible, allowing ordinary control flow.
- In C++17, features such as `if constexpr` and expanded `constexpr` support were introduced.
- In C++20, dynamic memory allocation during constant evaluation, `consteval`, `constinit`, `constexpr` lambdas, and significant portions of the standard algorithms and containers became supported.
- In C++23, the range of `constexpr` library functions was expanded.
- In C++26, features such as Pack Indexing, Expansion Statements, Reflection, dynamic `static_assert` messages, and fewer restrictions on constant evaluation take compile-time programming to a new level.

These features are not a complete replacement for runtime execution. The right approach is usually a combination of early computation and validation, together with runtime execution of operations that depend on actual input data.

## **Fundamentals of Constant Evaluation**

### **Understanding Constant Expressions and Constant Evaluation**

A constant expression is an expression that, according to the language rules, can be evaluated in a context where a constant value is required at compile time. Common examples of such contexts include:

- Initializing a `constexpr` variable
- A Non-Type Template Parameter (NTTP)
- A `static_assert` condition
- An array size that requires a constant value
- Certain values required when defining types or program structures

The term constant evaluation refers to the process of evaluating an expression in a constant-evaluation context. This does not necessarily mean that the code is executed by an optimizing compiler. The implementation must follow the semantic rules of the standard and may use an internal interpreter or another implementation technique.

```
constexpr int square(int x) {
    return x * x;
}

constexpr int compile_time_value = square(12);

int runtime_input();

int main() {
    int runtime_value = square(runtime_input());
}
```

In the example above, the value of `compile_time_value` must be computed during constant evaluation. However, the second function call is not necessarily executed at compile time merely because the function is declared `constexpr`; its argument is obtained at runtime.

The important point is that `constexpr` makes constant evaluation possible; it does not force every function call to be evaluated at compile time.

### **Constant-Expression Contexts vs. Optional Constant Evaluation**

In a context where a constant value is required, an expression that cannot satisfy the constant-expression rules makes the program ill-formed. For example:

```
constexpr int value = square(5);
static_assert(value == 25);
```

By contrast, an ordinary call to a `constexpr` function can be evaluated at runtime. A function that performs operations permitted only at runtime along certain execution paths may still be eligible for constant evaluation along other paths when given suitable inputs.

The standard distinguishes between *being eligible for constant evaluation* and *being required to undergo constant evaluation*. This distinction matters when designing APIs. Simply adding `constexpr` does not guarantee that the computation cost will be eliminated from runtime execution.

### **The Role of constexpr**

The `constexpr` keyword was introduced in C++11 to declare variables or functions that can participate in constant expressions. For variables, initialization must be constant, and the type and value must satisfy the relevant requirements.

```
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

In earlier versions of C++, `constexpr` function bodies were subject to significant restrictions. Starting with C++14, local variables, loops, conditional statements, and multiple return statements became possible. C++20 also brought many dynamic-memory operations and standard containers closer to this model.

A `constexpr` function does not need every possible execution path to be constant-evaluable for every invocation. However, the path selected during constant evaluation must consist of permitted operations.

### **The Role of consteval and Immediate Functions**

The `consteval` keyword was introduced in C++20 to define immediate functions. A call to an immediate function must result in constant evaluation when it occurs in an immediate invocation context. This feature is useful when an API must explicitly guarantee that a computation takes place at compile time.

```
consteval int checked_power_of_two(unsigned exponent) {
    if (exponent >= 31) {
        throw "exponent is out of range";
    }

    return 1 << exponent;
}

constexpr int buffer_size = checked_power_of_two(10);
```

In this example, an invalid invocation cannot be deferred to runtime. Failure during constant evaluation causes the program to be rejected. In C++20, using `throw` in this pattern was a common way to trigger constant-evaluation failure. However, actually throwing and handling exceptions during constant evaluation is a separate capability that has been expanded in C++26.

The main differences between these three tools are:

| Tool        | Primary purpose                                                                        | Requires constant evaluation                  |
| ----------- | -------------------------------------------------------------------------------------- | --------------------------------------------- |
| `constexpr` | Allows a function or value to be used in a constant expression                         | No; a function call may execute at runtime    |
| `consteval` | Defines an immediate function                                                          | Yes, for an immediate invocation              |
| `constinit` | Guarantees static initialization for a variable with static or thread storage duration | No; it does not make the variable `constexpr` |

### **The Role of constinit**

The `constinit` keyword was introduced in C++20 to prevent unintended dynamic initialization of variables with static or thread storage duration. It is neither `const` nor `constexpr`, so the variable can still be modified after the program starts.

```
int initialize_counter() {
    return 7;
}

constinit int global_counter = 7;

int main() {
    ++global_counter;
}
```

`constinit` is useful when an initial value must be available through static initialization while the variable itself must remain modifiable at runtime. If the value must remain constant throughout the object's lifetime and also be usable in constant expressions, `constexpr` is a more appropriate choice.

Using `constinit` for an ordinary local variable is not permitted. Its use is restricted to variables with static or thread storage duration.

### **Detecting the Evaluation Context with is_constant_evaluated**

The `std::is_constant_evaluated` function, introduced in C++20, determines whether the current function invocation is taking place during constant evaluation. It is useful for implementing different execution paths, such as a simpler path at compile time and a more optimized path at runtime.

```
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

This technique should be used carefully. Both paths should have consistent semantics, and differences in precision, boundary behavior, or overflow must not introduce hidden discrepancies between compile-time and runtime execution. An implementation should also never assume that every invocation of a `constexpr` function will execute at compile time.

## **C++26 Language Features**

### **Pack Indexing**

Pack Indexing, standardized through paper P2662R3, provides direct access to a specific element of a parameter pack. Before this feature, selecting a type or value from a pack generally required techniques such as `std::tuple_element`, template recursion, or helper lambdas.

Example of selecting a type:

```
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

Example of selecting an expression from a pack:

```
template <auto... Values>
consteval auto first_value() {
    return Values...[0];
}

static_assert(first_value<10, 20, 30>() == 10);
```

The pack index must be within the valid range and must result in a value that is permitted in the context where it is used. Accessing an empty pack or using an out-of-range index is invalid. In generic templates, the pack size or an appropriate condition should be checked before indexing.

```
template <typename... Types>
consteval bool has_first_type() {
    if constexpr (sizeof...(Types) == 0) {
        return false;
    } else {
        return sizeof(Types...[0]) > 0;
    }
}
```

Pack Indexing makes type-level code more readable, but it does not replace every pack operation. Fold expressions, expansions, or Expansion Statements are more appropriate when processing all pack elements. Furthermore, P2662R3 addresses type and expression packs. Support for template-template parameter packs is a separate topic and should not be assumed without checking the relevant standard version and compiler implementation.

### **Expansion Statements**

Paper P1306R5 introduces Expansion Statements, a structured mechanism for iterating over a collection of values or pack elements. This is a language feature rather than a library algorithm. Its recognized general form uses `template for`.

```
#include <array>
#include <cstddef>
#include <ranges>

consteval auto make_indices() {
    std::array<std::size_t, 4> result{};
    std::size_t position = 0;

    template for (constexpr auto index : std::views::iota(0, 4)) {
        result[position++] = static_cast<std::size_t>(index * index);
    }

    return result;
}

constexpr auto indices = make_indices();
static_assert(indices[0] == 0);
static_assert(indices[3] == 9);
```

In this pattern, the body is expanded for the elements of the template sequence. Expansion Statements can simplify many repetitive patterns based on index sequences, immediate lambdas, and pack expansions.

Important applications include:

- Performing an independent check for every type in a pack
- Generating compile-time registries or metadata
- Constructing tuples or arrays from member information
- Applying an operation to reflection members
- Generating precise diagnostic messages for multiple types

Expansion Statements are not a replacement for runtime loops. Their purpose is to perform compile-time expansion over a collection whose structure is known at compile time. When iterating over runtime input data, ordinary loops or standard algorithms remain the appropriate choices.

For final code, verify the range type, expansion rules, and compiler support against the standard draft and corresponding feature-test macro. Compiler implementations of this feature may not be released simultaneously or reach the same level of maturity at the same time.

### **Reflection and the std::meta Namespace**

Reflection, introduced through paper P2996R13, is one of the most fundamental changes in C++26. It allows programs to obtain structural information about language entities such as types, members, functions, variables, and templates during compilation.

In the proposed model, a reflection is represented by the `std::meta::info` type. The `^^` operator is used to reflect a language entity, while the splice operator, `[: ... :]`, is used to introduce the reflected entity into the program text. Reflection operations are performed through constant evaluation in contexts where permitted.

A conceptual example of inspecting a type's members:

```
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

This example demonstrates the general interaction between Reflection and Expansion Statements. The final `std::meta` APIs and their overloads must be checked against the exact standard library and compiler version in use. During the transition period, the naming or details of some APIs may change as a result of standard revisions and defect reports.

#### **Understanding Reflection and Splicing**

Reflection does not generate new code by itself. It first makes information about a language entity available to the program in the form of meta-information. That information can then be inspected, compared, or introduced into a language context through splicing.

These two concepts should be kept separate:

- **Reflection:** Converts a reference to a language entity into a meta-level value.
- **Splicing:** Uses a reflection to form part of a program in a permitted context.

This architecture differs from preprocessor macros. The preprocessor primarily manipulates tokens before syntactic analysis, whereas Reflection operates on recognized language entities and takes advantage of the language's type system and access rules.

#### **Practical Applications of Reflection**

Notable applications include:

- Building serializers and deserializers based on struct members
- Generating metadata for ORMs and data-access layers
- Generating bindings for C APIs or other languages
- Building schemas for messages and protocols
- Inspecting type-level contracts and attributes
- Generating comparison, printing, or structural inspection functions
- Automatically registering handlers and commands
- Building diagnostic tools with precise type and member information

Reflection should not be used as an excuse to disregard API design or encapsulation. Access to members remains subject to the language's access rules and the relevant context. Furthermore, generating complex code at compile time can increase build times and make debugging more difficult.

#### **Limitations of Reflection**

Reflection does not provide access to every implementation detail. The information exposed by the standard is limited to what is defined by the language model. Internal object layout, optimizer decisions, and ABI details are not necessarily observable.

Reflection is also not a complete serialization system by itself. Converting data into a stable format requires separate policies for schema versioning, field names, backward compatibility, encoding, input security, and error handling.

### **Generated static_assert Messages**

Paper P2741R3 relaxes the previous restrictions on `static_assert`. Before this change, the diagnostic message had to be a string literal. In C++26, the message can be constructed from a string-like object with the interface required by the standard and content that can be evaluated at compile time.

```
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

The conceptual usage pattern looks like this:

```
template <typename T>
struct serializer {
    static_assert(
        requires { typename T::serialization_tag; },
        message_holder<T>{}
    );
};
```

For a message that actually depends on a type's name, Reflection or a compile-time string-generation utility will generally be needed. The example above only demonstrates the required string-like structure, and its message is intentionally fixed. For a production implementation, verify the exact requirements for `size()`, `data()`, character type, and lifetime against the standard.

The main advantage of this feature is the ability to diagnose errors closer to their source. A library can provide information about a template parameter, an invalid value, or a violated contract instead of displaying a generic message. However, complex messages should not become so lengthy that compiler output is difficult to use.

### **Exception Support During Constant Evaluation**

Paper P3068R6 expands the ability to throw exceptions during constant evaluation. Previously, `throw` could cause constant-expression evaluation to fail, but constructing and catching exceptions in the usual way was not available in `constexpr` code.

In C++26, `try`/`catch` can be used in `constexpr` code, provided that the execution path and involved objects satisfy the restrictions of constant evaluation.

```
struct ParseError {
    constexpr ParseError() = default;
};

constexpr int parse_small_value(int value) {
    try {
        if (value < 0) {
            throw ParseError{};
        }

        return value;
    } catch (const ParseError&) {
        return -1;
    }
}

static_assert(parse_small_value(5) == 5);
static_assert(parse_small_value(-2) == -1);
```

This feature allows code shared between compile time and runtime to use a more natural error-handling model. However, catching an exception during constant evaluation should not be confused with converting every error into a default value. In sensitive APIs, failure should remain clearly observable, and invalid paths should not silently become valid values.

This feature also does not mean that every exception type, runtime operation, or side effect is permitted during constant evaluation. Object lifetime, memory allocation, and other core constant-expression restrictions still apply.

### **constexpr Placement New**

Paper P2747R2 permits the use of placement new during constant evaluation. This feature is important for implementing containers and algorithms that must construct objects in previously allocated storage.

```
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

Placement new is not the same as allocating new memory. It constructs an object in storage supplied by the caller. This distinction is important for low-level, memory-oriented containers.

In real code, alignment, storage size, object lifetime initiation, the number of constructed objects, and destruction must all be managed precisely. Incorrect pointer arithmetic or accessing storage before an object's lifetime begins can still result in invalid behavior. `std::construct_at` is also a higher-level and more suitable interface for many use cases. Placement new is valuable when more precise control over object construction is required.

### **constexpr Virtual Inheritance Support**

Paper P3533R2 removes restrictions on using virtual inheritance in `constexpr` functions and constructors. This change is important for class hierarchies that contain virtual bases and allows some more complex library structures to become usable in constant expressions.

```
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

In this example, `Final` is responsible for initializing the virtual base. This rule also applies at runtime and is not changed by `constexpr`.

This feature does not mean that every form of polymorphism is permitted in constant expressions. Virtual function calls, dynamic types, pointers, and object lifetimes must still comply with constant-evaluation rules. Furthermore, virtual inheritance should not be introduced solely to take advantage of `constexpr`. The complexity of object layout and hierarchy design must be evaluated independently of evaluation time.

### **constexpr Structured Bindings Support**

Paper P2686R5 expands the use of `constexpr` with structured bindings and addresses issues involving references resulting from bindings.

```
#include <array>

constexpr auto values = std::array{10, 20, 30};

constexpr auto [first, second, third] = values;

static_assert(first == 10);
static_assert(second == 20);
static_assert(third == 30);
```

This feature is particularly useful in code that decomposes tuple-like objects, arrays, or aggregates during compilation. The distinction between bindings to arrays, classes, and tuple-like types remains important. In the tuple-like case, bindings may refer to subobjects of the backing object. Lifetime rules and reference restrictions in constant expressions must not be overlooked.

## **Standard Library Support**

### **constexpr Algorithms and Stable Sorting**

Starting with C++20, many algorithms in `<algorithm>` and `<ranges>` gained `constexpr` support. Paper P2562R1 expands this support to a family of stable sorting algorithms:

- `std::stable_sort`
- `std::stable_partition`
- `std::inplace_merge`
- Their ranges counterparts

Example of compile-time sorting:

```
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

Stability means that the relative order of equivalent elements, according to the comparator, is preserved. This property is important when sorting records by a key and the original order serves as a secondary criterion.

During constant evaluation, an implementation may use a different algorithmic path than it uses at runtime, such as a path that does not require additional memory allocation. Therefore, runtime complexity or memory consumption should not be inferred directly from the compile-time implementation.

### **constexpr Containers and Memory Management**

Broad support for dynamic memory allocation during constant evaluation began with C++20. This change made it possible to use containers such as `std::vector` and `std::string` in compile-time computations, provided that allocated memory is properly released before constant evaluation ends and the final result satisfies the relevant requirements.

```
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

In C++26, paper P3372R3 further expands `constexpr` support for containers and adaptors. Support for each container and overload must be checked using the relevant feature-test macro and library documentation. Making containers `constexpr` does not mean that every API of every container becomes `constexpr`.

#### **Memory Rules During Constant Evaluation**

Dynamic allocation is permitted during constant evaluation, but pointers to allocated storage cannot be transferred across constant-evaluation boundaries arbitrarily. Memory allocated during evaluation must be released according to the standard's rules unless its ownership and storage model fall under another permitted case.

Consequently, a function that creates a local `std::vector`, uses it, and returns only a number or a `std::array` is an appropriate pattern. However, returning a pointer or reference to temporary memory allocated during constant evaluation is generally not permitted.

### **Memory Algorithms and Object Lifetimes**

Functions such as `std::construct_at`, `std::destroy_at`, and the family of uninitialized memory algorithms are important for developing `constexpr` capabilities. These functions help construct and destroy objects in raw storage and form the foundation of containers that must themselves be usable at compile time.

```
#include <memory>
#include <new>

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

Low-level examples such as this depend on object-lifetime details and pointer-conversion rules. In production code, ensure that every operation used during constant evaluation is permitted by the target standard version and implementation. If constructing objects in raw storage is unnecessary, standard containers are generally safer and simpler choices.

### **constexpr Mathematical Computations**

Some mathematical functions in the standard library gained `constexpr` support in C++23. Papers P0533R9 and subsequently P1383R2 expanded this support for functions in `<cmath>` and `<complex>`.

These features are useful for computing coefficients, geometric transformations, range checks, fixed numerical calculations, and lookup tables.

```
#include <cmath>

constexpr double diagonal(double width, double height) {
    return std::hypot(width, height);
}

static_assert(diagonal(3.0, 4.0) == 5.0);
```

Floating-point computations require attention to precision, rounding, input ranges, and potential differences in results across implementations. Direct floating-point comparisons are not always appropriate for exact assertions. When necessary, an algorithm-specific tolerance should be defined.

### **constexpr Formatting and Paper P3391R2**

Paper P3391R2, titled `constexpr std::format`, is designed to make formatting usable during constant evaluation. Architecturally, this feature complements dynamic `static_assert` messages and Reflection because it simplifies the generation of diagnostic text and metadata at compile time.

However, the paper's title should not be taken to mean that every overload, every user-defined formatter, every locale, or every formatting path is `constexpr` in every implementation and context. Restrictions related to locales, formatter types, and library support must be checked.

A targeted example for a library implementation that supports `constexpr std::format`:

```
#include <format>
#include <string>

constexpr auto make_message() {
    return std::format("value = {}", 42);
}

constexpr auto message = make_message();
static_assert(message == "value = 42");
```

This example requires actual library support for P3391R2. The presence of `-std=c++26` alone does not guarantee that the standard library implementation provides this feature.

### **Understanding std::constant_wrapper**

The `std::constant_wrapper` type, which entered the C++26 standard through paper P2781 and its subsequent revisions, is designed to carry a constant value in the form of a type. This utility can be useful in generic APIs, particularly when a function parameter must be made available to the implementation in a way that preserves its value at the type level.

```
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

This snippet illustrates only the idea of transferring a constant value through a wrapper. The exact alias names, constructors, and usage details must be checked against the final form of `std::constant_wrapper` in the target library. In practical designs, it is generally better for the wrapper's value to participate directly in deduction or overload resolution, avoiding manual duplication of the value.

#### **constant_wrapper vs. integral_constant**

`std::integral_constant`, introduced in C++11, provides a standard way to represent a constant value as a type and remains useful for numeric and Boolean values. `std::constant_wrapper` has a broader scope and can package values usable as template arguments through an interface more suitable for generic programming.

This utility does not introduce actual `constexpr` function parameters into the language. An ordinary function parameter does not become a constant expression inside the function body merely because its argument was constant at the call site. A wrapper provides a way to carry the value through a type and use template-related semantics.

### **Compile-Time Type Ordering**

The C++ standard does not provide a general, independent mechanism called "semantic sorting of all types." Types cannot simply be sorted like numbers merely because they have a corresponding `std::meta::info`, and such an ordering should not be used to determine domain-specific priority or ABI behavior.

In Reflection-based code, a collection of meta-information values can be gathered and sorted using explicit keys defined by the program. Examples include identifier names, annotations, trait values, or declaration order, when supported by the relevant API and standard rules. This is fundamentally different from having an intrinsic, standardized total ordering for all types.

For reliable ordering, define the key yourself. For example, each type can provide a `static constexpr int rank`, and the sorting algorithm can use that value. This approach avoids dependencies on implementation details or incorrect assumptions about reflection ordering.

## **Practical Design Patterns**

### **Compile-Time Validation and Error Detection**

One of the most valuable applications of compile-time programming is moving errors from runtime to compilation. Examples include checking dimensions, constant ranges, type compatibility, duplicate identifiers, string formats, and schema constraints.

```
#include <array>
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

When designing validators, keep conditions small and independent. An error message should identify the violated contract rather than simply state that "the type is invalid." In C++26, dynamic messages and Reflection can make diagnostics more precise.

### **Type and Schema Validation**

Systems such as serialization frameworks, ORMs, RPC systems, and message brokers generally have a schema that must remain compatible with C++ types. Traditionally, schema information has been maintained using traits, macros, or manual registration. Reflection can eliminate much of this repetition.

A reliable design should explicitly define the following policies:

- Which members are included in the schema?
- Can private members be used, and how is access managed?
- Are wire-format names different from C++ names or identical to them?
- How are renaming and field removal handled through versioning?
- How are unknown fields or default values handled?
- Is declaration order part of the contract, or are field names the only important factor?

Reflection is a tool for extracting metadata. Compatibility decisions and semantics remain the responsibility of the library design.

### **Code Generation and Static Registration**

Combining Reflection, Pack Indexing, and Expansion Statements can generate boilerplate at compile time. For example, descriptors can be built from a type's members, or a registration entry can be generated for every handler.

```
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

The example above demonstrates a simple pack-based registration pattern. In a Reflection-based implementation, names could be extracted from actual type metadata, eliminating the need to maintain strings manually.

Compile-time registration is appropriate for collections that are entirely known from the program's source code. If plugins are loaded at runtime or modules are discovered during execution, static registration cannot replace the corresponding runtime mechanism.

### **Separating Compile-Time and Runtime Responsibilities**

A suggested division of responsibilities is:

| Task                                         | Appropriate phase                               |
| -------------------------------------------- | ----------------------------------------------- |
| Checking type-level and constant contracts   | Compile time                                    |
| Generating fixed tables and metadata         | Compile time                                    |
| Validating fixed schemas                     | Compile time                                    |
| Reading files, networks, or user input       | Runtime or a separate build stage               |
| Processing large and variable datasets       | Runtime                                         |
| Loading plugins and discovering capabilities | Runtime                                         |
| Repeated computations dependent on input     | Runtime, unless the input is genuinely constant |

Compile-time computation is not free. Its cost is transferred to build time and can affect parallel builds, incremental compilation, and the developer experience.

## **Limitations and Tooling**

### **Limitations of Constant Evaluation**

The standard imposes semantic restrictions on constant evaluation, and compilers may also impose implementation and resource limits. Important considerations include:

- Not all I/O, operating-system, and network operations are permitted during constant evaluation.
- Runtime objects and non-constant state cannot be accessed arbitrarily at compile time.
- Pointers and references must refer to permitted objects with appropriate lifetimes.
- Dynamic allocation must comply with object-lifetime and memory-release rules.
- Certain operations involving unions, pointers, type punning, and raw memory have special restrictions.
- Calling a function whose semantics are exclusively runtime-based makes the constant-evaluation path invalid.
- Very large computations may exceed compiler limits on recursion depth, step count, memory, or evaluation time.

Numerical limits such as the number of permitted evaluation steps or template recursion depth are generally implementation-dependent and may also depend on compiler options. They should not be presented as fixed values mandated by the standard.

### **Feature-Test Macros and Detecting Support**

Use language and library feature-test macros to detect feature availability. Language macros generally use the `__cpp_` prefix, while library macros use the `__cpp_lib_` prefix. Library macros can be obtained from `<version>` or the relevant header.

Example of checking feature availability:

```
#include <version>

#if defined(__cpp_lib_constexpr_algorithms) && \
    __cpp_lib_constexpr_algorithms >= 202306L
#define HAS_CONSTEXPR_STABLE_SORT 1
#else
#define HAS_CONSTEXPR_STABLE_SORT 0
#endif
```

Macro values should be verified against current WG21 documentation and the target implementation. A macro value indicates the feature revision represented in the working draft; it does not guarantee the absence of bugs or complete support for every implementation detail.

Some related macros worth checking include:

| Feature                     | Detection macro or reference                                                  |
| --------------------------- | ----------------------------------------------------------------------------- |
| Pack Indexing               | `__cpp_pack_indexing`                                                         |
| Expansion Statements        | `__cpp_expansion_statements`                                                  |
| Reflection                  | `__cpp_reflection` and related library macros                                 |
| constexpr stable algorithms | `__cpp_lib_constexpr_algorithms`                                              |
| constexpr exceptions        | `__cpp_lib_constexpr_exceptions`                                              |
| constexpr math              | `__cpp_lib_constexpr_cmath`                                                   |
| constexpr format            | `__cpp_lib_format` or a feature-specific macro for the final library revision |
| constexpr containers        | Container-specific macros, such as `__cpp_lib_constexpr_deque`                |

This table is a starting point, not an exhaustive or definitive list of all macros. For each feature, verify the final name and value using SD-6, `<version>`, and compiler documentation. Some proposals may change during the standardization process.

### **Compiler Implementation Status**

C++26 support in compilers and standard libraries is being introduced gradually. A compiler may recognize the syntax of a feature while its accompanying standard library does not yet provide the corresponding APIs. A feature may also be available in an experimental version or development branch without being enabled in a stable release.

For an accurate assessment of a project:

- Record the exact compiler version.
- Check the standard library version separately.
- Use the appropriate standard option, such as `-std=c++2c`, or the equivalent option for the toolchain. The option name may change with the release of the final standard.
- Check feature-test macros using the same build configuration.
- Compile a minimal example for each feature in CI.
- Run tests across all supported toolchains.

The presence of `-std=c++2c` or `-std=c++26` alone does not guarantee that all language and library features have been implemented.

### **Debugging Compile-Time Failures**

Compile-time programming errors generally fall into three categories: violations of language rules, failures during constant evaluation, and compiler resource-limit exhaustion.

Practical debugging techniques include:

- First, convert a complex expression into a small `constexpr` function.
- Store intermediate values in `constexpr` variables and verify them using `static_assert`.
- In multi-stage templates, separate conditions using `if constexpr` so that invalid branches are not instantiated.
- Use `requires` and concepts to constrain template applicability.
- Keep `static_assert` messages short, precise, and close to the source of the error.
- With Reflection, first inspect the collection of meta-information values, then introduce the splicing or code-generation stage.
- If the compiler exceeds a step or depth limit, simplify the algorithm or make it iterative first. Increasing the limit should be a last resort.
- Test examples with more than one toolchain to identify differences between compilers and standard libraries.

A common point of confusion is that a branch of an ordinary `if` statement must still be syntactically and semantically valid during compilation, even if its condition is always false at runtime. To prevent the instantiation of a template-dependent branch, `if constexpr` is more appropriate.

### **Optimizing Build Costs**

Compile-time programming can increase build times and compiler memory consumption. Some useful strategies include:

- Avoid unnecessarily repeating shared constant computations in frequently included headers.
- Avoid deeply nested templates and unnecessary recursion.
- For large datasets, compare build-stage file generation with computations performed inside templates.
- Keep Reflection code within well-defined library boundaries.
- Convert generated output into simple structures that can be used efficiently at runtime whenever possible.
- Measure build time and memory consumption just as you would benchmark runtime performance.

Sometimes, an independent code-generation tool executed during the build stage is preferable to running an extremely expensive algorithm inside the compiler, especially when the input comes from an external file or the generated output needs to be cached.

## **Conclusion**

C++26 transforms compile-time programming from a collection of techniques based on `constexpr` and templates into a more powerful model for inspecting, generating, and composing program information. Pack Indexing and Expansion Statements simplify generic programming; Reflection enables structured introspection; dynamic `static_assert` messages improve diagnostics; and expanded `constexpr` support for exceptions, memory operations, and the standard library broadens the range of code that can execute during compilation.

Despite these advances, the underlying design principles remain unchanged: use constant evaluation for invariants, metadata, and genuinely constant inputs; keep environment-dependent operations and variable data processing at runtime; and measure build costs. Good compile-time code should not only be faster or safer, but also understandable, debuggable, and maintainable.

## **WG21 Papers and References**

The following papers are useful for studying the design, motivation, and wording of the features discussed above. The revision numbers listed alongside the direct links are the revisions referenced here. For final details, consult the latest revisions and the working draft.

- [P2662R3 — Pack Indexing](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2662r3.pdf?utm_source=chatgpt.com)
- [P1306R5 — Expansion Statements](https://wg21.link/P1306R5?utm_source=chatgpt.com)
- [P2996R13 — Reflection for C++26](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2996r13.html?utm_source=chatgpt.com)
- [P2741R3 — user-generated `static_assert` messages](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2741r3.pdf?utm_source=chatgpt.com)
- [P3068R6 — Allowing exception throwing in constant-evaluation](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p3068r6.html?utm_source=chatgpt.com)
- [P2747R2 — `constexpr` placement new](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2747r2.html?utm_source=chatgpt.com)
- [P3533R2 — `constexpr` virtual inheritance](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3533r2.html?utm_source=chatgpt.com)
- [P2686R5 — `constexpr` structured bindings and references to `constexpr` variables](https://wg21.org/mailing/2024-12/p2686r5/?utm_source=chatgpt.com)
- [P2562R1 — `constexpr` Stable Sorting](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2022/p2562r1.pdf?utm_source=chatgpt.com)
- [P3391R2 — `constexpr std::format`](https://www.open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3391r2.html?utm_source=chatgpt.com)

### **Additional Related Papers**

Some related topics are not directly covered by the papers listed above. To avoid incorrectly attributing features to the wrong proposals, the following supplementary references are also recommended:

- [P2781R9 — `std::constant_wrapper`](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2781r9.html?utm_source=chatgpt.com): The paper related to `std::constant_wrapper`; this feature is not the subject of P3391R2.
- [P3372R3 — constexpr containers and adaptors](https://wg21.link/P3372R3?utm_source=chatgpt.com): Expanding `constexpr` support for containers and adaptors.
- [P0533R9 — constexpr for `<cmath>` and `<cstdlib>`](https://wg21.link/P0533R9?utm_source=chatgpt.com): Expanding compile-time mathematical computations.
- [P1383R2 — More constexpr for `<cmath>` and `<complex>`](https://wg21.link/P1383R2?utm_source=chatgpt.com): Additional mathematical and complex-number functions available during constant evaluation.
- [SD-6 — Feature-Test Recommendations](https://isocpp.org/std/standing-documents/sd-6?utm_source=chatgpt.com): A reference for standard feature-detection macros.

**Reference accuracy note:** P3391R2 concerns making `std::format` `constexpr`, not `std::constant_wrapper`. The original paper for `std::constant_wrapper` is P2781 and its subsequent revisions. Furthermore, a general, intrinsic ordering of all types during constant evaluation should not be treated as an independent, guaranteed standard feature. If such ordering is required, the sorting key and its semantics must be explicitly defined in the program's design.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>