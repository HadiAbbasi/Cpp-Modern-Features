<div align="center">

[🇺🇸 English](./unnamed-placeholder-variables.md) | [🇮🇷 فارسی](../../fa/cpp26/unnamed-placeholder-variables.md)

</div>

---

# **Placeholder Variables Without Names in C++26**

## **Introduction**

C++26 introduces a feature that allows variables to be declared without assigning them an identifier.

This feature is known as **Placeholder Variables Without Names**. Its primary purpose is to eliminate warnings related to unused variables in situations where the programmer intentionally does not need a variable's value but still requires the variable itself to exist.

In previous C++ standards, declaring a variable generally required choosing a name for it, even if that name would never be used. In such situations, the compiler might issue an `unused variable` warning.

C++26 removes this limitation by allowing variables to be declared without a usable name in specific contexts.

This feature is not merely another way to ignore variables; it provides a more precise way to express the programmer's intent at the language level.

## **What Are Placeholder Variables Without Names?**

This feature uses the `_` (Underscore) character as a special placeholder in variable declarations.

An important detail is that `_` is still considered an Identifier syntactically, but in this particular usage, C++ treats it as a name-independent declaration.

For example, in previous C++ standards, we could write:

```cpp
void process() {
    int unusedValue = 42;
}
```

If `unusedValue` is never used, the compiler may issue an unused-variable warning.

A common solution in previous standards was to use the following Attribute:

```cpp
void process() {
    [[maybe_unused]] int unusedValue = 42;
}
```

However, in C++26, we can write:

```cpp
void process() {
    int _ = 42;
}
```

Here, using `_` implicitly conveys the same intent as `[[maybe_unused]]`.

In other words, the programmer tells the compiler that this variable is intentionally left unused and that no unused-variable warning is necessary.

### **Difference Between a Placeholder Variable and Omitting the Declaration Entirely**

One important aspect of this feature is the distinction between ignoring a variable and omitting its declaration entirely.

Suppose a function calculates a value, but we do not need its result:

```cpp
int calculateValue() {
    return 42;
}

void process() {
    calculateValue();
}
```

In this example, the function is called, but its return value is ignored.

Now suppose we need an actual variable, for example, to create an object that remains alive throughout a scope and performs a specific operation when that scope ends.

In such situations, simply omitting the variable declaration is not an option because the object itself and its lifetime are important.

The new C++26 feature is particularly useful in such cases:

```cpp
void process() {
    std::lock_guard _{mutex};

    // Critical section
}
```

In this example, a `std::lock_guard` object is created, and its destructor is executed when the scope ends.

Therefore, even if we never need to access the variable itself, its existence is essential for resource management.

## **Syntax and Usage Rules**

### **The Special Identifier&#x20;**`_`

In C++26, `_` can be used as a variable name in contexts where the language permits placeholder declarations.

For example:

```cpp
void process() {
    int _ = 10;
    int _ = 20;
    int _ = 30;
}
```

This code is valid in C++26.

In previous C++ standards, declaring multiple variables with the same name in a single scope was not allowed and resulted in a redefinition error.

However, with this feature, multiple declarations using `_` can coexist within the same scope.

An important point is that these are still actual variables. Their Initialization, Storage Duration, and Lifetime follow the usual rules for variables.

### **Usage Rules Across Different Scopes**

Using `_` is not permitted in every variable declaration context.

According to the design of P2169R4, this feature is intended for specific cases:

- Variables with Automatic Storage Duration.
- Structured Bindings that are not declared at Namespace Scope.
- Variables introduced through Init-Capture in Lambdas.
- Non-static Data Members in classes.

For example:

```cpp
void process() {
    int _ = 10;
    int _ = 20;

    {
        int _ = 30;
        assert(_ == 30);
    }

    // The outer placeholder can be used again.
}
```

In this example, declaring `_` again in the inner scope causes the outer declaration to be shadowed within that scope.

After leaving the inner scope, the outer declaration becomes accessible again, provided no other declaration of `_` shadows it.

### **Restrictions on Using&#x20;**`_`**&#x20;in Expressions**

One of the most important rules of this feature is that after multiple placeholders named `_` have been declared in the same scope, `_` can no longer be used to access one of them.

For example:

```cpp
void process() {
    int _ = 10;
    int _ = 20;

    // Error: Ambiguous reference to '_'
    // int value = _;
}
```

The reason for this restriction is that multiple declarations with the same name exist, making it impossible to determine which variable the programmer intends to access.

However, if only one variable named `_` exists in the scope, it can still be used:

```cpp
void process() {
    int _ = 42;

    int value = _;
}
```

Therefore, there is an important distinction between a single variable named `_` and multiple placeholders named `_`.

## **Compiler Behavior and Semantic Properties**

### **Initialization and Lifetime**

Placeholder variables do not differ from ordinary variables in terms of Initialization and Lifetime.

For example:

```cpp
#include <string>

void process() {
    std::string _ = "Hello";

    // The string remains alive until the end of this scope.
}
```

In this example, a `std::string` object is created and remains alive until the scope ends.

Using `_` does not eliminate the object, skip its Initialization, or shorten its Lifetime.

This is particularly important when working with RAII objects.

### **Type Deduction and the Use of auto**

Type Deduction rules apply in the same way as they do to ordinary variables.

For example:

```cpp
void process() {
    auto _ = 42;
    auto _ = 3.14;
    auto _ = "Hello";
}
```

In these examples, each variable's type is deduced from its initializer.

Therefore, using a placeholder does not introduce any special changes to the rules governing `auto`.

Similarly, ordinary Declaration Specifiers such as `const` and `constexpr` can be used whenever the declaration is otherwise valid:

```cpp
void process() {
    const auto _ = 42;
    constexpr auto _ = 100;
}
```

### **The Behavior of [[maybe_unused]]**

One of the main characteristics of this feature is its direct relationship with the standard `[[maybe_unused]]` Attribute.

According to P2169R4, declarations recognized as Name-independent Declarations implicitly receive the behavior of `[[maybe_unused]]`.

As a result, the compiler should not issue a warning solely because such a variable is unused.

For comparison, in previous standards, we would write:

```cpp
[[maybe_unused]] auto unusedValue = calculateValue();
```

However, in C++26, we can write:

```cpp
auto _ = calculateValue();
```

This approach is not only shorter but also communicates the programmer's intent more clearly.

It is important to note that this does not disable every warning associated with a declaration. Other errors and warnings related to types, Initialization, or language rules can still be reported.

## **Practical Applications**

### **Using Structured Bindings**

One important application of Placeholder Variables is in Structured Bindings.

Since C++17, Structured Bindings have allowed us to extract multiple values from an object.

For example:

```cpp
#include <tuple>

std::tuple<int, std::string, double> getData() {
    return {10, "Hello", 3.14};
}

void process() {
    auto [id, name, price] = getData();
}
```

Suppose we only need `id` and `price`, and the value of `name` is irrelevant.

In previous standards, we could use an Attribute or an unnecessary name:

```cpp
void process() {
    [[maybe_unused]] auto [id, name, price] = getData();
}
```

However, this approach still requires us to declare a name for a value we do not need.

In C++26, we can use `_` instead:

```cpp
void process() {
    auto [id, _, price] = getData();
}
```

Now it is clear that the second value is intentionally ignored.

Another advantage of this feature is that we can ignore multiple values simultaneously:

```cpp
void process() {
    auto [_, name, _, price, _] = getData();
}
```

The example above is intended only to demonstrate placeholder usage. The number and types of elements must, of course, match the actual structure of the returned object.

### **Resource Management with RAII**

Another important application of this feature is resource management through RAII.

In C++, many objects are created solely to produce side effects during Construction and Destruction.

For example, `std::lock_guard` is responsible for managing a Mutex lock.

```cpp
#include <mutex>

std::mutex mutex;

void process() {
    std::lock_guard<std::mutex> lock(mutex);

    // Critical section
}
```

In this example, the `lock` variable is never directly used inside the function body.

However, removing it would prevent the Mutex from being locked, changing the program's behavior.

In C++26, we can express our intent more clearly:

```cpp
#include <mutex>

std::mutex mutex;

void process() {
    std::lock_guard<std::mutex> _(mutex);

    // Critical section
}
```

Here, the object is still constructed, locks the Mutex, and releases it when its scope ends.

This pattern is not limited to Mutexes. It is also useful for:

- `std::unique_lock`
- Scope Guard objects
- File management
- Operating system resource management
- Transaction Guards
- Objects whose constructors or destructors have side effects.

In general, whenever an object must exist to manage its Lifetime or perform side effects, but does not need to be accessed directly, this feature can be useful.

### **Using Lambda and Init-Capture**

In Lambda Expressions, we sometimes need to Capture a value even though we never intend to use it directly.

In C++26, we can use `_` in Init-Capture:

```cpp
void process() {
    auto callback = [
        _ = calculateValue()
    ] {
        // Callback implementation
    };
}
```

In this example, `calculateValue()` is evaluated when the Closure Object is created, and its result is stored inside that object.

Although the value is never accessed inside the Lambda body, the Capture still takes place, and its Lifetime is tied to the Lifetime of the Closure Object.

This feature is useful in scenarios where Initialization or retaining a value matters, but the value itself does not need a usable name.

### **Using Non-static Data Members in Classes**

The placeholder feature is also intended for Non-static Data Members.

For example:

```cpp
class Resource {
    int _ = 10;
    int _ = 20;
};
```

In this example, two independent Members are declared, neither of which has a usable name for ordinary access.

Both Members are still part of the Object and participate in its Initialization and Lifetime.

An important point is that this feature cannot be used in the same way for Static Data Members.

For example:

```cpp
class Resource {
    static int _; // Ordinary static member

    // static int _; // Error: Redefinition
};
```

This is because Static Data Members follow different rules regarding Storage Duration and Scope and are not included in the Name-independent Declarations covered by this proposal.

## **Limitations and Important Design Considerations**

### **Difference from Truly Unnamed Variables**

It is important to understand that P2169R4 does not completely eliminate the Identifier from a Declaration.

In fact, `_` is still an Identifier for which C++ defines special behavior.

This distinction is important when considering Name Lookup rules.

For example, multiple placeholders can be declared within a single scope, but after the name has been declared more than once, accessing them through `_` is no longer possible.

Therefore, this feature should not be confused with genuinely unnamed variables or Anonymous Objects.

### **When Is a Named Variable Still Required?**

If we need to access a variable later in the program, we should give it a meaningful name.

For example:

```cpp
void process() {
    auto result = calculateValue();

    if (result > 100) {
        // Process the result
    }
}
```

In this situation, using `_` is not appropriate because our goal is not merely to retain a value; we need to access it later.

Similarly, if a variable is declared in a Template Parameter, Function Parameter, or Requires Clause, we must remember that P2169R4 does not introduce this feature for those contexts.

Regarding Function Parameters, C++ has already allowed parameter names to be omitted:

```cpp
void process(int, double) {
    // Parameter names are not required.
}
```

Therefore, there is no need to use a placeholder for such parameters.

### **Restrictions at Namespace Scope**

One important limitation of this feature concerns Namespace Scope.

For example:

```cpp
namespace app {
    int _ = 10;

    // int _ = 20; // Error: Redefinition
}
```

In this context, `_` is an ordinary name, and it cannot be declared multiple times in the same way as placeholders with Automatic Storage Duration.

This restriction is related to Linkage and Name Mangling considerations.

The design of P2169R4 attempts to keep placeholder functionality within contexts where creating independent names for the Linker is unnecessary.

### **Conflicts with Macros**

In some projects, `_` may already be defined as a Macro.

For example, some Gettext-based projects use the following pattern:

```cpp
#define _(message) gettext(message)
```

In this situation, we must pay attention to Preprocessor behavior.

Because this is a Function-like Macro, it is expanded only when parentheses follow its name.

Therefore, the following declaration is not expanded by this Macro on its own:

```cpp
int _ = 42;
```

However, if Object-like Macros or other definitions with the same name exist, conflicts may occur.

In large projects, checking existing Macros and dependencies before adopting this feature extensively is essential.

### **Readability and Style Considerations**

Despite its advantages, excessive use of `_` can reduce code readability.

For example:

```cpp
void process() {
    auto _ = calculateFirst();
    auto _ = calculateSecond();
    auto _ = calculateThird();
}
```

This code is valid from the language's perspective, but readers cannot understand the semantic purpose of each calculation.

If the operations have meaningful roles, it is better to use descriptive names or provide appropriate explanations for why the values are ignored.

In contrast, using `_` for RAII objects or unnecessary Structured Binding elements is entirely natural and readable.

## **Comparison with Older Approaches**

The following table compares different approaches to handling unused variables.

| Approach                          | Standard      | Description                                                  |
| --------------------------------- | ------------- | ------------------------------------------------------------ |
| Using an ordinary name            | All standards | Allows access to the variable but may produce warnings       |
| Using `[[maybe_unused]]`          | C++17         | Suppresses unused-variable warnings                          |
| Using `_`                         | C++26         | Introduces a placeholder without requiring a meaningful name |
| Omitting the Declaration entirely | All standards | Does not create a variable or perform its Initialization     |

An important point is that these approaches are not interchangeable in every situation.

For example, if we need an object's Lifetime, omitting its Declaration entirely is not an appropriate solution.

On the other hand, if we intend to access a variable later, using a meaningful name remains the best choice.

## **Compiler Support**

The Placeholder Variables feature was introduced through the standardization proposal `P2169R4` and is part of the C++26 standardization effort.

This feature has also been implemented in some compilers before the standard was finalized.

Known implementation status:

| Compiler | Version  |
| -------- | -------- |
| GCC      | GCC 14   |
| Clang    | Clang 18 |

However, a compiler supporting this feature does not necessarily mean that it is enabled in every compilation mode.

To test the feature, we can use C++26 mode:

```bash
g++ -std=c++2c main.cpp -o main
```

Or:

```bash
clang++ -std=c++2c main.cpp -o main
```

Note that newer compiler versions may also support the finalized standard name.

Additionally, some compilers have provided this feature as an Extension in older standard modes. Therefore, successful compilation in an older mode does not necessarily indicate standard-compliant support.

## **Summary**

Placeholder Variables Without Names in C++26 provide a way to explicitly express that a variable is intentionally left unused.

By introducing `_` as a special Identifier, this feature addresses common problems involving unnecessary variable names.

Its most important applications include:

- Ignoring unnecessary elements in Structured Bindings.
- Managing RAII objects without requiring variable names.
- Using Init-Capture in Lambdas.
- Declaring Non-static Data Members that do not require direct access.

Ultimately, the essential point is that `_` does not eliminate the variable. Instead, it allows an actual variable to be declared without requiring a usable name.

## **References**

- **WG21 Paper:** [P2169R4 – A nice placeholder with no name](https://wg21.link/P2169R4?utm_source=chatgpt.com)
- **Compiler Implementation:** [Clang Implementation of P2169R4](https://github.com/llvm/llvm-project?utm_source=chatgpt.com)
- **Technical Article:** [C++26: A placeholder with no name – Sandor Dargo](https://www.sandordargo.com/?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>