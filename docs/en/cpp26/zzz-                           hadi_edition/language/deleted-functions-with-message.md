<div align="center">

[🇺🇸 English](./deleted-functions-with-message.md) | [🇮🇷 فارسی](../../fa/cpp26/deleted-functions-with-message.md)

</div>

---

# **Deleted Functions with Diagnostic Messages in C++26**

## **Introduction**

In C++, the `= delete` feature was introduced in C++11, allowing programmers to explicitly delete a function. This feature can be used to prevent unintended function calls, the use of invalid overloads, or undesirable implicit conversions.

For example, suppose an API has a function that must not accept a `bool` argument:

```cpp
void process(int value) {
    // Process the integer value
}

void process(bool) = delete;
```

In this example, if a programmer calls the function with a `bool` value, the compiler reports an error:

```cpp
process(true);
```

Although this behavior is effective at preventing errors, there is one problem: **the compiler does not necessarily know why the function was deleted.**

As a result, the error message may simply indicate that calling a deleted function is not allowed, without explaining the actual reason for its deletion, such as preventing incorrect API usage or directing the programmer toward the correct overload.

C++26 addresses this limitation through the adoption of **P2573R2**.

Starting with this standard, programmers can provide a diagnostic message when deleting a function:

```cpp
void process(bool) = delete("Use process(int) instead.");
```

Now, in addition to reporting the error, the compiler can also display the reason specified by the API developer in its diagnostic message.

This feature is particularly valuable for developers of libraries, frameworks, and public APIs because it makes compiler errors more understandable and provides users with more direct guidance.

## **Introduction to Deleted Functions**

### **Understanding Deleted Functions**

Deleted Functions were introduced in C++11, allowing programmers to declare that a function exists but must not be used.

The general syntax is:

```cpp
return_type function_name(parameters) = delete;
```

For example:

```cpp
class Database {
public:
    Database() = default;

    Database(const Database&) = delete;
    Database& operator=(const Database&) = delete;
};
```

In this class, the Copy Constructor and Copy Assignment Operator are deleted. Consequently, `Database` objects cannot be copied.

An important detail is that a deleted function is still a valid declaration and participates in Overload Resolution. However, if it is selected, the program becomes ill-formed.

Therefore, `= delete` does not simply mean hiding a function. It is part of the API design contract, explicitly informing the compiler that a particular operation must not be available.

### **Deleted Functions vs. Private Functions**

Before `= delete` was introduced, one common technique for preventing function usage was to declare the functions in the `private` section without providing definitions.

For example:

```cpp
class NonCopyable {
private:
    NonCopyable(const NonCopyable&);
    NonCopyable& operator=(const NonCopyable&);
};
```

This approach had several limitations:

- The resulting error message was not necessarily related to the actual reason the operation was prohibited.
- The function still existed as a language-level declaration, with access simply restricted.
- Additional declarations were required to prevent copying.
- This approach was not suitable for public functions that needed to participate in Overload Resolution.

The modern approach is:

```cpp
class NonCopyable {
public:
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};
```

The intention is now explicit: these operations exist, but using them is prohibited.

Furthermore, placing a deleted function in the `public` section allows the compiler to consider it during overload selection and report a Deleted Function error if it is selected.

### **Deleted Functions vs. Undefined Functions**

It is important to understand that deleting a function is different from simply declaring it without providing a definition.

```cpp
void operation();
```

In this case, the function has been declared, but if it is used without a corresponding definition being available in the program, a linker error such as `Undefined Reference` may occur.

In contrast:

```cpp
void operation() = delete;
```

Using this function is prohibited during Compilation itself.

This distinction is important in API design because `= delete` establishes an explicit language-level restriction rather than merely causing a linking problem.

## **The New Feature in C++26**

### **Introduction to P2573R2**

The standardization proposal [P2573R2 – = delete("should have a reason")](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2573r2.html?utm_source=chatgpt.com) was submitted by Yihe Li. Its purpose was to introduce the ability to provide custom diagnostic messages for deleted declarations.

The proposal reached acceptance into the C++26 Working Paper in March 2024.

The core idea is straightforward:

- The existing behavior of `= delete;` remains unchanged.
- A string literal can now be added to a deleted function declaration.
- The compiler is expected to consider the supplied message in the resulting diagnostic.
- The message can explain why the function was deleted or suggest an appropriate alternative.

An important point is that this proposal introduces a Language Feature, not a new Standard Library feature.

### **Old vs. New Syntax**

In C++11 and subsequent versions before C++26, deleted functions used the following syntax:

```cpp
void oldFunction() = delete;
```

In C++26, a diagnostic message can also be provided:

```cpp
void oldFunction() = delete("This function is no longer supported.");
```

The old syntax remains fully valid:

```cpp
void functionA() = delete;

void functionB() = delete("Use functionA instead.");
```

In other words, the new syntax does not replace the previous syntax; it simply adds an optional capability.

### **Message Syntax and Restrictions**

According to P2573R2, the argument to `delete` must be exactly one `unevaluated-string`.

For ordinary usage, a simple string literal is the best choice:

```cpp
void connect(const char*) = delete(
    "Use connect(std::string_view) instead."
);
```

The following examples are not permitted:

```cpp
void functionA() = delete();

void functionB() = delete("Reason", "Another reason");

constexpr const char* reason = "Not supported";

// Invalid: The argument must be an unevaluated-string.
void functionC() = delete(reason);

// Invalid: An expression is not accepted.
void functionD() = delete("Reason " "for deletion" + 0);
```

Important considerations regarding the message:

- The message must be an `unevaluated-string`. Therefore, expressions evaluated at runtime or compile time cannot be used as substitutes.
- A string literal consisting of multiple adjacent literal tokens that are combined by the language is compatible with the `unevaluated-string` restrictions.
- Different string literal prefixes are subject to the standard rules for `unevaluated-string`. Not every encoding should be assumed to be supported in this context.
- The message is not used to calculate or execute the function.
- This text is not part of the program's runtime behavior and introduces no runtime overhead.

For example, the following message consists of an ordinary string literal:

```cpp
void send(int) = delete(
    "Integer values are not supported. "
    "Use send(std::string_view) instead."
);
```

However, this feature does not provide support for dynamic messages that depend on template types.

### **Understanding unevaluated-string**

In the standard, the message argument is referred to as an `unevaluated-string`.

This means that the supplied text is not evaluated as an executable expression. Instead, it is treated as textual content intended for diagnostics.

Consequently, unlike an ordinary function, a Function Call cannot be used to generate the message.

For example:

```cpp
consteval auto makeMessage() {
    return "This operation is unavailable.";
}

// Invalid: A function call is not an unevaluated-string.
void operation() = delete(makeMessage());
```

This restriction is consistent with the design of P2573R2.

Although C++26 expands compile-time message capabilities in areas such as `static_assert`, through the adoption of P2741R3, that capability has not automatically been extended to `= delete`.

### **How Compilers Display Diagnostics**

One of the primary goals of P2573R2 is to make the message supplied by the developer available in the diagnostic associated with calling a deleted function.

For example:

```cpp
void save(int) = delete(
    "Saving integer values is forbidden. "
    "Use save(std::string_view) instead."
);

int main() {
    save(42);
}
```

A hypothetical diagnostic could look like this:

```plaintext
error: call to deleted function 'save':
       Saving integer values is forbidden.
       Use save(std::string_view) instead.

note: function has been explicitly deleted here
```

This output is only an illustrative example. The exact diagnostic format depends on the compiler.

The standard proposal includes a Recommended Practice suggesting that the resulting diagnostic should also include the text of the `unevaluated-string`.

This distinction is important:

- Prohibiting a call to a deleted function is a language requirement.
- Recommending that the diagnostic display the supplied message is a Recommended Practice.
- The exact output format, message placement, and line wrapping are implementation-dependent.

Therefore, different compilers should not be expected to produce exactly identical diagnostic output.

## **Applications in API Design**

### **Explaining Why Overloads Are Deleted**

One of the most important applications of this feature is explaining why a particular overload has been deleted.

Suppose a class provides several overloads for receiving data:

```cpp
#include <string_view>

class DataProcessor {
public:
    void process(int value) {
        // Process integer data
    }

    void process(std::string_view value) {
        // Process textual data
    }

    void process(bool) = delete(
        "Boolean input is not supported. "
        "Use an integer or a string_view explicitly."
    );
};
```

In this design, passing a `bool` directly is prohibited:

```cpp
int main() {
    DataProcessor processor;

    processor.process(100);
    processor.process("Hello");

    processor.process(true); // Compilation error
}
```

The purpose of the Deleted Overload here is to prevent the unintended selection of the `int` overload.

In C++, `bool` can be implicitly converted to `int`. Consequently, without the Deleted Overload, a call such as `process(true)` could be directed to a function that was not designed to receive Boolean values.

By adding the deleted overload, the compiler can identify the inappropriate selection and report why it is prohibited.

### **Preventing Undesirable Implicit Conversions**

One of the classic applications of `= delete` is preventing inappropriate implicit conversions.

For example:

```cpp
class File {
public:
    File(const char* path) {
        // Open file
    }

    File(bool) = delete(
        "Boolean values cannot be used as file paths."
    );
};
```

The following code is now invalid:

```cpp
File file(true);
```

This approach is useful when a data type can enter an API through an implicit conversion but is not semantically valid for that API.

Note that deleting an overload is effective only when that overload is selected during Overload Resolution.

### **Deleting Invalid Constructors**

When designing classes, we may want to explicitly prohibit certain ways of constructing objects.

For example:

```cpp
#include <string_view>

class User {
public:
    explicit User(std::string_view username) {
        // Initialize user
    }

    User(const char*) = delete(
        "Use std::string_view explicitly."
    );

    User(bool) = delete(
        "A Boolean value cannot represent a username."
    );
};
```

In this example, the deleted constructors prevent objects from being created with invalid inputs.

```cpp
int main() {
    User user1(std::string_view{"Hadi"});

    User user2("Hadi"); // Compilation error
    User user3(true);   // Compilation error
}
```

An important design consideration is that constructors should be deleted carefully because different constructors can compete during Overload Resolution.

For example, if the `const char*` constructor were not deleted, the possibility of converting a string literal to `std::string_view` could provide another path for constructing the object.

### **Managing Conversion Operators**

This feature can also be used with Conversion Operators.

Suppose a class supports conversion to several different types, but conversion to `bool` must be prohibited:

```cpp
class Resource {
public:
    operator int() const {
        return 42;
    }

    operator bool() const = delete(
        "Implicit conversion to bool is not supported."
    );
};
```

In such a situation, if a context requires converting `Resource` to `bool` and this Conversion Operator is selected, the program encounters a Compilation error.

For example:

```cpp
int main() {
    Resource resource;

    bool state = resource; // Compilation error
}
```

However, when designing modern APIs, it is generally worth first considering whether such Conversion Operators are necessary at all.

In some cases, eliminating implicit conversions and using `explicit operator bool()` or designing a separate accessor function may be a better choice.

### **Using Deleted Template Overloads**

One advanced application of this feature is providing diagnostic messages for deleted Template Overloads.

Suppose we have a Factory Function for creating an object, and we do not want an Rvalue Reference to be accepted because the resulting object might refer to a Temporary Object.

```cpp
#include <type_traits>
#include <utility>

template<typename T>
class ReferenceWrapper {
public:
    explicit ReferenceWrapper(T& value)
        : value_(value) {}

private:
    T& value_;
};

template<typename T>
ReferenceWrapper<T> makeReference(T& value) {
    return ReferenceWrapper<T>(value);
}

template<typename T>
ReferenceWrapper<T> makeReference(T&&) = delete(
    "Cannot create a reference wrapper from an rvalue. "
    "The referenced object may be destroyed immediately."
);
```

In this example, the first overload is intended for Lvalues, while the second is intended for Rvalues.

```cpp
int main() {
    int value = 100;

    auto ref1 = makeReference(value);

    auto ref2 = makeReference(200); // Compilation error
}
```

With this design, instead of allowing the user to eventually encounter a Dangling Reference, the problem is detected during Compilation.

However, real-world implementations require careful consideration of Type Deduction, Reference Collapsing, and template restrictions.

### **Deleted Overloads vs. Constraints**

In C++20, Concepts and Requires make it possible to constrain the set of overloads that can be selected.

For example:

```cpp
#include <concepts>

template<typename T>
concept SupportedType = std::integral<T> &&
                        !std::same_as<T, bool>;

template<SupportedType T>
void process(T value) {
    // Process supported integral types
}
```

In this design, `bool` does not satisfy the requirements for selecting the overload.

However, there is an important distinction between Constraints and Deleted Functions:

| Feature                                              | Deleted Overload | Constraints                              |
| ---------------------------------------------------- | ---------------- | ---------------------------------------- |
| Participates in Overload Resolution                  | Yes              | Only when the Constraints are satisfied  |
| Can be selected and then cause an error              | Yes              | No, when the Constraint is not satisfied |
| Supports a custom deletion message                   | Yes, in C++26    | Not directly through the Constraint      |
| Suitable for explicitly prohibiting a specific input | Yes              | Yes                                      |
| Can provide a specific reason in diagnostics         | Yes              | Not directly guaranteed by the standard  |

To better understand the difference, consider the following two designs.

**Approach 1: Using a Deleted Overload**

```cpp
void process(int) {
    // Process integer
}

void process(bool) = delete(
    "Boolean values are not supported."
);
```

**Approach 2: Using Concepts**

```cpp
#include <concepts>

template<typename T>
requires std::integral<T> && !std::same_as<T, bool>
void process(T value) {
    // Process supported integer types
}
```

In the first approach, the `bool` overload exists and participates in the selection process, but selecting it causes an error.

In the second approach, the function does not satisfy its requirements for `bool` and is excluded from the set of eligible overloads.

Therefore:

- When you want to explicitly prohibit a particular input and explain the reason to the user, a Deleted Overload is a suitable choice.
- When you want to define the set of valid inputs using general and composable rules, Concepts are usually a better choice.
- Some APIs can combine both approaches, but care must be taken to prevent Deleted Overloads and Constraints from producing unexpected Overload Resolution behavior.

## **Deprecation vs. Deletion**

### **Deprecated Functions vs. Deleted Functions**

An important consideration in API design is that `[[deprecated]]` and `= delete` serve two different purposes.

The `[[deprecated]]` attribute has been available since C++14. It allows programmers to indicate that using an API is no longer recommended, while still permitting its use.

In contrast, `= delete` makes using a function invalid.

For example:

```cpp
class Network {
public:
    [[deprecated("Use connect() instead.")]]
    void oldConnect() {
        // Legacy implementation
    }

    void connect() {
        // Modern implementation
    }
};
```

In this case, using `oldConnect` typically produces a Warning, but Compilation is still allowed.

Now suppose that after several releases, we decide to remove this API completely:

```cpp
class Network {
public:
    void oldConnect() = delete(
        "This API has been removed. "
        "Use connect() instead."
    );

    void connect() {
        // Modern implementation
    }
};
```

From this point onward, using `oldConnect` results in a Compilation error.

### **A Gradual Strategy for Removing Legacy APIs**

One important application of P2573R2 is managing the lifecycle of APIs.

For example, an API can be phased out through several development stages:

1. **Stage 1: Introduce the New API**

   The new API is provided alongside the old one.
   ```cpp
   void connect();
   void oldConnect();
   ```
2. **Stage 2: Deprecate the Old API**

   Using the old API produces a Warning.
   ```cpp
   [[deprecated("Use connect() instead.")]]
   void oldConnect();
   ```
3. **Stage 3: Delete the Old API**

   In a subsequent release, using the old API becomes invalid.
   ```cpp
   void oldConnect() = delete(
       "This API was removed. Use connect() instead."
   );
   ```

This strategy is particularly important for public libraries because it gives users time to migrate and eventually allows the reason for removing an API to be displayed directly in compiler diagnostics.

An important point is that `[[deprecated]]` and `= delete` are not interchangeable. The former warns about API usage, while the latter establishes a definitive language-level restriction.

## **Advanced Considerations in Deleted Function Behavior**

### **Effects on Overload Resolution**

One of the most important characteristics of a Deleted Function is that, unlike a nonexistent function or a function whose Constraints are not satisfied, it still participates in Overload Resolution.

For example:

```cpp
void print(int) {
    // Print integer
}

void print(double) {
    // Print floating-point value
}

void print(bool) = delete(
    "Use an integer or floating-point value."
);
```

Consider the following call:

```cpp
print(true);
```

The deleted `print(bool)` function is the best Candidate. Consequently, it is selected, and the program becomes ill-formed.

An important point is that the compiler does not exclude a deleted function from the Overload Set simply because it is deleted.

This behavior is particularly useful in API design because it allows developers to prevent an undesirable overload from being selected, even when other implicit conversions are available.

### **Behavior with Ambiguous Overloads**

Adding a Deleted Overload does not always guarantee that its custom diagnostic message will be displayed.

For example:

```cpp
void process(long) = delete(
    "Use process(int) instead."
);

void process(unsigned long) = delete(
    "Use process(int) instead."
);
```

In such situations, depending on the argument type, multiple Candidates may have equivalent rankings during Overload Resolution.

If the result is an Ambiguous Overload, the compiler reports an ambiguity diagnostic rather than necessarily displaying the custom message of one of the deleted functions.

Therefore, to design reliable diagnostic messages, the overload set should be structured so that the intended deleted function is actually the best Candidate.

### **Taking the Address of a Deleted Function**

One less familiar detail of the standard is that the prohibition on using a Deleted Function is not limited to direct function calls.

For example:

```cpp
void operation() = delete(
    "This operation is not available."
);

int main() {
    auto* ptr = &operation;
}
```

This code is also ill-formed because forming a Pointer to a deleted function constitutes a reference to that function.

This restriction can also apply to references appearing in Unevaluated Expressions.

For example:

```cpp
#include <type_traits>

void operation() = delete(
    "This operation is not available."
);

// This declaration is ill-formed.
using Result = decltype(operation());
```

However, there is an important exception: merely performing an Implicit ODR-use of a Virtual Function does not, by itself, constitute a prohibited reference to that function.

These details are explained in the standard's Deleted Definitions section.

### **Behavior with Virtual Functions and Overrides**

The ordinary Deleted Function rules also apply to Virtual Functions.

For example:

```cpp
struct Base {
    virtual void execute() = delete(
        "Execution is not supported by Base."
    );
};

struct Derived : Base {
    void execute() override = delete(
        "Execution is not supported by Derived."
    );
};
```

In this example, the Virtual Function in the base class is deleted, and the derived class also provides a deleted Override.

Under the design of P2573R2, it is possible to provide a different message in an Override.

Furthermore, differences between messages, or the absence of a message in Override declarations, should not change the fundamental meaning of the deleted function.

An important point is that a Deleted Function cannot be replaced with an ordinary, non-deleted Override. The rules governing Deleted Virtual Functions must still be followed.

## **Limitations and Common Mistakes**

### **Misconception About Message Execution During Compilation**

The message supplied to `= delete` is not an executable expression.

```cpp
void operation() = delete(
    "This operation is unavailable."
);
```

No function is called to generate the message, and there is no Runtime Cost.

The message is simply information that the compiler can use in its diagnostics.

### **Misconception About Guaranteed Diagnostic Formatting**

The standard does not specify the exact format of diagnostics.

For example, one compiler might display the message on the same line as the error, while another might place it on a separate line.

An IDE or Build System may also modify how the message is presented.

Therefore, your tools should not depend on the exact diagnostic output produced by a particular compiler.

### **Using Long and Ambiguous Messages**

One common mistake is writing excessively long messages that do not clearly explain why a function was deleted.

For example:

```cpp
void process(bool) = delete(
    "This function should not be called because "
    "there are several reasons related to the internal "
    "implementation and design of this library."
);
```

A better approach is to keep the message short, precise, and solution-oriented:

```cpp
void process(bool) = delete(
    "Boolean input is not supported. Use process(int)."
);
```

A good message generally has three characteristics:

- It identifies the prohibited operation.
- It explains the most important reason for the restriction.
- It suggests the correct alternative whenever possible.

### **Using Deleted Functions Instead of Validation**

`= delete` is suitable for restrictions that can be identified at the Type System and Overload Resolution levels.

However, it is not suitable for validating data whose values are only known at Runtime.

For example, if a function accepts only positive values, deleting an overload cannot enforce this restriction for all possible inputs.

```cpp
void setValue(int value) {
    if (value <= 0) {
        throw std::invalid_argument(
            "Value must be positive."
        );
    }
}
```

In such situations, Runtime Validation remains necessary.

### **Limitations of Dynamic Messages**

With the current design of this feature, the message must be an `unevaluated-string`.

Consequently, the message cannot be generated based on a Template type, parameter value, or Compile-Time Computation.

For example, the following approach is not supported by P2573R2:

```cpp
template<typename T>
void process(T) = delete(
    getTypeName<T>()
);
```

To generate more complex messages that depend on Template types, other mechanisms such as `static_assert` can be used in an appropriate context. However, this approach is not equivalent to a Deleted Overload in terms of where the error occurs or how it behaves.

### **Diagnostic Messages vs. SFINAE**

An important point is that Deleted Functions are not an SFINAE mechanism.

If a deleted function is selected during Overload Resolution, using it makes the program ill-formed.

In contrast, if a Template's Constraints are not satisfied, it may be excluded from the set of eligible Candidates, allowing another overload to be selected.

This distinction is important when designing Generic APIs.

If the goal is to remove a Candidate from the selection process, use Constraints and Concepts.

If the goal is to select a particular Candidate and then provide a meaningful error explaining why its use is prohibited, a Deleted Function is more appropriate.

## **Compiler Compatibility and Portability**

### **Feature-Test Macro**

One important change introduced by P2573R2 is a new Macro for detecting compiler support for Deleted Functions with diagnostic messages.

The Macro is:

```cpp
__cpp_deleted_function
```

Its standardized value is:

```cpp
202403L
```

Therefore, the Preprocessor can be used to check whether this feature is supported:

```cpp
#if defined(__cpp_deleted_function) && \
    __cpp_deleted_function >= 202403L

    #define HAS_DELETED_FUNCTION_MESSAGES 1

#else

    #define HAS_DELETED_FUNCTION_MESSAGES 0

#endif
```

This Macro is a Language Feature-Test Macro and does not depend on the Standard Library.

It is also important to note that this Macro applies to Deleted Functions in general and is not limited to a particular function type or Constructor.

### **Compiler Support Status**

According to published compiler support documentation, the implementation status of this feature has been reported as follows:

| Compiler | Version                               | Status                     |
| -------- | ------------------------------------- | -------------------------- |
| GCC      | 15                                    | Supported                  |
| Clang    | 19                                    | Supported                  |
| MSVC     | Requires checking the current version | Not conclusively confirmed |

For GCC, implementation of this feature was completed in the GCC 15 development branch.

For Clang, implementation of P2573R2 was also added during the development of Clang 19.

The following resources are useful for checking the latest support status:

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [C++26 Compiler Support Matrix](https://cppref.cc/docs/cpp/library/compiler_support/26/?utm_source=chatgpt.com)
- [Clang P2573R2 Implementation](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240408/565843.html?utm_source=chatgpt.com)

An important point is that simply selecting `-std=c++26` or `-std=c++2c` does not guarantee that every C++26 feature has been implemented in the selected compiler.

For this reason, using the Feature-Test Macro is a more appropriate way to check support for this feature.

### **Testing Compiler Support**

To test compiler support in practice, the following program can be compiled:

```cpp
#include <iostream>

#if defined(__cpp_deleted_function) && \
    __cpp_deleted_function >= 202403L

void process(bool) = delete(
    "Boolean values are not supported. Use process(int)."
);

#else

#error "Compiler does not support P2573R2."

#endif

int main() {
    std::cout << "P2573R2 is supported.\n";
}
```

If the compiler supports this feature, the program compiles successfully.

If the compiler does not support it, the message associated with `#error` is displayed.

Note that to see the custom diagnostic, the deleted function must actually be called. Simply declaring it does not produce an error.

## **Relationship to Other Diagnostic Features in C++**

### **Comparing Custom Diagnostic Message Capabilities**

The new C++26 feature is part of the ongoing development of diagnostic capabilities in C++.

Across different standard versions, custom messages have been introduced for several language mechanisms.

| Feature                               | Standard Version | Purpose                                            |
| ------------------------------------- | ---------------- | -------------------------------------------------- |
| `static_assert(condition, "message")` | C++11            | Generate a Compile-Time Error                      |
| `[[deprecated("message")]]`           | C++14            | Explain Deprecation                                |
| `[[nodiscard("message")]]`            | C++20            | Provide a Warning message when a result is ignored |
| `= delete("message")`                 | C++26            | Explain why using a function is prohibited         |

For example, `static_assert` is suitable for checking compile-time conditions:

```cpp
static_assert(sizeof(int) >= 4,
              "Integer type must be at least 4 bytes.");
```

The `[[deprecated]]` attribute is useful for indicating that an API is outdated:

```cpp
[[deprecated("Use newFunction() instead.")]]
void oldFunction();
```

The `[[nodiscard]]` attribute is used to discourage ignoring a function's result:

```cpp
[[nodiscard("The result must be checked.")]]
int calculate();
```

However, the new `= delete("message")` capability is specifically designed to explain why using a particular operation is prohibited.

Therefore, although these mechanisms share the ability to provide custom messages, they serve different purposes and should not be used interchangeably.

## **Summary**

Deleted Functions with Diagnostic Messages are a useful improvement introduced in C++26 through proposal P2573R2.

Previously, `= delete` made it possible to prevent the use of a function, but API developers had no direct mechanism for explaining the reason for this restriction in compiler diagnostics.

With the addition of the new syntax:

```cpp
void function() = delete("Reason for deletion.");
```

Developers can now communicate the reason for prohibiting an operation directly alongside the compilation error.

The most important applications of this feature include:

- Preventing undesirable Implicit Conversions.
- Providing meaningful messages for Deleted Overloads.
- Explaining why Constructors and Conversion Operators are deleted.
- Guiding users toward alternative APIs.
- Managing the gradual retirement of legacy APIs.
- Improving the development experience for Library and Framework users.

From an API design perspective, the key point is that a Deleted Function is not merely a mechanism for preventing usage. It can also serve as part of the API's compile-time documentation, providing users with directly accessible explanations when they attempt to perform prohibited operations.

## **References**

### **WG21 Standardization Papers**

- **P2573R2:** [= delete("should have a reason")](https://open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2573r2.html?utm_source=chatgpt.com) — The original proposal introducing diagnostic messages for Deleted Functions.
- **P2573R1:** [Previous Version of the Proposal](https://open-std.org/JTC1/SC22/WG21/docs/papers/2023/p2573r1.html?utm_source=chatgpt.com) — An earlier version of the proposal.
- **P2741R3:** [User-Generated static_assert Messages](https://wg21.link/P2741R3?utm_source=chatgpt.com) — Extending compile-time messages in `static_assert`.
- **N2346:** [Deleted Functions](https://wg21.link/N2346?utm_source=chatgpt.com) — The original foundations for introducing Deleted Functions in C++11.

### **Compiler Documentation and Implementations**

- [GCC C++ Standards Support](https://gcc.gnu.org/projects/cxx-status.html?utm_source=chatgpt.com)
- [Clang Implementation of P2573R2](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240408/565843.html?utm_source=chatgpt.com)
- [C++ Feature-Test Macros](https://cppreference.net/cpp/experimental/feature_test.html?utm_source=chatgpt.com)

### **Standardization Note**

P2573R2 was approved during the March 2024 meeting, and its changes were accepted into the C++26 Working Paper. This feature is an incremental extension to the Language Core and does not change the runtime behavior of existing Deleted Functions.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>