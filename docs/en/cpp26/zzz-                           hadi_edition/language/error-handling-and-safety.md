<div align="center">

[🇺🇸 English](./error-handling-and-safety.md) | [🇮🇷 فارسی](../../fa/cpp26/error-handling-and-safety.md)

</div>

---

# **C++26 Language Safety and Error Handling Improvements**

## **Introduction**

The C++26 standard introduces a collection of important changes aimed at improving language safety, detecting programming errors, and reducing unpredictable behavior. Some of these changes address problems that existed in previous versions of the language and could lead to Undefined Behavior, invalid memory access, the use of uninitialized objects, or the creation of dangling references.

One of the key aspects of these changes is the move toward earlier detection of errors that previously might have been treated simply as undefined behavior. This approach allows compilers to provide more precise information about programming errors and, in some cases, reject problematic code directly at compile time.

The changes discussed in this document are not limited to a single independent feature. Instead, they comprise a collection of Core Language improvements that address different aspects of programming safety:

- Introduction of Erroneous Behavior to distinguish programming errors from genuinely undefined behavior.
- Modification of the rules governing reads from uninitialized variables and introduction of the `[[indeterminate]]` attribute.
- Prevention of returning references bound to Temporary Objects.
- Making deletion of pointers to Incomplete Class Types ill-formed.
- Modification of the rules governing Trivial Infinite Loops.
- Making String Literals containing characters that cannot be represented in the Literal Encoding ill-formed.

### **Standardization Status and Scope of Changes**

These features have been considered through various WG21 proposals and incorporated into the C++26 Working Draft. However, it is important to distinguish between the approval of a proposal, the finalization of the standard text, and actual compiler support.

This document focuses on the language semantics of these features in C++26 rather than guaranteeing their availability in every compiler release.

Additionally, Undefined Behavior, Erroneous Behavior, Implementation-Defined Behavior, and Ill-formed are four distinct concepts and must not be used interchangeably.

## **The Concept of Erroneous Behavior**

### **Difference Between Undefined Behavior and Erroneous Behavior**

One of the most important safety improvements in C++26 is the formal introduction of Erroneous Behavior through the proposal **P2795R5 — Erroneous behaviour for uninitialized reads**.

To understand the significance of this change, we must first distinguish between several categories of behavior defined by the standard.

In C++, program behavior under different circumstances can fall into the following categories:

| Concept                         | Description                                                                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Well-defined Behavior           | Behavior for which the standard specifies a precise meaning.                                                                     |
| Undefined Behavior              | Behavior for which the standard imposes no specific requirements.                                                                |
| Erroneous Behavior              | Undesirable behavior that the standard recognizes as a programming error and for which it specifies certain consequences.        |
| Implementation-Defined Behavior | Behavior for which the standard permits an implementation to choose among several valid alternatives and document its choice.    |
| Ill-formed Program              | A program that violates the language rules specified by the standard and that must generally be diagnosed by the implementation. |

**Undefined Behavior (UB)** is one of the most important concepts in C++ design.

When a program enters a state involving Undefined Behavior, the standard imposes no restrictions on the implementation's behavior under those circumstances. Consequently, a compiler can perform optimizations based on the assumption that such behavior never occurs in the program, potentially producing unexpected results for programs containing UB.

For example:

```cpp
int main() {
    int value = 10;
    int* ptr = nullptr;

    *ptr = value;
}
```

In this example, dereferencing a Null Pointer results in Undefined Behavior.

In contrast, Erroneous Behavior is designed for situations in which a programmer has made a mistake, but the resulting behavior should not necessarily be subject to all the same freedoms associated with UB.

In simple terms:

- With Undefined Behavior, the standard provides no guarantees about program behavior.
- With Erroneous Behavior, the standard recognizes that a programming error has occurred and defines more limited and specific consequences.

This distinction is important from both security and error-detection perspectives because many programming mistakes should not necessarily grant the same optimization freedoms that apply to Undefined Behavior.

### **Why Erroneous Behavior Was Introduced**

Before C++26, reading an uninitialized Automatic variable could, in many situations, result in Undefined Behavior.

The problem was that such an error typically represents an ordinary programming mistake, such as forgetting to initialize a local variable.

Under these circumstances, the program's behavior could become highly unpredictable because of the Undefined Behavior model.

Proposal P2795R5 attempts to distinguish between two categories of errors:

- Errors that can genuinely lead to completely invalid and dangerous behavior.
- Errors caused by programming mistakes for which a more restricted semantic model can be defined.

This change allows compilers to detect such errors and provide appropriate diagnostics without necessarily applying the same UB model to them.

### **The Concept of Erroneous Values**

To implement Erroneous Behavior, the standard also introduces the concept of an Erroneous Value.

A value resulting from an Erroneous Initialization can be considered an Erroneous Value.

This value differs from an ordinary value explicitly assigned by the programmer, even if its bit representation happens to match a valid value in a particular execution.

For example:

```cpp
int main() {
    int value;

    int result = value;
}
```

In C++26, leaving an Automatic variable such as `value` uninitialized can, by default, result in an Erroneous Value.

Reading this value under the conditions covered by the new rules produces Erroneous Behavior.

An important point is that an Erroneous Value is not necessarily a new random value every time it is read. According to the rules introduced by P2795R5, repeated reads of such a value from the same object observe the same Erroneous Value.

Therefore, its behavior should not be confused with random number generation or random changes to memory.

### **Expected Implementation Behavior**

One of the primary goals of Erroneous Behavior is to enable implementations to detect common programming errors more effectively.

The standard permits an implementation to issue a Diagnostic when Erroneous Behavior occurs.

However, it is important to distinguish between a Diagnostic and a Compilation Error.

Under this model, detecting an error does not necessarily mean that the program must be rejected during compilation. An implementation can produce a Diagnostic and still compile the program.

The standard also permits an implementation to terminate program execution at an arbitrary point after Erroneous Behavior occurs.

This aspect was revised in revision R1 of proposal P3684, titled **Fix erroneous behaviour termination semantics for C++26**. The goal of this proposal is to reduce the restrictions that arbitrary termination could impose on the design and future evolution of Erroneous Behavior.

Therefore, when examining Erroneous Behavior, we should not assume that:

- Program execution necessarily continues.
- The compiler must issue a Diagnostic.
- An Erroneous Value is always observable or usable under all circumstances.
- Program execution must necessarily terminate after the first occurrence of Erroneous Behavior.

The precise behavior must be evaluated according to the final standard text and the compiler implementation being used.

### **Difference Between Erroneous Behavior and Implementation-Defined Behavior**

These two concepts are semantically different.

With Implementation-Defined Behavior, the standard provides several permitted alternatives, and the implementation must document its choice.

Erroneous Behavior, on the other hand, refers to an undesirable situation resulting from a programming error.

For example, the implementation's choice of the size of an Integer type can be Implementation-Defined, whereas reading an uninitialized Automatic variable can produce Erroneous Behavior.

## **Managing Uninitialized Variables**

### **New Rules for Uninitialized Reads in C++26**

One of the main objectives of P2795R5 is to modify the behavior associated with Uninitialized Reads.

Understanding this change requires familiarity with Storage Duration and Initialization in C++.

C++ variables can have different Storage Durations:

- Automatic Storage Duration
- Static Storage Duration
- Thread Storage Duration
- Dynamic Storage Duration

Initialization behavior is not identical across these categories.

For example, a variable with Static Storage Duration is Zero-initialized before other initialization takes place, whereas an ordinary local variable with Automatic Storage Duration does not necessarily receive this treatment.

Consider the following example:

```cpp
int globalValue;

int main() {
    int localValue;
}
```

In this example:

- The `globalValue` variable has Static Storage Duration and is Zero-initialized.
- The `localValue` variable has Automatic Storage Duration, and Default Initialization performs no initialization for the `int` type.

In versions before C++26, using the value of such a variable could, in many situations, result in Undefined Behavior.

In C++26, the Erroneous Value model is introduced as the new default behavior for Automatic objects and Temporary Objects.

However, this change does not mean that all Uninitialized Reads have become safe. Situations that result in Indeterminate Values can still produce Undefined Behavior.

### **Difference Between Indeterminate Values and Erroneous Values**

The C++26 standard defines two special categories of values for data that has not received proper initialization:

- Indeterminate Value
- Erroneous Value

These concepts differ in their origins and in the consequences of reading them.

| Feature                                | Indeterminate Value                              | Erroneous Value                               |
| -------------------------------------- | ------------------------------------------------ | --------------------------------------------- |
| Typical origin                         | Storage containing Indeterminate values          | Storage containing Erroneous values           |
| Typical behavior for Automatic Objects | With `[[indeterminate]]`                         | Without a special attribute                   |
| Reading under ordinary conditions      | Undefined Behavior                               | Erroneous Behavior                            |
| Primary purpose                        | Preserve strict behavior in sensitive situations | Detect common initialization mistakes         |
| Diagnostic support                     | Depends on implementations and tools             | The standard permits Diagnostics to be issued |

To better understand these concepts, consider two local variables declared as follows:

```cpp
int main() {
    int erroneousValue;

    [[indeterminate]] int indeterminateValue;

    int first = erroneousValue;
    int second = indeterminateValue;
}
```

In this example:

- The `erroneousValue` variable normally contains an Erroneous Value.
- The `indeterminateValue` variable has an Indeterminate Value because of its specified attribute.
- Reading the first variable under the conditions covered by the new rules produces Erroneous Behavior.
- Reading the second variable under ordinary conditions can produce Undefined Behavior.

Therefore, using `[[indeterminate]]` does not make a variable safer. Instead, it is specifically designed to preserve stricter behavior in situations where Indeterminate Values are required.

### **Introducing the&#x20;**`[[indeterminate]]`**&#x20;Attribute**

The `[[indeterminate]]` attribute is one of the important components of the changes introduced by P2795R5.

This attribute allows programmers to change the behavior associated with uninitialized storage for specific variables.

Under the new model, an uninitialized Automatic variable normally results in an Erroneous Value.

However, using `[[indeterminate]]` causes the storage associated with that variable to contain an Indeterminate Value instead of an Erroneous Value.

Example:

```cpp
#include <cstddef>

int main() {
    [[indeterminate]] int value;

    return 0;
}
```

In this example, `value` has an Indeterminate Value. However, as long as its value is not read, merely declaring the variable does not constitute Undefined Behavior.

An important point is that `[[indeterminate]]` is a standard attribute in C++26 and should not be confused with a Compiler Extension.

### **Where to Use&#x20;**`[[indeterminate]]`

This attribute is designed for situations in which programmers intentionally want to avoid initialization while preserving the stricter behavior associated with Indeterminate Values.

For example, some low-level code may receive memory that is expected to be initialized immediately from a valid source.

However, the use of this attribute should be limited and documented.

Using it for ordinary program variables simply because initialization has some cost is generally not an appropriate choice.

In modern code design, explicit and traceable initialization is preferable.

### **Exceptions for Reading Indeterminate and Erroneous Values**

The standard also defines certain exceptions to avoid unnecessary UB.

For example, specific operations involving `unsigned char` and `std::byte` may be permitted without turning a read of an Indeterminate or Erroneous Value into an ordinary value read.

This is particularly important in low-level programming, Object Representation inspection, and the use of `std::bit_cast`.

However, it should not be assumed that converting every uninitialized value to a Byte type resolves all related problems.

Object Representation validity still matters. For example, the bit representation of a value may not be valid for the destination type.

The `bool` type is an important example of this limitation because an arbitrary Object Representation does not necessarily correspond to a valid value for that type.

### **The Importance of Explicit Initialization**

Despite the introduction of Erroneous Behavior, explicit initialization remains the best practice.

For example:

```cpp
int main() {
    int count = 0;
    int status{};
    int result = 42;

    return count + status + result;
}
```

In this example, all variables receive specific and valid values.

Using Value Initialization with `{}` improves code readability and safety in many situations.

Additionally, for Class types, it is preferable to use Constructors that guarantee a valid initial state for the object.

### **Initialization Strategies in Software Design**

The choice of initialization method should depend on the data type, the purpose of the variable, and the expected cost.

| Method               | Application                                                |
| -------------------- | ---------------------------------------------------------- |
| `T value{};`         | Initialization using Value Initialization                  |
| `T value = initial;` | Specifying an explicit initial value                       |
| Constructor          | Guaranteeing a Class's Invariants                          |
| `std::optional<T>`   | Explicitly representing the presence or absence of a value |
| `std::array<T, N>{}` | Initializing array elements                                |
| `std::vector<T>`     | Automatic memory management and element construction       |

For example, if a value might not yet be available, using `std::optional` is preferable to using an uninitialized Integer.

```cpp
#include <optional>

int main() {
    std::optional<int> result;

    if (!result) {
        result = 42;
    }

    return *result;
}
```

In this example, the absence of a value is explicitly represented in the data model.

This approach prevents unintended use of invalid values.

## **Preventing Dangling References**

### **The Problem of Dangling References**

One common error in C++ is returning a reference to a Temporary Object.

In such situations, the returned reference points to memory whose associated object's lifetime is no longer valid after the temporary object is destroyed.

For example:

```cpp
const int& getValue() {
    return 42;
}

int main() {
    const int& value = getValue();
    return value;
}
```

In this example, the value `42` creates a Temporary Object. This object is destroyed at the end of the Full-expression associated with the `return` statement.

As a result, the function returns a dangling reference.

In versions before C++26, such code was not Ill-formed, although using the dangling reference could result in Undefined Behavior.

Proposal **P2748R5 — Disallow Binding a Returned Glvalue to a Temporary** addresses this problem at the Core Language level.

### **The New Rule for Returning References**

According to the change introduced by P2748R5, if a function has a Reference Return Type and its `return statement` causes the returned reference to bind to a Temporary Expression, the program is Ill-formed.

For example:

```cpp
int&& getValue() {
    return 42;
}
```

This code is invalid in C++26 because the Rvalue Reference binds to a Temporary Object.

Another example:

```cpp
const double& getValue() {
    static int value = 42;

    return value;
}
```

This example is also invalid under the rules introduced by P2748R5.

The reason is that converting `int` to `double` to return a reference of type `const double&` creates a Temporary Object of type `double`.

Therefore, even though the original object has Static Storage Duration, the type conversion can create a Temporary Object and consequently a Dangling Reference.

### **Scope of the Rule**

This rule does not apply identically to every reference returned from a function. Its primary concern is binding the returned reference to a Temporary Expression.

For example:

```cpp
int globalValue = 42;

int& getGlobalValue() {
    return globalValue;
}
```

This code is valid because the reference is bound to an existing object with a valid Lifetime.

Similarly:

```cpp
int& identity(int& value) {
    return value;
}
```

This function is also valid because the returned reference refers to the same object received through the parameter.

In contrast, consider the following subtle case:

```cpp
auto&& identity(auto&& value) {
    return static_cast<decltype(value)&&>(value);
}

auto&& getValue() {
    return identity(42);
}
```

This example can be Well-formed under the rules introduced by P2748R5 because the returned reference is not directly bound to a Temporary Expression. Instead, it is bound through an intermediary function to a parameter reference.

However, the temporary object `42` is destroyed at the end of the Full-expression associated with the function call.

Consequently, the result is still a Dangling Reference.

This example demonstrates that P2748R5 does not completely eliminate all Dangling Reference scenarios. Lifetime analysis is still necessary.

### **Impact on Return Type Deduction**

The new rules are relevant to functions whose Return Types are specified explicitly or determined through Deduction.

For example:

```cpp
auto&& getTemporary() {
    return 42;
}
```

In this function, the Return Type becomes `int&&`, and binding the returned reference to a Temporary Object makes the function Ill-formed.

In contrast:

```cpp
auto getValue() {
    return 42;
}
```

This function is valid because `auto` causes it to return an independent `int` value rather than a reference.

Therefore, if the purpose of a function is to return the result of a computation, Value Return is generally the safer choice.

### **Relationship with Lifetime Extension**

One common misconception about references is that Lifetime Extension occurs in every situation where a reference is bound to a Temporary.

This assumption is incorrect.

For example:

```cpp
const int& value = 42;
```

In this case, the Lifetime of the Temporary Object is extended to match the lifetime of the local reference.

However, this does not happen in the following function:

```cpp
const int& getValue() {
    return 42;
}
```

Lifetime Extension does not occur for the Temporary Object.

The temporary object is destroyed at the end of the Full-expression associated with the `return` statement.

This distinction is one of the main reasons Dangling References occur in real-world code.

### **Safe Alternatives and Solutions**

There are several ways to avoid this problem.

**Returning a Value Instead of a Reference**

In many situations, Value Return is the best choice:

```cpp
int getValue() {
    return 42;
}
```

In C++17 and later, Guaranteed Copy Elision in many Prvalue return scenarios means that returning a value does not necessarily incur the cost of constructing an additional object.

Therefore, references should not be returned solely to avoid copying.

**Using an Object with a Valid Lifetime**

If returning a reference is genuinely necessary, the target object must remain valid after the function returns.

```cpp
#include <string>

const std::string& getName() {
    static const std::string name = "C++";

    return name;
}
```

This example has a valid Lifetime. However, using a Static Object introduces limitations such as Shared State and potential Thread Safety concerns associated with subsequent modifications to the data.

**Using Explicit Ownership**

When a function needs to create a new object, Value Return or a Smart Pointer can be used.

```cpp
#include <memory>

std::unique_ptr<int> createValue() {
    return std::make_unique<int>(42);
}
```

This approach makes Ownership explicit.

### **Limitations and Design Considerations**

The P2748R5 rule is not a complete replacement for Lifetime analysis.

For example, returning a reference to a Reference parameter can still cause problems:

```cpp
const int& identity(const int& value) {
    return value;
}

int main() {
    const int& result = identity(42);
}
```

This code is not necessarily Ill-formed under the new rule. However, the Lifetime of the input Temporary Object is valid only until the end of the Full-expression associated with the function call.

Consequently, the reference stored in `result` becomes dangling.

Furthermore, this rule does not directly resolve all of the following problems:

- Returning a Pointer to a local variable.
- Storing a reference to a Temporary Object in a Class member.
- Retaining a reference to an object whose Owner is destroyed before its consumer.
- Problems involving `std::string_view` and `std::span`.
- Using Iterators that refer to destroyed Containers.

Therefore, P2748R5 provides an important additional layer of protection, but it does not replace proper Ownership and Lifetime design.

## **Additional Core Language Safety Improvements**

### **Deleting a Pointer to an Incomplete Type**

Proposal **P3144R2 — Deleting a Pointer to an Incomplete Type Should be Ill-formed** introduces another important change in C++26.

C++ supports Forward Declaration of a Class.

For example:

```cpp
class Widget;
```

At this point, the compiler only knows that a type named `Widget` exists. Its complete definition, including its members and Destructor, is not yet available.

This feature is particularly useful for implementing PImpl, reducing dependencies between Headers, and preventing Circular Dependencies.

However, in previous versions of the language, deleting a Pointer to an Incomplete Class Type could, under certain circumstances, result in Undefined Behavior.

For example:

```cpp
class Widget;

void destroy(Widget* widget) {
    delete widget;
}
```

In this example, the complete definition of `Widget` is unavailable when the `destroy` function is compiled.

In versions before C++26, if the completed Class had a Non-trivial Destructor or a special Deallocation Function, this operation could result in Undefined Behavior.

In C++26, deleting a Pointer to an Incomplete Class Type at the point where the operation is performed is Ill-formed.

This change allows the error to be detected at compile time rather than remaining a potential runtime problem.

### **Impact of the Change on&#x20;**`delete`**&#x20;and&#x20;**`delete[]`

This restriction applies to both `delete` and `delete[]`.

Invalid example:

```cpp
class Widget;

void destroy(Widget* widget) {
    delete widget;
}

void destroyArray(Widget* widgets) {
    delete[] widgets;
}
```

In both functions, the `Widget` type must be complete at the point of deletion.

### **The Correct Approach to PImpl Design**

This change does not eliminate the restrictions on using Incomplete Types.

The PImpl idiom remains fully valid. The only requirement is that destruction must take place at a point where the complete type definition is available.

For example:

```cpp
// Widget.h

#include <memory>

class Widget {
public:
    Widget();
    ~Widget();

    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;

private:
    class Impl;
    std::unique_ptr<Impl> impl;
};
```

```cpp
// Widget.cpp

#include "Widget.h"

class Widget::Impl {
public:
    int value = 42;
};

Widget::Widget()
    : impl(std::make_unique<Impl>()) {
}

Widget::~Widget() = default;

Widget::Widget(Widget&&) noexcept = default;

Widget& Widget::operator=(Widget&&) noexcept = default;
```

In this implementation, the definition of `Widget::Impl` is placed in the implementation file.

Additionally, the Destructor of `Widget` is defined in the same file. Therefore, when code for destroying `std::unique_ptr<Impl>` is generated, the `Impl` type is complete.

This design is compatible with the new change while also preserving Encapsulation.

### **Important Considerations When Using Incomplete Types**

Several important points should be considered when using this feature:

- Forward Declaration remains valid for Pointers and References.
- Creating a Pointer to an Incomplete Type is still permitted.
- Using `delete` on a Pointer to an Incomplete Class Type is not permitted.
- It is preferable to define the Destructor of classes containing `std::unique_ptr<Impl>` Out-of-line.
- Deallocation operations must take place at a point where the information required to destroy the complete type is available.

This change does not directly prohibit all operations involving Incomplete Types. The primary restriction concerns deleting an object through an incomplete type.

### **The Concept of Trivial Infinite Loops**

Proposal **P2809R3 — Trivial infinite loops are not Undefined Behavior** introduces an important improvement to the language's Forward Progress model.

In previous versions of C++, the Forward Progress rules could allow compilers to assume that a Loop without Side Effects would eventually terminate.

This could cause problems for certain Low-level applications.

For example:

```cpp
int main() {
    while (true) {
    }
}
```

In older versions, this type of Loop could be treated as Undefined Behavior under the Forward Progress rules.

As a result, a compiler might optimize or remove parts of the program based on the assumption that the Loop terminates.

This behavior was undesirable for software such as:

- Firmware
- Operating Systems
- Kernels
- Embedded Systems
- Hardware control programs
- Systems that continuously wait for an event

P2809R3 addresses this problem by introducing the concept of a Trivial Infinite Loop.

### **Definition of a Trivial Infinite Loop**

A Trivial Infinite Loop must satisfy specific conditions.

In summary:

- The Loop body must be a Trivially Empty Iteration Statement.
- The controlling expression of the Loop must be a Constant Expression after the required conversions.
- The value of the controlling expression must be `true`.

Valid examples:

```cpp
int main() {
    while (true) {
    }
}
```

```cpp
int main() {
    for (;;) {
    }
}
```

```cpp
int main() {
    do {
    } while (true);
}
```

The controlling expression can also use a `constexpr` function:

```cpp
constexpr bool alwaysTrue() {
    return true;
}

int main() {
    while (alwaysTrue()) {
    }
}
```

In contrast, Loops whose bodies contain actual statements are not necessarily considered Trivial Infinite Loops.

For example:

```cpp
int main() {
    for (;;) {
        int value = 42;
    }
}
```

This Loop does not belong to the Trivial Infinite Loop category.

### **Standard Behavior for Trivial Infinite Loops**

According to P2809R3, the body of a Trivial Infinite Loop is replaced with a call to the `std::this_thread::yield` function.

This change means that such Loops are no longer considered Undefined Behavior merely because they do not terminate.

However, there is an important exception for Freestanding Implementations: whether this replacement takes place in such environments is Implementation-Defined.

This is particularly important for Bare-metal systems because calling `yield` may have a different practical meaning in environments without a Thread Library.

Additionally, this change does not guarantee that the Loop executes without any side effects in every environment. Its behavior must be evaluated in the context of the new standard model and the specified replacement.

### **Limitations of Trivial Infinite Loops**

P2809R3 should not be interpreted as making all infinite Loops safe.

For example:

```cpp
int main() {
    while (true) {
        performTask();
    }
}
```

This Loop is not a Trivial Infinite Loop because its body is not empty.

Similarly:

```cpp
int main() {
    while (true) {
        continue;
    }
}
```

The presence of the `continue` statement means that this Loop does not qualify as a Trivially Empty Iteration Statement.

Therefore, the exact structure of a Loop must be considered when implementing permanent Loops.

### **Correcting Non-encodable String Literals**

Proposal **P1854R4 — Making non-encodable string literals ill-formed** was introduced to improve portability and prevent unintended modifications to String Literal contents.

In previous versions of C++, converting certain Source Code characters into the Literal Encoding could be Implementation-Defined.

This was particularly important in environments with different Character Encodings.

For example, consider a program containing the following String Literal:

```cpp
const char* message = "こんにちは";
```

If the characters in this String cannot be represented in the implementation's Literal Encoding, some compilers might replace them with substitute characters such as `?`.

This behavior could change the meaning of the text.

For example, a program might store an error message, filename, or piece of data whose actual contents differ from the Source Code.

### **The New Rule for Non-encodable Characters**

P1854R4 specifies that characters that cannot be represented in the Literal Encoding cause the corresponding Character Literal or String Literal to be Ill-formed.

The goal is to prevent implementations from silently modifying Literal contents.

In simple terms, the program must either preserve the intended text according to the applicable Encoding rules or be diagnosed as invalid.

### **Impact on Multi-character Literals**

In addition to Non-encodable Characters, P1854R4 introduces restrictions on Multi-character Literals.

Multi-character Literals in C++ can contain multiple Characters. For example:

```cpp
int value = 'AB';
```

The value of such Literals in C++ is governed by Implementation-Defined rules, and they should not be treated as portable Strings or Character Arrays.

Proposal P1854R4 introduces restrictions on the valid characters in these Literals to reduce visual ambiguities caused by Graphemes composed of multiple Code Points.

This change is particularly relevant to Source Code that uses non-Latin characters.

### **Proper Encoding Management Strategies**

When developing multilingual software, Encoding should be managed explicitly.

For example:

```cpp
#include <string_view>

constexpr std::string_view message = u8"こんにちは";
```

An important point is that in C++20 and later, a Literal with the `u8` prefix has the type `char8_t`. Therefore, this example is not type-compatible with an ordinary `std::string_view`.

The correct example is:

```cpp
#include <string_view>

constexpr std::u8string_view message = u8"こんにちは";
```

Using UTF-8 and `char8_t` can help make text handling more explicit.

However, choosing an appropriate Encoding also depends on the software's Interfaces, external systems, and data exchange contracts.

Additionally, using `u8` alone does not guarantee that all Encoding issues involving input, output, or data conversion will be resolved.

## **Comparison of Major C++26 Safety Improvements**

The changes discussed here differ in terms of the types of errors they address and when those errors can be detected.

The following table illustrates their primary differences:

| Feature             | Main Change                                                | Expected Result                                        |
| ------------------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| Erroneous Behavior  | Distinguishing common errors from UB                       | A more clearly defined model for initialization errors |
| `[[indeterminate]]` | Preserving Indeterminate Values for specific cases         | Invalid reads can still result in UB                   |
| P2748R5             | Preventing returned references from binding to Temporaries | Compile-time error detection                           |
| P3144R2             | Preventing deletion through Incomplete Class Types         | Code becomes Ill-formed                                |
| P2809R3             | Defining the behavior of Trivial Infinite Loops            | Eliminating UB associated with these Loops             |
| P1854R4             | Rejecting non-encodable characters                         | Improving String Literal portability                   |

An important distinction is that some changes convert potential runtime errors into errors that can be detected at compile time, whereas others modify the meaning of program behavior at runtime.

## **Practical Recommendations for Developers**

### **Using Compiler Diagnostics**

Despite the new language improvements, Compiler Diagnostics remain among the most important tools for detecting programming errors.

It is advisable to use appropriate Warnings in C++ projects and promote important Warnings to Errors.

For example, GCC can be invoked with the following options:

```bash
g++ -std=c++26 -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow -Werror \
    main.cpp -o app
```

For Clang:

```bash
clang++ -std=c++26 -Wall -Wextra -Wpedantic \
    -Wconversion -Wshadow -Werror \
    main.cpp -o app
```

An important point is that enabling `-std=c++26` alone does not guarantee that every new feature has been implemented in the compiler version being used.

Additionally, some Warnings may produce False Positives. Therefore, using `-Werror` should be accompanied by an appropriate process for reviewing and managing Warnings.

### **Using Sanitizers**

Sanitizers are important tools for detecting memory errors and invalid behavior.

The most important options include:

| Tool                       | Application                                  |
| -------------------------- | -------------------------------------------- |
| AddressSanitizer           | Detecting many types of memory access errors |
| UndefinedBehaviorSanitizer | Detecting a range of Undefined Behaviors     |
| MemorySanitizer            | Detecting the use of uninitialized values    |
| ThreadSanitizer            | Detecting Data Races                         |

For example, AddressSanitizer and UndefinedBehaviorSanitizer can be enabled with GCC or Clang:

```bash
g++ -std=c++26 -O1 -g \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    main.cpp -o app
```

To investigate Uninitialized Reads in supported environments, MemorySanitizer is a more appropriate option:

```bash
clang++ -std=c++26 -O1 -g \
    -fsanitize=memory \
    -fno-omit-frame-pointer \
    main.cpp -o app
```

However, MemorySanitizer depends on runtime environment limitations, Platform support, and Instrumentation.

Additionally, no Sanitizer can detect every Lifetime error or instance of Undefined Behavior.

### **Following Initialization Discipline**

One of the most important ways to prevent both new and existing errors is to follow Initialization Discipline.

For example:

```cpp
#include <array>
#include <optional>
#include <string>

struct User {
    std::string name;
    int age = 0;
    std::optional<int> score;
};

int main() {
    User user{};

    std::array<int, 4> values{};

    return user.age + values[0];
}
```

In this example:

- All members of `User` have a valid initial state.
- The `values` array is fully initialized.
- The absence of a value for `score` is represented using `std::optional`.

This design style makes the initial state of objects explicit and verifiable.

### **Using RAII**

RAII is one of the most important principles of safe C++ design.

Under this approach, Resource management is tied to an object's Lifetime.

For example, instead of manually managing memory with `new` and `delete`, Smart Pointers should generally be used.

```cpp
#include <memory>

class Resource {
public:
    void use() {
    }
};

int main() {
    auto resource = std::make_unique<Resource>();

    resource->use();
}
```

In this example, memory is automatically released when the Lifetime of the `resource` variable ends.

This approach reduces the likelihood of Memory Leaks and mistakes in Ownership management.

However, RAII alone does not prevent all Dangling References because a reference might still be retained to an object whose Owner is destroyed before the reference's consumer.

### **Designing Safer APIs**

When designing Libraries and APIs, Ownership and Lifetime should be made explicit whenever possible.

For example:

- If a function creates a new object, Value Return is an appropriate choice.
- If Ownership transfer is required, `std::unique_ptr` is appropriate.
- If shared Ownership is required, `std::shared_ptr` can be used.
- If the presence or absence of a value is part of the API contract, `std::optional` is a suitable choice.
- If a function only needs temporary access to data, a Reference or `std::span` may be appropriate, provided that the data's Lifetime is guaranteed.

A well-designed API should not force consumers to guess an object's Lifetime based on implementation details.

### **Managing External Input**

In application software, external data should not enter sensitive parts of a program without validation.

For example, values read from files, networks, or Devices should be checked for their range, Encoding, and structure before being used.

This is particularly important in systems that process untrusted data.

C++26 improvements do not replace Validation. Instead, they should be considered part of a defense-in-depth approach to software design.

## **Migrating Legacy Projects to C++26**

### **Identifying Incompatible Code**

Migration to C++26 should be performed incrementally.

Before changing a project's Standard Version, it is advisable to identify sections of code that may be affected by the new changes.

The most important cases include:

- Local variables that are used without Initialization.
- Functions that return references to Temporary Objects.
- Classes defined through Forward Declarations in Headers where their `delete` operations are performed in the same Header.
- Use of Multi-character Literals.
- String Literals that depend on the Character Encoding of the compilation environment.
- Permanent Loops in Embedded and Freestanding applications.

### **Fixing Uninitialized Variables**

Legacy code may contain variables that are intentionally left uninitialized.

For example:

```cpp
int calculate() {
    int result;

    if (condition()) {
        result = 42;
    }

    return result;
}
```

In this example, if `condition()` returns `false`, the `result` variable is read without Initialization.

The correct approach is:

```cpp
int calculate() {
    int result = 0;

    if (condition()) {
        result = 42;
    }

    return result;
}
```

However, the initial value must also be logically correct for the program. Choosing zero merely to prevent an Uninitialized Read is insufficient if zero does not represent a valid value for that variable.

### **Fixing Returned References**

In legacy projects, all functions that return references should be reviewed.

For example:

```cpp
const std::string& getName(bool valid) {
    if (valid) {
        static const std::string name = "User";
        return name;
    }

    return std::string{"Unknown"};
}
```

This function is invalid in C++26 because, in the second execution path, the returned reference is bound to a Temporary Object.

A safer version is:

```cpp
#include <string>

std::string getName(bool valid) {
    if (valid) {
        return "User";
    }

    return "Unknown";
}
```

In this version, the value is returned independently.

### **Fixing Incomplete Type Management**

In projects that use PImpl or Forward Declarations, the location of Destructor definitions should be reviewed.

For example, if a class contains a `std::unique_ptr` to an Incomplete Type, it is preferable to define its Destructor in the implementation file, after the complete definition of the corresponding type is available.

In addition to ensuring compatibility with C++26, this approach also reduces dependencies between Headers.

### **Checking Compiler Compatibility**

Support for C++26 is being introduced gradually across different compilers.

Therefore, the compiler version, the extent of feature implementation, and the status of the features required by the project should be examined.

The following resources are useful for checking standardization and implementation status:

- [Clang C++ Status](https://clang.llvm.org/cxx_status.html?utm_source=chatgpt.com)
- [GCC C++ Status](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [MSVC Language Conformance](https://learn.microsoft.com/en-us/cpp/overview/visual-cpp-language-conformance?utm_source=chatgpt.com)
- [Compiler Support on cppreference](https://en.cppreference.com/w/cpp/compiler_support?utm_source=chatgpt.com)

An important point is that compiler support for a proposal does not necessarily mean complete support for every detail of the final standard text.

## **Limitations and Important Considerations**

The C++26 safety improvements represent significant progress, but they should not be considered a complete solution to Memory Safety.

These changes primarily target several specific categories of common programming errors.

For example:

- Erroneous Behavior does not replace all Undefined Behavior.
- `[[indeterminate]]` can still result in Undefined Behavior.
- P2748R5 does not detect all Dangling References.
- P3144R2 does not resolve every problem involving Incomplete Types and Ownership.
- P2809R3 does not eliminate Undefined Behavior from all infinite Loops.
- P1854R4 does not replace proper Encoding management for input and output.

Additionally, attention must be paid to the differences between Storage Durations.

Under the P2795R5 model, the changes are not limited to ordinary local variables:

- Storage associated with objects having Automatic Storage Duration and Temporary Objects receives Erroneous Values by default under the conditions covered by the new rules.
- Storage associated with Dynamic Storage Duration remains Indeterminate.
- The `[[indeterminate]]` attribute can be applied to Block Variables with Automatic Storage Duration and Function Parameters.
- When this attribute is applied to a Function Parameter, it must appear in the function's first Declaration.
- This attribute is not a general-purpose mechanism for disabling Erroneous Initialization of Temporary Objects.

Another important point is that Erroneous Initialization does not guarantee Zero Initialization. The Erroneous Value is determined by the Implementation independently of the program's state.

Consequently, programmers must not rely on any particular value for such variables.

## **Related Standardization Proposals**

The changes discussed in this document originate from several official WG21 proposals.

The following table summarizes the details and objectives of each proposal:

| Proposal | Title                                                         | Main Topic                                                             |
| -------- | ------------------------------------------------------------- | ---------------------------------------------------------------------- |
| P2795R5  | Erroneous behaviour for uninitialized reads                   | Introduction of Erroneous Behavior and `[[indeterminate]]`             |
| P3684R1  | Fix erroneous behaviour termination semantics for C++26       | Modification of program termination rules following Erroneous Behavior |
| P2748R5  | Disallow Binding a Returned Glvalue to a Temporary            | Preventing references bound to Temporaries from being returned         |
| P3144R2  | Deleting a Pointer to an Incomplete Type Should be Ill-formed | Prohibiting deletion through an Incomplete Class Type                  |
| P2809R3  | Trivial infinite loops are not Undefined Behavior             | Modification of Trivial Infinite Loop behavior                         |
| P1854R4  | Making non-encodable string literals ill-formed               | Preventing non-encodable characters in Literals                        |

### **Official Proposal Resources**

**Proposal P2795R5**

[P2795R5 — Erroneous behaviour for uninitialized reads](https://www9.open-std.org/JTC1/SC22/WG21/docs/papers/2024/p2795r5.html?utm_source=chatgpt.com)

This document explains the foundations of Erroneous Behavior, how Uninitialized Reads are handled, the `[[indeterminate]]` attribute, and Performance and Security considerations.

**Proposal P3684R1**

[P3684R1 — Fix erroneous behaviour termination semantics for C++26](https://wg21.org/mailing/2025-12/p3684r1/?utm_source=chatgpt.com)

This proposal addresses modifications to the consequences of program termination following Erroneous Behavior. Revision R1 was selected in December 2025, and its objective is to correct limitations in the existing Termination model.

**Proposal P2748R5**

[P2748R5 — Disallow Binding a Returned Glvalue to a Temporary](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p2748r5.html?utm_source=chatgpt.com)

This document examines the reasons for prohibiting returned references bound to Temporaries and the limitations of Dangling Reference detection.

**Proposal P3144R2**

[P3144R2 — Deleting a Pointer to an Incomplete Type Should be Ill-formed](https://wg21.org/mailing/2024-07/p3144r2/?utm_source=chatgpt.com)

This proposal explains the changes to the rules governing `delete` and `delete[]` for Incomplete Class Types.

**Proposal P2809R3**

[P2809R3 — Trivial infinite loops are not Undefined Behavior](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2024/p2809r3.html?utm_source=chatgpt.com)

This document examines the definition of Trivial Infinite Loops and their relationship with Forward Progress and Freestanding programming.

**Proposal P1854R4**

[P1854R4 — Making non-encodable string literals ill-formed](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p1854r4.pdf?utm_source=chatgpt.com#page=1)

This proposal addresses Encoding problems, unintended modifications to String Literal contents, and restrictions on Multi-character Literals.

## **Conclusion**

The C++26 safety improvements represent an important effort by WG21 to reduce common programming errors and improve the ability of the Core Language to detect problems.

The most important achievements of these changes include:

- **Erroneous Behavior:** Establishing a distinction between common programming mistakes and Undefined Behavior while enabling more appropriate Diagnostics.
- **Uninitialized Reads:** Modifying the behavior of uninitialized variables and introducing `[[indeterminate]]` for situations in which preserving the previous behavior is necessary.
- **Dangling References:** Converting certain mistakes involving references returned from Temporary Objects into compile-time errors.
- **Incomplete Types:** Preventing the deletion of Pointers to Incomplete Class Types.
- **Infinite Loops:** Defining specific behavior for Trivial Infinite Loops and reducing problems associated with Forward Progress.
- **String Encoding:** Preventing the silent modification of non-encodable characters in String Literals.

For professional developers, the most important consideration is that these changes must be used alongside fundamental safe-design principles.

Explicit initialization, proper Ownership management, RAII, API design with clearly defined Lifetimes, and the use of Compiler Diagnostics and Sanitizers remain essential components of reliable software development.

Ultimately, C++26 moves the language toward better error detection and restrictions on certain dangerous behaviors. However, responsibility for correct memory design, resource management, and Lifetime safety remains with the developer.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>