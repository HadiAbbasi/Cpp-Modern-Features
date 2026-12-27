<div align="center">

[🇺🇸 English](./other-core-language-changes.md) | [🇮🇷 فارسی](../../fa/cpp26/other-core-language-changes.md)

</div>

---
# **Other Core Language Changes in C++26**

## **Introduction**

In addition to major, widely recognized features such as Reflection, Contracts, and concurrency-related changes, the C++26 standard introduces a collection of smaller but important improvements to the Core Language.

At first glance, these changes may appear simple or even minor. However, many of them are designed to eliminate deprecated behavior, reduce ambiguity in language rules, prevent Undefined Behavior, improve the detection of programming errors, and harmonize compiler behavior.

These refinements are important for professional developers because some code that was valid in earlier versions of C++ may no longer be valid in C++26, or may acquire more precisely defined semantics. Other changes clarify existing rules without introducing new capabilities for programmers.

This document examines the changes across several areas:

- Refinements to Enumeration and Array rules
- Clarification of Aggregate Initialization and Initialization in Static Storage
- Changes to Lexing and Preprocessing
- Semantic changes to Using-declarators and Contracts
- Migration considerations for legacy projects moving to C++26

An important point is that not all the changes discussed here are of the same kind. Some remove deprecated features, some are corrections to existing standard rules, and others depend on newer language subsystems such as Contracts and Reflection.

## **Changes Related to Enumeration and Array**

### **Removal of Deprecated Arithmetic Conversions on Enumerations**

Standardization proposal: P2864R2 — Remove Deprecated Arithmetic Conversion on Enumerations From C++26

One of the changes in C++26 is the removal of deprecated arithmetic conversions involving Enumerations. This capability had existed in the language for a long time, but it was deprecated in C++20 and is now being removed to simplify the type-conversion rules.

#### **The Problem with Implicit Enumeration Conversions**

C++ has two main kinds of Enumeration:

- Unscoped Enumeration, declared using `enum`.
- Scoped Enumeration, declared using `enum class`.

An `enum class` has never allowed implicit conversion to numeric types. An Unscoped Enumeration, however, can be converted to a numeric type under certain conditions.

For example, the following code was valid in earlier versions of the language:

```cpp
enum Color {
    Red,
    Green,
    Blue
};

enum Status {
    Success,
    Failure
};

int main() {
    Color color = Red;
    Status status = Success;

    int result = color + 10;

    bool comparison = color == status;

    return result;
}
```

The main problem with this behavior is that two independent Enumerations, even when they have no conceptual relationship, can sometimes be combined in arithmetic or comparison operations.

For example, combining a `Color` value with a `Status` value is generally semantically illogical, but the older implicit-conversion rules could permit such operations.

#### **Changes in C++26**

Under P2864R2, arithmetic operations and Conditional Expressions that depend on the deprecated Enumeration conversions are no longer valid.

For example:

```cpp
enum First {
    A
};

enum Second {
    B
};

int main() {
    auto x = A + B;       // Error in C++26
    auto y = A + 10;      // Error in C++26
    auto z = A + 3.14;    // Error in C++26
}
```

In these examples, the compiler no longer permits values from different Enumerations, or combinations of an Enumeration and a Floating-point Type, to be used together through the deprecated arithmetic conversions.

This change also applies to Conditional Expressions whose result type depends on the same legacy conversions.

#### **The Correct Approach to Numeric Operations**

If you genuinely need the numeric value of an Unscoped Enumeration, you should perform the conversion explicitly.

The recommended approach is to use `static_cast`:

```cpp
enum Color {
    Red = 1,
    Green = 2,
    Blue = 3
};

int main() {
    Color color = Red;

    int numericValue = static_cast<int>(color);

    int result = numericValue + 10;

    return result;
}
```

Alternatively, when the exact numeric type is not important and the Enumeration supports a valid numeric conversion, Unary Plus can trigger Integer Promotion:

```cpp
enum Color {
    Red = 1,
    Green = 2,
    Blue = 3
};

int main() {
    Color color = Red;

    int numericValue = +color;

    return numericValue;
}
```

However, `static_cast` is generally more readable and is usually the better choice in professional code, particularly when converting between different types.

#### **Design Implications and Considerations**

This change is important for projects that use Enumerations as distinct types to represent states, categories, settings, and limited sets of values.

Practical recommendations include:

- Use `enum class` for Enumerations that should not be implicitly combined with numbers.
- Perform type conversions explicitly when numeric operations are required.
- Avoid directly combining unrelated Enumeration values.
- If arithmetic operations on an Enumeration are part of an API's design, implement them using appropriate operator overloads and clearly defined rules.

**Note:** Removing these conversions does not mean that Unscoped Enumerations are being removed, nor does it eliminate all permitted Integer Promotions involving them. The goal is to remove deprecated and ambiguous arithmetic-conversion paths, not every numeric conversion associated with Enumerations.

Source: [P2864R2 — Remove Deprecated Arithmetic Conversion on Enumerations](https://wg21.link/P2864R2?utm_source=chatgpt.com).

### **Removal of Deprecated Array Comparisons**

Standardization proposal: P2865R6 — Remove Deprecated Array Comparisons from C++26

Another important change in C++26 concerns direct comparisons of Arrays.

In C++, built-in Arrays are converted to Pointers to their first elements in many Expressions. This behavior is known as Array-to-Pointer Decay.

The problem arises when programmers assume that comparing two Arrays with operators such as `==` or `!=` compares their contents.

#### **Legacy Behavior**

For example:

```cpp
int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = first == second;

    return result;
}
```

In this code, the comparison is performed on the resulting Pointers, not on the Array elements.

Consequently, even if the contents of the two Arrays are identical, the comparison result is not necessarily `true`.

In fact, two independent Arrays are usually located at different memory addresses, and the Pointers produced by Array-to-Pointer Decay point to different locations.

#### **Status Across Language Versions**

Array comparisons were deprecated in C++20. One of the main reasons was that comparison design in C++20, particularly with the introduction of the Spaceship Operator, required more precise rules to prevent misleading implicit conversions.

C++26 removes these deprecated comparisons.

Therefore, code that relies on implicit conversion of two Arrays to Pointers for comparison should no longer be considered portable, valid C++26 code.

#### **The Correct Way to Compare Array Contents**

The appropriate way to compare the contents of two Arrays is to use standard algorithms or standard Containers.

For example, in C++20 and later, you can use `std::ranges::equal`:

```cpp
#include <array>
#include <ranges>

int main() {
    std::array<int, 3> first{1, 2, 3};
    std::array<int, 3> second{1, 2, 3};

    bool result = std::ranges::equal(first, second);

    return result ? 0 : 1;
}
```

You can also use `std::ranges::equal` with built-in Arrays:

```cpp
#include <algorithm>
#include <ranges>

int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = std::ranges::equal(first, second);

    return result ? 0 : 1;
}
```

This approach compares the elements of the two Ranges using Equality Comparison.

For projects targeting C++17 or earlier versions, `std::equal` is also a suitable option:

```cpp
#include <algorithm>

int main() {
    int first[] = {1, 2, 3};
    int second[] = {1, 2, 3};

    bool result = std::equal(
        std::begin(first),
        std::end(first),
        std::begin(second),
        std::end(second)
    );

    return result ? 0 : 1;
}
```

#### **Pointer Comparison vs. Content Comparison**

It is important to distinguish between the following concepts:

| Operation               | Meaning                                                         |
| ----------------------- | --------------------------------------------------------------- |
| Pointer Comparison      | Comparing addresses or permitted relationships between Pointers |
| Element-wise Comparison | Comparing the values of elements                                |
| Range Equality          | Checking whether two Ranges have equal elements and lengths     |

If the goal is to determine whether two Arrays contain the same data, Pointer comparison is not an appropriate solution.

Also, `std::memcmp` is not always a correct replacement for element comparison. Equality of an object's binary representation is not necessarily equivalent to semantic equality. Padding, internal Floating-point representations, and element types can all affect the result.

#### **Note on Null Pointer Constants**

The removal of Array comparisons should not be interpreted as the removal of all Pointer comparisons.

P2865R6 specifically targets deprecated Array-comparison behavior, while the issue of comparisons involving Null Pointer Constants is also considered separately when examining the changes.

Therefore, when migrating code, it is important to distinguish Array-to-Pointer Comparison from a valid Pointer comparison with `nullptr`.

Source: [P2865R6 — Remove Deprecated Array Comparisons](https://wg21.link/P2865R6?utm_source=chatgpt.com).

## **Changes to Initialization and Aggregate Rules**

### **Clarification of Brace Elision in Aggregate Initialization**

Standardization proposal: P3106R1 — Clarifying rules for brace elision in aggregate initialization

Aggregate Initialization is one of the important mechanisms in C++ for directly initializing Aggregate objects.

This capability has existed since the early versions of the language and became more significant in C++11 with the expansion of Aggregate and List Initialization rules.

One of its features is the ability to omit certain inner braces when initializing Aggregate members. This behavior is known as Brace Elision.

#### **Understanding Brace Elision**

Consider the following structures:

```cpp
struct Point {
    int x;
    int y;
};

struct Rectangle {
    Point topLeft;
    Point bottomRight;
};
```

The explicit initialization form is:

```cpp
int main() {
    Rectangle rectangle{
        {0, 0},
        {100, 100}
    };
}
```

However, C++ also allows the inner braces to be omitted under certain conditions:

```cpp
int main() {
    Rectangle rectangle{
        0, 0,
        100, 100
    };
}
```

In this case, the compiler distributes the Initializer List elements among the Aggregate's Subobjects in order.

This behavior can make code shorter, but with deeply nested Aggregates it can sometimes be difficult to determine which Subobject receives each value.

#### **The Problem with the Previous Rules**

P3106R1 was proposed to resolve an ambiguity in the wording of the standard related to Core Working Group Issue 2149.

The main issue concerned the relationship between the number of Initializer List elements, the number of Aggregate members, and the determination of the size of Arrays with unknown bounds.

Under certain circumstances, the standard's wording appeared to assume that each Initializer List element directly initialized one Aggregate member. However, when Brace Elision applies, an element at the surface level may contribute to the initialization of nested Subobjects.

Therefore, a simple one-to-one relationship between Initializer List elements and top-level Aggregate members does not always hold.

#### **An Important Example with Multidimensional Arrays**

Consider the following code:

```cpp
int values[][2] = {
    1, 2,
    3, 4,
    5, 6
};
```

In this example, the outer Array has no explicitly specified size, so the compiler must determine its size from the Initializer.

Given that the inner Array contains two elements, the values are grouped as follows:

```cpp
int values[3][2] = {
    {1, 2},
    {3, 4},
    {5, 6}
};
```

As a result, the outer Array has three elements.

The main point of P3106R1 is that the rules for determining the number of elements and applying Brace Elision must be consistent with this expected behavior and with common compiler implementations.

#### **The Change in C++26**

This proposal was not designed to change the language's behavior. Its purpose is to clarify and correct the wording of the standard.

P3106R1 was accepted as a Defect Report to resolve Core Issue 2149.

As a result, this change is primarily a correction to the interpretation of existing rules rather than a new capability that can only be used in C++26.

#### **Practical Recommendations**

To avoid errors caused by Brace Elision, it is preferable to use explicit braces in complex Aggregates.

For example:

```cpp
struct Matrix {
    int data[2][2];
};

int main() {
    Matrix matrix{
        {
            {1, 2},
            {3, 4}
        }
    };
}
```

This approach offers several advantages:

- The data structure is clearly visible.
- The relationship between values and Subobjects is explicit.
- The likelihood of mistakes when member order changes is reduced.
- The code is easier for other developers to understand.

**Note:** Brace Elision remains a valid language feature. P3106R1 does not remove it; the proposal simply makes the existing rules more precise.

Source: [P3106R1 — Clarifying rules for brace elision](https://wg21.link/P3106R1?utm_source=chatgpt.com).

### **Static Storage for Braced Initializers**

Standardization proposal: P2752R3 — Static storage for braced initializers

One interesting change in C++26 concerns the storage of the Backing Arrays used by `std::initializer_list`.

This change primarily affects implementation behavior and performance, and existing code will generally not need to be modified.

#### **Understanding std::initializer_list**

The `std::initializer_list<T>` type was introduced in C++11. It makes it possible to pass a collection of values to Constructors and functions.

For example:

```cpp
#include <initializer_list>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3, 4, 5};
}
```

In this example, the `std::vector` Constructor can receive the input values through `std::initializer_list<int>`.

An important point, however, is that `std::initializer_list` is not itself a data-owning Container.

In practice, this type is usually a lightweight View of a temporary Array containing `const T` elements.

#### **The Traditional Implementation Model**

The standard conceptually describes the construction of `std::initializer_list` as being similar to the creation of a temporary Array.

For example:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

int main() {
    process({1, 2, 3});
}
```

The conceptual implementation of this code is approximately equivalent to:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

int main() {
    const int backingArray[3] = {1, 2, 3};

    process({
        backingArray,
        backingArray + 3
    });
}
```

This code is only intended to illustrate the conceptual model. The actual `std::initializer_list` Constructor is not public, so programmers cannot directly invoke it with two Pointers.

In the traditional model, the Backing Array generally has temporary lifetime, and its lifetime is managed through the Lifetime Extension rules.

#### **The Performance Problem**

Suppose a function is defined as follows:

```cpp
#include <vector>

void process(std::vector<int> values);

int main() {
    process({1, 2, 3, 4, 5});
}
```

In such a situation, the traditional implementation may involve the following steps:

- Creating a Backing Array for the Initializer List
- Initializing the Array elements
- Constructing the Vector and transferring or copying the elements into its internal storage
- Ending the Backing Array's Lifetime

This process can consume Stack Space and involve additional operations.

The actual number of Copy and Move operations, however, depends on the data type, Constructors, and compiler optimizations.

#### **The Solution Proposed by P2752R3**

This proposal makes it possible to place the Backing Array in Static Storage, provided that the elements satisfy the conditions required for Static Initialization.

In other words, if all elements of the Backing Array can be initialized without requiring Dynamic Initialization, the implementation may place the Array in Static Storage.

For example:

```cpp
#include <initializer_list>

void process(std::initializer_list<int> values);

void example() {
    process({1, 2, 3, 4, 5});
}
```

In this example, the elements have type `int`, and their values are suitable for Static Initialization.

Consequently, the Backing Array can use Static Storage Duration.

#### **Important Limitation: Static Storage Does Not Mean an API Has Unlimited Lifetime**

One of the most important aspects of this change is the distinction between Storage Duration and the Lifetime expected by a function's contract.

You should not assume that every `std::initializer_list` in C++26 will necessarily have a Backing Array with unlimited Lifetime.

P2752R3 specifically concerns the possibility of Static Storage for Backing Arrays that satisfy the required conditions.

Furthermore, the proposal is not intended to change the Lifetime contracts of `std::initializer_list` in a way that would make retaining References or Iterators after the Backing Array's Lifetime has ended valid.

For example:

```cpp
#include <initializer_list>

std::initializer_list<int> saved;

void store(std::initializer_list<int> values) {
    saved = values;
}
```

Retaining such a View independently of the Lifetime of its backing data is not a safe design, and code should not rely on a possible Static Storage optimization.

#### **Considerations Related to Mutable Members**

One of the technical points examined in this proposal concerns the behavior of members declared with `mutable`.

Because the elements of a Backing Array have type `const T`, the presence of `mutable` members in a Class can matter when determining whether the Array can be placed in Static Storage and when considering the program's observable behavior.

For this reason, you should not conclude merely from the constness of the initial values that every data type is suitable for this optimization without restrictions.

#### **The Difference from Constexpr**

Placing a Backing Array in Static Storage does not necessarily mean that the operations are performed at Compile Time.

These concepts are independent:

| Concept                 | Purpose                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| Static Storage Duration | Determines the conceptual storage duration of an object                                       |
| Constant Initialization | Initialization during the Static Initialization phase                                         |
| Constant Expression     | Constraints on evaluating an Expression at Compile Time                                       |
| Constexpr               | A language mechanism for defining objects and functions that can be evaluated at Compile Time |

Therefore, Static Storage for Braced Initializers should not be equated with `constexpr std::initializer_list` or Compile-time Evaluation.

#### **When Does This Matter?**

This change is relevant to APIs that make extensive use of `std::initializer_list`, particularly in the following cases:

- Container Constructors
- Functions that receive collections of constant values
- Repeated Initializations in performance-sensitive paths
- Embedded applications with limited Stack Space

Nevertheless, `std::initializer_list` should be chosen based on API requirements, not merely in the expectation of reduced memory costs.

For example, if you need to Move non-copyable elements, `std::initializer_list` is generally not a suitable choice because the elements of its Backing Array are `const`.

Source: [P2752R3 — Static storage for braced initializers](https://wg21.link/P2752R3?utm_source=chatgpt.com).

## **Changes to Lexing and Preprocessing**

### **Eliminating Undefined Behavior from the Lexing Process**

Standardization proposal: P2621R3 — UB? In My Lexer?

One of the important goals in programming language design is to make compiler behavior predictable when processing Source Code.

In C++, the Translation process consists of several phases, with Lexing and Preprocessing being among the earliest and most important.

P2621R3 was proposed to eliminate certain cases of Undefined Behavior from the Lexing process.

#### **The Problem of Undefined Behavior in Lexing**

In C++, Undefined Behavior generally refers to an operation for which the standard imposes no requirements on the implementation's behavior.

This concept is more commonly associated with program execution. However, one interesting aspect of P2621R3 is that processing Source Code itself could also lead to Undefined Behavior under certain circumstances.

For example, combining Line Splicing with a Universal Character Name could produce such a situation.

#### **Understanding Translation Phases**

To understand this change, it is useful to know the first two Translation Phases.

In the first phase, the characters in the Source File are mapped to the Character Set used for translation, and certain preliminary processing takes place.

In the second phase, a Backslash at the end of a line, together with the Newline, joins physical lines into a single Logical Source Line.

This behavior is known as Line Splicing.

For example:

```cpp
int value = 10 + \
            20;
```

From the preprocessor's perspective, this code is approximately equivalent to:

```cpp
int value = 10 + 20;
```

This transformation occurs before ordinary Tokenization.

#### **What Is a Universal Character Name?**

A Universal Character Name, or UCN, is a way to represent Unicode characters in Source Code.

For example:

```cpp
int \u03B1 = 10;
```

In this code, `\u03B1` represents a Unicode Code Point.

Now suppose a Universal Character Name is formed as a result of Line Splicing:

```cpp
int \u\
03B1 = 10;
```

In this situation, joining the lines can produce a valid UCN.

Under the previous standard wording, some of these situations were specified as Undefined Behavior.

#### **The Second Problem: Forming a UCN Through Macro Expansion**

Another issue arises when Token Pasting with the `##` Operator produces a sequence that becomes a UCN under the Lexing rules.

For example:

```cpp
#define CONCAT(x, y) x ## y

int main() {
    int value = 0;

    // Illustrative preprocessing example
}
```

In the examples provided by P2621R3, this issue is examined through combinations of Backslashes and UCN sequences during Macro Expansion.

The main problem is that the Lexing rules must explicitly determine how such sequences are processed.

#### **The P2621R3 Solution**

This proposal explicitly defines some situations that were previously considered Undefined Behavior, or makes them Ill-formed where necessary.

The most important cases include:

- Specifying the behavior of Universal Character Names formed through Line Splicing
- Specifying the behavior of UCNs formed as a result of Token Pasting
- Eliminating Undefined Behavior associated with certain incomplete Source Files

For example, valid behavior is defined for UCNs formed through Line Splicing.

In addition, a non-empty Source File that does not end with a Newline is processed as though an additional Newline were present at its end.

#### **Why Is This Change Important?**

This correction offers several important benefits:

- Preprocessor behavior becomes more predictable.
- Differences in compiler behavior under certain circumstances are reduced.
- The standard no longer relies on Undefined Behavior for certain Source Code inputs.
- Compiler Frontend implementations become simpler and more consistent.

#### **Impact on Developers**

Most ordinary projects will not need to change their code.

However, developers working on the following tools should pay attention to this change:

- Compiler Frontends
- Preprocessors
- Source Code Generators
- Macro Metaprogramming Tools
- Source Code Analysis and Transformation Tools

**Note:** P2621R3 does not eliminate all Undefined Behavior related to Lexing. It corrects a specific set of cases, and eliminating all Undefined Behavior from the language remains a much broader undertaking.

Source: [P2621R3 — UB? In My Lexer?](https://wg21.link/P2621R3?utm_source=chatgpt.com).

### **Making String Literals with Non-encodable Characters Ill-formed**

Standardization proposal: P1854R4 — Making non-encodable string literals ill-formed

Encoding management is one of the more complex topics in C++.

The language supports different kinds of Character and String Literals, but the Encoding used to represent characters depends on the Literal type and the implementation environment.

P1854R4 was proposed to prevent Encoding ambiguity and clarify the status of characters that cannot be represented.

#### **Understanding Literal Encoding**

C++ provides several kinds of String Literals:

| Literal Type | Prefix    | Character Type |
| ------------ | --------- | -------------- |
| Ordinary     | No prefix | `char`         |
| UTF-8        | `u8`      | `char8_t`      |
| UTF-16       | `u`       | `char16_t`     |
| UTF-32       | `U`       | `char32_t`     |
| Wide         | `L`       | `wchar_t`      |

For example:

```cpp
const char* ordinary = "Hello";

const char8_t* utf8 = u8"Hello";

const char16_t* utf16 = u"Hello";

const char32_t* utf32 = U"Hello";

const wchar_t* wide = L"Hello";
```

Each Literal type has its own Encoding rules.

For example, an Ordinary String Literal uses the Execution Encoding, while a UTF-8 String Literal uses UTF-8 Encoding.

#### **The Problem of Non-encodable Characters**

Suppose the Source Code contains a Unicode character that cannot be represented in the Literal Encoding being used.

In such a situation, the compiler must determine how that character is converted to the target Encoding.

In previous versions of the standard, some of these cases were classified as Conditionally-supported.

This meant that an implementation could choose not to support such cases or could provide specific behavior for them.

As a result, a Source File might be accepted by one compiler but rejected by another.

#### **The P1854R4 Change**

This proposal specifies characters that cannot be represented in the relevant Literal Encoding as Ill-formed in the corresponding Character and String Literals.

For example, if an Ordinary String Literal contains a character that cannot be represented in the Execution Encoding, the program can no longer rely on optional compiler support.

This is particularly important for non-ASCII characters.

#### **Differences Between Encodings**

It is important to understand that a character being non-encodable does not mean that it is invalid in every kind of String Literal.

For example, a Unicode character might not be representable in an Ordinary String Literal but could still be valid in a UTF-8 String Literal.

For this reason, using the correct Literal Prefixes is important.

For example:

```cpp
#include <string_view>

int main() {
    std::u8string_view message = u8"سلام";

    return message.empty();
}
```

This code uses a UTF-8 String Literal and stores it in a `std::u8string_view`.

In C++20, the `char8_t` type and UTF-8 String Literals with the `u8` prefix were introduced.

#### **Note on Unicode Escape Sequences**

The presence of an Escape Sequence alone does not guarantee that every kind of Literal can represent the intended value.

For example, the following two concepts must be distinguished:

- Encoding a character that actually appears in the Source File
- Initializing Code Units using a Numeric Escape Sequence

In addition to restrictions involving non-encodable characters, P1854R4 also considers restrictions on Multi-character Literals to reduce visual ambiguity caused by Graphemes formed from multiple Code Points.

Therefore, it is incorrect to assume that every Encoding problem can be solved simply by replacing actual characters with Escape Sequences.

#### **Practical Recommendations**

For projects that handle multilingual text:

- Configure Source Code files consistently to use UTF-8 Encoding.
- Use `u8` Literals for UTF-8 data.
- Distinguish between `char`, `char8_t`, and `wchar_t`.
- Manage the Encoding of program input and output independently.
- Avoid unnecessary dependencies on the operating system's or compiler's default Encoding.

**Note:** A UTF-8 Source File does not automatically make every String Literal in the program UTF-8. Literal Encoding and Source File Encoding are two independent concepts.

Sources:

- [P1854R4 — Making non-encodable string literals ill-formed](https://wg21.link/P1854R4?utm_source=chatgpt.com)
- [C++ String Literals](https://en.cppreference.com/w/cpp/language/string_literal?utm_source=chatgpt.com).

### **Introducing the Oxford Variadic Comma**

Standardization proposal: P3176R1 — The Oxford variadic comma

One of the smaller but useful changes in C++26 concerns the Syntax of C-style Variadic Functions.

In C++, Variadic Functions are functions that can accept a variable number of Arguments.

This capability has existed since the earliest versions of the language, and one of its well-known applications is implementing functions such as `printf`.

#### **The Older Syntax**

In some older versions of C++, it was possible to declare a Variadic Function without a Comma before the Ellipsis:

```cpp
int printValues(int count...);
```

This Syntax has historically existed in C++, but it is not compatible with the standard Syntax of the C language.

In C, a Comma before the Ellipsis is required when declaring a Variadic Function.

Therefore, the following Syntax is the standard and portable form:

```cpp
int printValues(int count, ...);
```

#### **The P3176R1 Change**

This proposal deprecates the Syntax that uses an Ellipsis without a preceding Comma.

Therefore, the following code is deprecated in C++26:

```cpp
int oldStyle(int count...);
```

Whereas the following code remains valid and is recommended:

```cpp
int modernStyle(int count, ...);
```

Declaring a Variadic Function without any named Parameters is also still valid:

```cpp
int logMessage(...);
```

#### **The Difference from Variadic Templates**

A common misconception is that this change also affects Variadic Templates.

However, these are two completely different mechanisms.

Variadic Templates were introduced in C++11 and make it possible to accept collections of Template Parameters or Function Arguments.

For example:

```cpp
template <typename... Args>
void printAll(Args... args) {
    // Process the parameter pack
}
```

In this example, the Ellipsis is part of the Syntax for a Parameter Pack and is unrelated to the Ellipsis used in C-style Variadic Functions.

Therefore, Variadic Template code is not affected by this proposal's deprecation.

#### **Syntax Comparison**

| Syntax                               | Status              |
| ------------------------------------ | ------------------- |
| `void f(int, ...);`                  | Valid               |
| `void f(...);`                       | Valid               |
| `void f(int...);`                    | Deprecated in C++26 |
| `template<class... T> void f(T...);` | Valid               |
| `void f(auto...);`                   | Valid since C++20   |

#### **Why Does the Comma Matter?**

Requiring the Comma offers several advantages:

- Greater consistency with the C language
- Less ambiguity when identifying the Ellipsis
- More consistent Syntax for Function Declarations
- Freeing up syntactic space for potential future language developments

Another important point is that P3176R1 chose deprecation rather than immediately removing the older Syntax.

Therefore, the presence of this Syntax in legacy code does not necessarily mean that compilation will fail, but it is advisable to update it before it is potentially removed in a future version.

#### **Design Considerations**

In modern C++, it is preferable to use Variadic Templates when designing Variadic APIs, unless there is a genuine need for C-style Variadic Functions.

Variadic Templates provide advantages such as Type Safety, Compile-time capabilities, and correct Argument Forwarding.

For example:

```cpp
#include <utility>

template <typename... Args>
void process(Args&&... args) {
    // Process arguments with perfect forwarding
    (void)sizeof...(args);
}
```

This approach is safer and more flexible than C-style Variadic Functions.

Source: [P3176R1 — The Oxford variadic comma](https://wg21.link/P3176R1?utm_source=chatgpt.com).

## **Other Language Semantic Changes**

### **Selectively Transparent Using-declarators**

Standardization proposal: P4466R2 — Selectively transparent using-declarators

One of the changes related to Reflection in C++26 concerns how `using-declarator`s behave when Reflection is performed.

To understand this change, we should first examine the role of `using-declaration`s and their relationship with Name Lookup.

#### **Understanding Using-declarations**

In C++, a `using` declaration can introduce the name of an Entity from another Scope into the current Scope.

For example:

```cpp
namespace Library {
    void process();
}

namespace Application {
    using Library::process;

    void run() {
        process();
    }
}
```

In this example, the `process` function from the `Library` Namespace becomes accessible in the `Application` Scope.

This declaration does not create a new function; it makes the name of an existing function available in another Scope.

#### **The Problem with Reflection**

Reflection in C++26 makes it possible to inspect structural information about a program at Compile Time.

This capability works through the Reflection Operator and facilities provided by `std::meta`.

For example:

```cpp
#include <meta>

namespace Library {
    void process();
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

In this example, Reflection of the `process` function is produced.

However, when Modules are used, a Library Entity may be exported into another Namespace through a `using-declaration`.

In such situations, Reflection on the exported name may encounter the `using-declarator` itself rather than the original Entity.

Under the initial Reflection rules, obtaining Reflection directly from such `using-declarator`s was not permitted.

This could lead to differences between certain patterns based on `#include` and those based on `import`.

#### **The P4466R2 Solution**

This proposal introduces a limited exception for Reflection on `using-declarator`s.

Under this design, if the name introduced by a `using-declarator` refers to the original Entity in the same Namespace, or in the relevant Inline and Unnamed Namespaces, without requiring that `using-declarator`, Reflection can access the original Entity.

For example:

```cpp
namespace Library {
    void process();

    using Library::process;
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

In this example, Reflection refers to the original function.

This situation can also be valid in the presence of an Inline Namespace:

```cpp
namespace Library {
    inline namespace Version {
        void process();
    }

    using Version::process;
}

constexpr std::meta::info reflected =
    ^^Library::process;
```

This behavior is particularly important for Libraries that use Inline Namespaces to manage Versioning.

#### **Cases That Remain Invalid**

The transparency introduced by this proposal is not universal.

For example, if an Entity is introduced into the current Namespace from another Namespace, the mere presence of a `using-declaration` does not mean that Reflection on it is permitted:

```cpp
namespace Library {
    void process();
}

using Library::process;

// This reflection remains ill-formed under P4466R2.
constexpr std::meta::info reflected = ^^process;
```

Similarly, `using-declaration`s involving Base Classes are not automatically covered by this transparency:

```cpp
struct Base {
    void process();
};

struct Derived : Base {
    using Base::process;
};

// This reflection remains ill-formed.
constexpr std::meta::info reflected = ^^Derived::process;
```

#### **The Difference Between Transparency and Entity Identity**

An important point is that a Reflection-transparent `using-declarator` is not necessarily removed entirely from the structural information about a program.

The goal is to allow Reflection directly on a name that refers to the original Entity in the relevant Scope to identify that original Entity.

Nevertheless, structural Reflection facilities may still be able to expose information about the `using-declarator` through appropriate Scope-member traversal mechanisms.

This distinction is important for developers of Code Generation tools, Library Introspection, and Metaprogramming systems.

#### **Practical Applications**

This change is useful for:

- Libraries that use Inline Namespaces.
- Modules that export standard or custom Entities through `using-declarations`.
- Reflection tools for inspecting APIs.
- Automatic Binding and Wrapper Generation tools.
- Compile-time Introspection systems.

**Note:** P4466R2 is a limited change to the interaction between Reflection and Name Lookup. It does not make unrestricted Reflection on every `using-declaration` possible.

Source: [P4466R2 — Selectively transparent using-declarators](https://wg21.link/P4466R2?utm_source=chatgpt.com).

### **The Always-Enforced Label for Contract Evaluation**

Standardization proposal: P4451R2 — Early Adoption of an Always-Enforced Label

Contracts are one of the important C++26 features for expressing and checking conditions associated with function behavior.

The purpose of Contracts is to let programmers express expectations about a function's inputs, outputs, and execution conditions directly in its Declaration.

P4451R2 addresses an important question concerning this feature: how can we guarantee that a Contract Assertion is never ignored under any Build configuration and that program execution terminates if it is violated?

#### **Understanding Contract Assertions**

The Contracts design provides three main mechanisms for defining Assertions:

- Precondition, to specify the conditions required before a function executes
- Postcondition, to specify the expected conditions after a function executes
- `contract_assert`, to check a condition at a specific point in a function body

For example:

```cpp
int divide(int numerator, int denominator)
    pre(denominator != 0)
{
    return numerator / denominator;
}
```

In this example, the Precondition specifies that `denominator` must not be zero.

This Contract is part of the API design and specifies the caller's responsibility when invoking the function.

#### **The Problem with Evaluation Semantics**

One important aspect of the C++26 Contracts design is that the Evaluation Semantics of an Assertion can be affected by implementation and Build settings.

The underlying Contracts design provides different ways to check or handle Contract violations.

These include:

| Evaluation Semantic | General Behavior                                               |
| ------------------- | -------------------------------------------------------------- |
| `ignore`            | The Assertion is not evaluated                                 |
| `observe`           | A Contract violation is observed without requiring termination |
| `enforce`           | A violation is handled with terminating behavior               |
| `quick_enforce`     | A violation is handled with faster terminating behavior        |

The exact details of these Semantics are specified by the Contracts standard.

The problem is that if the Semantic is selected only at the Build level, a Library author cannot specify in the Source Code itself that a particular Assertion must always be evaluated.

For example, a security-critical Precondition may be essential to the correct operation of a function, and ignoring it may be unacceptable.

#### **The P4451R2 Solution**

This proposal introduces a standard Label that restricts the available Evaluation Semantics to terminating behaviors.

The name of this Label is:

`std::contracts::controls::enforced`

To use it, the Syntax for Contract Assertions is extended as follows:

```cpp
#include <contracts>

int divide(int numerator, int denominator)
    pre<std::contracts::controls::enforced>(
        denominator != 0
    )
{
    return numerator / denominator;
}
```

In this example, the Precondition is marked with the `enforced` Label.

As a result, the Assertion cannot be evaluated using `ignore` or `observe`; its Evaluation Semantic must instead be selected from the terminating Semantics.

#### **Using It in a Postcondition**

This Label can also be used for Postconditions:

```cpp
#include <contracts>

int calculate(int value)
    pre<std::contracts::controls::enforced>(
        value > 0
    )
    post<std::contracts::controls::enforced>(
        result : result > 0
    )
{
    return value * 2;
}
```

In this example, both the input condition and the output condition must be checked using a terminating Semantic.

#### **Using It with contract_assert**

This capability can also be used for Assertions inside a function body:

```cpp
#include <contracts>

void process(int value) {
    contract_assert<
        std::contracts::controls::enforced
    >(value >= 0);

    // Process the value
}
```

This approach is useful for checking Invariants and conditions that must hold at specific points during function execution.

#### **Using a Namespace Alias**

Because the Label is found through ordinary Name Lookup, it is also possible to use a Namespace Alias:

```cpp
#include <contracts>

namespace contract_controls =
    std::contracts::controls;

int process(int value)
    pre<contract_controls::enforced>(value > 0)
{
    return value;
}
```

This approach can improve readability in code containing many Contracts.

#### **The Difference from Ordinary Enforcement**

It is important to understand that using `enforced` is not merely a suggestion to the compiler.

Its purpose is to restrict the available Evaluation Semantics. Therefore, Build settings must not be able to change a marked Assertion into a mode that allows program execution to continue after a violation.

This feature is particularly important for Contracts whose violation must cause program termination.

#### **Limitations and Design Considerations**

Always-Enforced Assertions should be used carefully.

Several important points include:

- Terminating Assertions can affect the program's ability to recover.
- Continuously checking expensive Contracts can reduce Performance.
- Excessive use of terminating Assertions can make program behavior unnecessarily strict in response to recoverable errors.
- Contracts are not a complete replacement for Exception Handling or Input Validation at trust boundaries.
- Public APIs should clearly specify the responsibilities associated with their Preconditions and Contract violations.

Contracts should also be used to express and check logical conditions, not to perform operations with Side Effects.

**Standardization note:** P4451R2 is a supplementary development based on Contracts. This proposal was revised in November 2026 under the final name `std::contracts::controls::enforced` and entered the C++26 standardization process. To determine its final status, the relevant Revision and Working Draft of the standard must also be considered.

Sources:

- [P4451R2 — Early Adoption of an Always-Enforced Label](https://wg21.link/P4451R2?utm_source=chatgpt.com)
- [P3400R5 — Contract Assertion Controls](https://wg21.link/P3400R5?utm_source=chatgpt.com).

### **Correcting Const-ification in Contract Splice Expressions**

Standardization proposal: P3598R0 — CWG 3158: const-ification of Splice Expressions

One advanced topic in the interaction between Reflection and Contracts is how variables accessed within a Contract Assertion are treated.

This issue concerns a concept known as Const-ification.

#### **Understanding Const-ification**

In the Contracts design, rules exist to treat the types of external variables as `const` under certain conditions, preventing unintended modifications to program state while evaluating an Assertion.

For example:

```cpp
void process(int value)
    pre((++value, true))
{
}
```

In this example, attempting to modify the parameter in the Precondition is not permitted.

This restriction helps ensure that evaluating a Contract does not modify program state.

#### **The Problem with Splice Expressions**

Reflection in C++26 also makes it possible to create Expressions through the Splice Operator.

This Syntax has the following form:

```cpp
[: reflection :]
```

For example:

```cpp
#include <meta>

void process(int value)
    pre(([:^^value:] > 0))
{
}
```

In this example, the Splice Expression uses Reflection of the `value` variable to create an Expression.

The problem addressed by CWG 3158 was that the initial Splice Expression rules did not fully apply the same Const-ification rules used for Id-expressions.

#### **An Example of the Problem**

The following code illustrates the intended behavioral difference:

```cpp
#include <meta>

void process(int value)
    pre((++value, true))
    pre((++[:^value:], true))
{
}
```

The Id-expression referring to `value` is treated as `const`, so modifying it is an error.

However, under the initial rules, a Splice Expression referring to the same variable could operate without the same restriction being applied.

This difference could turn Reflection into an unintended way of bypassing the restrictions on Const-ification.

#### **The CWG 3158 Solution**

P3598R0 proposes that when a Splice Expression in a Contract Assertion refers to a Reflection of a Variable or Structured Binding, the same Const-ification rules used for an Id-expression should apply.

In other words, if the referenced variable was declared outside the Contract Assertion, the type produced by the Splice Expression should also be adjusted by adding `const`.

This change makes the following two approaches consistent in terms of restrictions on modifying program state:

- Direct access through an Id-expression
- Indirect access through a Splice Expression

#### **Why Preventing Changes to Container State Matters**

One important application of this correction is preventing unintended modifications to Containers within Contract Assertions.

For example, suppose a function is designed as follows:

```cpp
#include <map>

void process(std::map<int, int>& values, int key)
    pre(values[key] >= 0)
{
}
```

In this example, `std::map`'s `operator[]` can create a new Element if the Key does not exist.

Therefore, using this Expression in a Precondition can modify the state of the Container.

If Const-ification is applied correctly, mutating access to the Container through such an Assertion will not be permitted.

This is important because Contract Assertions should be used to check conditions, not to modify program state.

#### **The Difference from Reflection**

An important point is that this change does not alter the fundamental nature of Reflection.

Reflection still provides information about Entities at Compile Time.

The correction concerns the Expression produced by Splicing—that is, the point at which Reflection is transformed into an actual Expression in the Contract.

Therefore, Const-ification should not be confused with changing the type of Reflection Metadata.

#### **Limitations and Practical Considerations**

- This correction concerns Variables and Structured Bindings.
- Its purpose is to make Splice Expression behavior consistent with Id-expressions.
- Const-ification alone does not eliminate every possible Side Effect in a Contract.
- Functions called within Assertions should also be examined for Side Effects.
- Reflection should not be treated as a way to bypass Contract restrictions.

**Standardization note:** P3598R0 is a document related to CWG Issue 3158 that records the proposed solution and correction. It should not be mistaken for an entirely new, independent Reflection feature simply because this Revision was published.

Sources:

- [P3598R0 — CWG 3158](https://wg21.link/P3598R0?utm_source=chatgpt.com)
- [P2996 — Reflection for C++26](https://wg21.link/P2996R13?utm_source=chatgpt.com).

## **Migration and Compatibility with Previous Versions**

### **Reviewing Source Compatibility**

One of the most important considerations when adopting C++26 is reviewing code that was valid in earlier language versions but has become Deprecated or Ill-formed in the new version.

Not all the changes examined here have the same impact on Source Compatibility.

For example, removing Arithmetic Conversions involving Enumerations can directly cause compilation errors, whereas Static Storage for Braced Initializers is primarily an implementation-level change.

#### **Categorizing the Impact of Changes**

| Change                                             | Type of Impact                           | Recommended Action                       |
| -------------------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Removal of Arithmetic Conversions for Enumerations | Breaks Source Compatibility              | Use explicit conversions                 |
| Removal of Array Comparisons                       | Breaks Source Compatibility              | Use Range Algorithms                     |
| Brace Elision                                      | Clarification of existing rules          | Review complex Aggregate Initializations |
| Static Storage for Initializer Lists               | Primarily an implementation change       | Review Lifetime dependencies             |
| Elimination of UB in Lexing                        | Correction to Source processing behavior | Review code-generation tools             |
| Non-encodable String Literals                      | Stricter validation                      | Review file Encodings                    |
| Oxford Variadic Comma                              | Deprecation                              | Add the Comma                            |
| Selectively Transparent Using-declarators          | Reflection enhancement                   | Review Module-based code                 |
| Always-Enforced Label                              | Contracts enhancement                    | Review Contract design                   |
| Splice Const-ification                             | Reflection and Contracts correction      | Review Assertions using Reflection       |

#### **Migrating Enumerations**

In legacy projects, it is advisable to review all Expressions that directly combine different Enumerations or combine Enumerations with numbers.

For example:

```cpp
enum ErrorCode {
    Success = 0,
    Failure = 1
};

enum Priority {
    Low = 1,
    High = 2
};

int main() {
    ErrorCode error = Failure;

    // Explicit conversion
    int numericError = static_cast<int>(error);

    return numericError;
}
```

If arithmetic operations on Enumerations are repeated throughout the project, you can define a dedicated conversion function for them.

#### **Migrating Array Comparisons**

In projects that use built-in Arrays, direct Array comparisons should be reviewed.

To compare Array contents, using `std::ranges::equal` is recommended in C++20 and later.

Also, if the intention is to compare addresses, the relevant Pointer should be used explicitly and independently of Array Comparison.

#### **Migrating Variadic Functions**

In legacy projects, it is useful to search for patterns such as:

```cpp
void log(int count...);
```

and convert them to the standard Syntax:

```cpp
void log(int count, ...);
```

This change is straightforward and generally has no effect on Runtime behavior.

#### **Migrating String Literals**

For multilingual projects, the following points are particularly important:

- Source Code file Encoding
- Differences between Ordinary and UTF String Literals
- Correct use of `char8_t`
- Encoding conversion at input and output boundaries
- Appropriate use of Escape Sequences

It is preferable to manage the project's file Encoding consistently through the Build System and Editor.

### **Reviewing Diagnostics and Compiler Differences**

One important consideration when using C++26 is that compiler support for new features is neither simultaneous nor uniform.

It is also important to distinguish between the following:

- Full implementation of a Proposal
- Partial or incomplete implementation
- Support in a particular Compiler Version
- Acceptance of a Defect Report for earlier language versions
- Diagnostics for deprecated Syntax

For example, a compiler may implement P2864R2 but still not support P4466R2.

Therefore, simply using an option such as `-std=c++26` or `-std=c++2c` does not guarantee that every feature of the standard is available.

#### **The Difference Between Deprecation and Error**

A common mistake when reviewing Diagnostics is to interpret every Warning about a deprecated feature as a definite error in the new language version.

These are two different situations:

| Status                 | Meaning                                                                        |
| ---------------------- | ------------------------------------------------------------------------------ |
| Valid                  | The program conforms to the language standard                                  |
| Deprecated             | The program is still valid, but using the feature is discouraged               |
| Ill-formed             | The program violates the language rules                                        |
| Undefined Behavior     | The standard does not guarantee a specific behavior for program execution      |
| Implementation-defined | The implementation must document its chosen behavior                           |
| Unspecified            | The standard does not specify which of several permitted behaviors is selected |

For example, the old C-style Variadic Syntax without a Comma is Deprecated in C++26, but the form with a Comma remains valid.

By contrast, arithmetic operations that depend on removed Arithmetic Conversions for Enumerations can no longer be relied upon.

#### **Using a Compiler Feature Matrix**

The following resources can be used to check actual implementation status:

- [cppreference — C++26 Compiler Support](https://en.cppreference.com/w/cpp/compiler_support/26?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [WG21 Paper Index](https://wg21.link/?utm_source=chatgpt.com)

For large projects in particular, it is advisable to explicitly control the Compiler Version used in CI and the compiler versions used by developers.

#### **Enabling Warnings**

To identify potential migration issues, enabling relevant warnings for Deprecation and Type Conversion is useful.

For example, with GCC and Clang, you can use the following options:

```bash
g++ -std=c++26 \
    -Wall \
    -Wextra \
    -Wdeprecated \
    -Wconversion \
    -pedantic \
    main.cpp
```

However, option names and Diagnostic coverage may vary between compilers.

Warnings are also not a substitute for testing with the target standard and Compiler Version.

### **The Difference Between a Defect Report and a New C++26 Feature**

One of the most important points in understanding C++26 changes is distinguishing between a Defect Report and a Language Evolution Proposal.

These two concepts differ in purpose and in their impact on previous standard versions.

#### **Understanding Defect Reports**

A Defect Report, or DR, is issued to correct a problem in an already published version of the standard.

Such problems may include:

- Ambiguity in the standard's wording
- Contradictions between two sections of the standard
- Incomplete descriptions of behavior
- Differences between the committee's intent and the standard's wording
- Errors in language or Library rules

In many cases, DR corrections are also applied to earlier standard versions.

For example, if a DR concerning C++11 is accepted, compilers may apply that correction even when compiling in C++11 mode.

For this reason, actual compiler behavior is not always strictly limited to the original wording of the version selected using `-std`.

#### **Understanding Feature Proposals**

In contrast, a Feature Proposal is intended to introduce a new capability or make an evolutionary change to the language.

Such a proposal may:

- Introduce new Syntax.
- Change the behavior of an Expression.
- Add a new capability to Reflection.
- Modify the restrictions of an existing mechanism.
- Remove a Deprecated feature.

Not all Feature Proposals are DRs, and you should not assume that their changes also apply to earlier standard versions.

#### **Categorizing the Proposals Examined**

| Proposal | Subject                                            | Nature of Change                |
| -------- | -------------------------------------------------- | ------------------------------- |
| P2864R2  | Removal of Arithmetic Conversions for Enumerations | Removal of a Deprecated feature |
| P2865R6  | Removal of Array Comparisons                       | Removal of a Deprecated feature |
| P3106R1  | Clarification of Brace Elision                     | Defect Report                   |
| P2752R3  | Static Storage for Braced Initializers             | Defect Report                   |
| P2621R3  | Elimination of UB in Lexing                        | Language rule correction        |
| P1854R4  | Non-encodable String Literals                      | Defect Report                   |
| P3176R1  | Oxford Variadic Comma                              | Deprecation                     |
| P4466R2  | Selectively Transparent Using-declarators          | Reflection enhancement          |
| P4451R2  | Always-Enforced Label                              | Contracts enhancement           |
| P3598R0  | Const-ification in Splice Expressions              | CWG Issue correction            |

An important point is that the final status of each Proposal must be checked against its Revision and Disposition in WG21. Merely publishing a Paper does not mean that it has been definitively accepted into the standard.

#### **Why Does This Distinction Matter to Developers?**

Suppose a project compiles with a new compiler in C++20 mode, but its behavior differs from what you expect based on the original text of the C++20 standard.

One possible reason is that the compiler has applied newer Defect Reports.

As a result:

- To understand language behavior, you need to know the selected standard version and the applicable DRs.
- To identify new features, you need to review accepted Proposals.
- To ensure compatibility across compilers, you need to consult Compiler Support Matrices.
- To publish a Library, you should avoid dependencies on non-portable behavior.

## **Practical Recommendations for Professional Projects**

### **Reviewing Existing Code Before Migration**

When migrating a large project to C++26, it is advisable to begin with a static analysis of the Source Code.

The following areas deserve particular attention:

- Direct comparisons of built-in Arrays
- Arithmetic operations involving different Enumerations
- Combinations of Enumerations and Floating-point values
- C-style Variadic Function declarations without a Comma
- String Literals that depend on the Execution Encoding
- Use of Reflection in Module-based code
- Contract Assertions with Side Effects
- Indirect dependencies on the Lifetime of `std::initializer_list`

### **Designing Compatibility Tests**

It is advisable to create separate tests for different language versions in the parts of the project that are particularly sensitive.

For example:

```bash
# C++20
g++ -std=c++20 -Wall -Wextra main.cpp

# C++23
g++ -std=c++23 -Wall -Wextra main.cpp

# C++26
g++ -std=c++26 -Wall -Wextra main.cpp
```

Note that the standard option may have a different name in different compilers. For example, some versions use `-std=c++2c`.

You should also specify the Compiler Version and the implementation status of the required features in CI.

### **Prioritizing Changes**

To manage migration more effectively, the changes can be divided into three groups:

| Priority    | Changes                             | Reason                                           |
| ----------- | ----------------------------------- | ------------------------------------------------ |
| High        | Enumeration and Array Comparisons   | Potential compilation errors                     |
| High        | String Encoding and Variadic Syntax | Compatibility and Portability issues             |
| Medium      | Lexing and Brace Elision            | Rule corrections and tool-related considerations |
| Medium      | Initializer List Storage            | Performance and Lifetime considerations          |
| Specialized | Reflection and Contracts            | Dependence on advanced C++26 features            |

This classification is only a suggested migration-planning approach. Actual priorities should be determined according to the project's architecture and how extensively each feature is used.

## **Standardization References and Documentation**

For a more detailed study of these changes, it is best to consult the WG21 Papers directly. These documents include Motivation, Design Considerations, Proposed Wording, Revision History, and, in some cases, Implementation Experience.

| Paper                                                       | Title                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------ |
| [P2864R2](https://wg21.link/P2864R2?utm_source=chatgpt.com) | Remove Deprecated Arithmetic Conversion on Enumerations From C++26 |
| [P2865R6](https://wg21.link/P2865R6?utm_source=chatgpt.com) | Remove Deprecated Array Comparisons from C++26                     |
| [P3106R1](https://wg21.link/P3106R1?utm_source=chatgpt.com) | Clarifying rules for brace elision in aggregate initialization     |
| [P2752R3](https://wg21.link/P2752R3?utm_source=chatgpt.com) | Static storage for braced initializers                             |
| [P2621R3](https://wg21.link/P2621R3?utm_source=chatgpt.com) | UB? In My Lexer?                                                   |
| [P1854R4](https://wg21.link/P1854R4?utm_source=chatgpt.com) | Making non-encodable string literals ill-formed                    |
| [P3176R1](https://wg21.link/P3176R1?utm_source=chatgpt.com) | The Oxford variadic comma                                          |
| [P4466R2](https://wg21.link/P4466R2?utm_source=chatgpt.com) | Selectively transparent using-declarators                          |
| [P4451R2](https://wg21.link/P4451R2?utm_source=chatgpt.com) | Early Adoption of an Always-Enforced Label                         |
| [P3598R0](https://wg21.link/P3598R0?utm_source=chatgpt.com) | CWG 3158 — const-ification of Splice Expressions                   |

## **Conclusion**

The changes examined in this document demonstrate that the evolution of C++26 is not limited to introducing major new features. A significant part of the language's development also involves correcting legacy behavior, removing deprecated features, and making existing rules more precise.

The most important points for developers to remember are:

- **Enumeration:** Deprecated arithmetic conversions are removed, and explicit conversions should be used for numeric operations.
- **Array:** Direct Array comparisons are no longer an appropriate way to compare contents; standard algorithms should be used instead.
- **Aggregate Initialization:** Brace Elision rules become clearer without removing the feature itself.
- **Initializer List:** Backing Arrays that meet the required conditions can use Static Storage, potentially improving implementation efficiency.
- **Lexing:** Certain cases of Undefined Behavior in Source Code processing are eliminated.
- **String Encoding:** The use of non-encodable characters in the relevant Literals is subject to stricter restrictions.
- **Variadic Functions:** The Syntax without a Comma before the Ellipsis is deprecated.
- **Reflection:** Reflection access to certain Using-declarators becomes more flexible.
- **Contracts:** The ability to designate Always-Enforced Assertions is extended.
- **Splice Expressions:** Const-ification rules become more consistent with those for Id-expressions.

Overall, these refinements move C++ toward more predictable behavior, greater consistency, and more precise language rules.

For professional developers, the most important step is to ensure that migration to C++26 involves more than simply changing the Compiler Flag. Reviewing Source Compatibility, controlling Encoding, eliminating dependencies on Deprecated behavior, testing code with different compilers, and examining accepted Defect Reports are all essential parts of the migration process.

In addition to introducing new capabilities, C++26 provides an opportunity to reconsider legacy programming patterns and adopt safer and more portable designs.


---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>