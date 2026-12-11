<div align="center">

[🇺🇸 English](./std_variant_improvements.md) | [🇮🇷 فارسی](../../fa/cpp23/std_variant_improvements.md)

</div>

---

# **Improvements to std::variant in C++23**

## **Introduction**

`std::variant` was introduced into the C++ Standard Library in C++17, providing a type-safe way to store values of multiple different types in a single variable.

It can be considered a modern alternative to some use cases of `union`, with the important difference that `std::variant` safely manages object lifetimes, construction and destruction of its alternatives, and identification of the currently active type.

For example, suppose we need a variable that can store one of three types: `int`, `double`, or `std::string`.

```
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<int, double, std::string> value;

    value = 42;

    std::cout << std::get<int>(value) << '\n';

    value = 3.14;

    std::cout << std::get<double>(value) << '\n';

    value = "Hello";

    std::cout << std::get<std::string>(value) << '\n';
}
```

In this example, the `value` variable stores exactly one of its specified types at any given time.

C++23 did not introduce fundamental changes to the design of `std::variant`. However, it introduced an important and practical improvement to how `std::visit` can be used, addressing a previous limitation.

The most significant C++23 change related to `std::variant` is:

\- Support for classes that publicly and unambiguously derive from `std::variant` when used with `std::visit`.

We will first examine the previous behavior, then explore the new change, its design rationale, practical applications, and limitations.

## **Overview of Changes in C++23**

To avoid confusing new features with existing functionality, it is useful to examine the changes related to `std::variant` in two groups.

| Feature                                                         | Standard                              | Proposal |
| --------------------------------------------------------------- | ------------------------------------- | -------- |
| Support for classes derived from `std::variant` in `std::visit` | C++23                                 | P2162R2  |
| Completion of `constexpr` support in `std::variant`             | C++23 (also applied as a DR to C++20) | P2231R1  |
| Addition of the member function `visit`                         | C++26                                 | P2637R3  |

It is important to note that the third feature belongs to C++26, not C++23. Therefore, it should not be considered a C++23 feature.

## **Feature 1: Inheriting from std::variant and Using std::visit**

### **The Problem in Previous Versions**

In C++17, `std::visit` was designed to accept objects that were directly of type `std::variant`.

For example:

```
#include <iostream>
#include <string>
#include <variant>

using Value = std::variant<int, double, std::string>;

int main() {
    Value value = 42;

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

This code is perfectly valid.

However, suppose we want to define our own custom type by deriving from `std::variant`, allowing us to add additional behavior or functionality.

```
#include <iostream>
#include <string>
#include <variant>

using BaseVariant = std::variant<int, double, std::string>;

class MyVariant : public BaseVariant {
public:
    using BaseVariant::BaseVariant;

    void printType() const {
        std::cout << "MyVariant\n";
    }
};

int main() {
    MyVariant value = 42;

    value.printType();

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

Under the original C++17 standard, this use of `std::visit` was not guaranteed to be supported because `std::visit` was specified for `std::variant` itself and did not provide standard support for derived classes.

This limitation became relevant when developers wanted to use the capabilities of `std::variant` while also building a custom abstraction on top of it.

### **The C++23 Solution**

Proposal P2162R2, titled:

`Inheriting from std::variant`

standardized the ability to use classes derived from `std::variant` with `std::visit`.

Starting with C++23, if a class publicly and unambiguously derives from `std::variant`, its objects can be passed directly to `std::visit`.

The previous example is now valid and portable under the C++23 standard:

```
#include <iostream>
#include <string>
#include <variant>

using BaseVariant = std::variant<int, double, std::string>;

class MyVariant : public BaseVariant {
public:
    using BaseVariant::BaseVariant;

    void printType() const {
        std::cout << "MyVariant\n";
    }
};

int main() {
    MyVariant value = 42;

    value.printType();

    std::visit([](const auto& item) {
        std::cout << item << '\n';
    }, value);
}
```

There is no need to convert the `MyVariant` object to its base type or use `static_cast`.

`std::visit` automatically recognizes the appropriate base type and performs visitation on it.

### **Understanding Public and Unambiguous Inheritance**

This feature does not mean that every form of inheritance from `std::variant` is supported.

To use this functionality, the following conditions must be satisfied:

- Inheritance must be `public`.
- The path to the `std::variant` base class must be unambiguous.
- The object must actually derive from a valid `std::variant` specialization.

For example, private inheritance does not provide this functionality:

```
using BaseVariant = std::variant<int, double>;

class PrivateVariant : private BaseVariant {
public:
    using BaseVariant::BaseVariant;
};
```

Similarly, if a class has multiple ambiguous paths to `std::variant`, it does not qualify for this feature.

### **Practical Application: Inheriting from std::variant**

One practical application of this feature is creating a custom wrapper for a collection of data types.

Suppose we have several Command types in a command-processing system:

```
#include <iostream>
#include <string>
#include <variant>

struct StartCommand {
    int id;
};

struct StopCommand {
    int id;
};

struct RenameCommand {
    std::string name;
};

using CommandVariant =
    std::variant<StartCommand, StopCommand, RenameCommand>;

class Command : public CommandVariant {
public:
    using CommandVariant::CommandVariant;

    void execute() const {
        std::visit([](const auto& command) {
            using T = std::decay_t<decltype(command)>;

            if constexpr (std::is_same_v<T, StartCommand>) {
                std::cout << "Starting: " << command.id << '\n';
            }
            else if constexpr (std::is_same_v<T, StopCommand>) {
                std::cout << "Stopping: " << command.id << '\n';
            }
            else if constexpr (std::is_same_v<T, RenameCommand>) {
                std::cout << "Renaming: " << command.name << '\n';
            }
        }, *this);
    }
};

int main() {
    Command command = StartCommand{10};

    command.execute();
}
```

In this example, the `Command` type not only stores one of the Command types but also provides its own `execute` behavior.

This example uses the following features:

- `std::variant` to store one of the Command types.
- Inheritance to create a custom type.
- `std::visit` to execute behavior according to the active type.
- `if constexpr` to select the appropriate operation at compile time.

Note that this example also requires the `<type_traits>` header for `std::decay_t` and `std::is_same_v`.

The complete set of required headers is:

```
#include <iostream>
#include <string>
#include <type_traits>
#include <variant>
```

### **Design Consideration: Is Inheriting from std::variant Always Appropriate?**

The new C++23 support does not mean that inheriting from `std::variant` is always the best design.

In many projects, Composition remains a more appropriate choice.

For example:

```
using CommandVariant =
    std::variant<StartCommand, StopCommand, RenameCommand>;

class Command {
private:
    CommandVariant value_;

public:
    void execute() const {
        std::visit([](const auto& command) {
            // Execute the appropriate command
        }, value_);
    }
};
```

In this design, `Command` owns a `std::variant` rather than deriving from it.

The advantage of Composition is that we have greater control over the class's public interface and do not automatically expose all the operations and capabilities of the base type to users.

**When is inheritance appropriate?**

- When we genuinely want to define a new type of `std::variant`.
- When we want to preserve the constructors and interface of the base type.
- When adding a few custom behaviors to a Variant is reasonable.

**When is Composition more appropriate?**

- When we want to expose a more restricted public interface.
- When we need complete control over changes to the internal state.
- When our class is not conceptually a `std::variant` but merely uses one as an implementation detail.

## **Feature 2: Completing constexpr Support in std::variant**

### **The Problem in Previous Versions**

One of the important features of C++20 was the expansion of `constexpr` capabilities.

In this standard, a significant portion of `std::variant` operations became usable at compile time. However, `constexpr` support was not yet complete for all operations.

For example, some operations related to managing the stored value, such as `emplace` and `swap`, still had limitations when used in compile-time contexts.

This meant that we could not use all `std::variant` capabilities in fully compile-time computations.

### **The P2231R1 Proposal**

Proposal P2231R1 was introduced under the title:

`Add further constexpr support for optional and variant`

The purpose of this proposal was to complete `constexpr` support in both `std::optional` and `std::variant`.

This change made additional operations of these two types available in constant evaluation contexts.

The feature was standardized in C++23 and was also treated as a Defect Report against C++20. Consequently, some compilers and standard library implementations support it even when compiling in C++20 mode.

### **Understanding Fully constexpr Support**

Consider the following example:

```
#include <variant>

constexpr int calculate() {
    std::variant<int, double> value{10};

    value.emplace<double>(3.14);

    value.emplace<int>(20);

    return std::get<int>(value);
}

static_assert(calculate() == 20);

int main() {}
```

In this example:

- A `std::variant` is initially constructed at compile time.
- Its stored alternative is changed using `emplace`.
- Another value with a different type is stored in it.
- Finally, the stored value is retrieved using `std::get`.
- The `static_assert` statement checks the result of the computation at compile time.

The important point is that every operation required to execute this function must support `constexpr` evaluation in the relevant context.

### **constexpr Support Across Different Operations**

In modern versions, many of the primary `std::variant` operations can be used in compile-time computations.

| Operation           | Description                                    |
| ------------------- | ---------------------------------------------- |
| Constructor         | Constructing a Variant at compile time         |
| Assignment          | Changing the Variant's value at compile time   |
| `emplace`           | Constructing a new value in the storage        |
| `swap`              | Swapping the contents of two Variants          |
| `index`             | Retrieving the index of the active alternative |
| `get`               | Accessing the stored value                     |
| `holds_alternative` | Checking the active alternative                |
| `get_if`            | Conditionally accessing the stored value       |

However, an operation being `constexpr` does not mean that every data type can be used in every compile-time context.

The stored type must also satisfy the requirements for constant evaluation. For example, its construction, destruction, and other required operations must be valid during constant evaluation.

### **Practical Application of constexpr std::variant**

One useful application of this capability is implementing small, compile-time State Machines.

For example:

```
#include <variant>

struct Idle {
    constexpr int execute() const {
        return 0;
    }
};

struct Running {
    constexpr int execute() const {
        return 1;
    }
};

struct Stopped {
    constexpr int execute() const {
        return -1;
    }
};

using State = std::variant<Idle, Running, Stopped>;

constexpr int evaluate() {
    State state{Idle{}};

    state.emplace<Running>();

    return std::visit([](const auto& current) {
        return current.execute();
    }, state);
}

static_assert(evaluate() == 1);

int main() {}
```

In this example, a simple State Machine with three states is defined.

Changing the state and executing the operation associated with the active state are both performed at compile time.

This approach can be useful for:

- Constant computations and precomputed results.
- Creating fixed configurations.
- Validating data at compile time.
- Implementing some small and limited State Machines.

However, using `constexpr std::variant` is neither necessary nor appropriate for every State Machine. If the states depend on runtime data, an ordinary `std::variant` is perfectly sufficient.

## **Checking Feature-Test Macros in C++23**

To detect standard library support for the newer `std::variant` capabilities, we can use its associated Feature-Test Macro.

The macro is:

`__cpp_lib_variant`

This macro is available through both the `<version>` and `<variant>` headers.

Its important values are:

| Macro Value | Feature                                     | Standard |
| ----------- | ------------------------------------------- | -------- |
| `201606L`   | Initial introduction of `std::variant`      | C++17    |
| `202102L`   | Support for derived classes in `std::visit` | C++23    |
| `202106L`   | Completion of `constexpr` support           | C++23    |

The macro value increases cumulatively. Therefore, if its value is at least `202106L`, both features discussed above are covered.

### **Checking Support at Compile Time**

We can use the following code to check support for the C++23 capabilities:

```
#include <variant>

#if defined(__cpp_lib_variant)

    #if __cpp_lib_variant >= 202106L
        #define HAS_FULLY_CONSTEXPR_VARIANT 1
    #else
        #define HAS_FULLY_CONSTEXPR_VARIANT 0
    #endif

    #if __cpp_lib_variant >= 202102L
        #define HAS_DERIVED_VARIANT_VISIT 1
    #else
        #define HAS_DERIVED_VARIANT_VISIT 0
    #endif

#else

    #define HAS_FULLY_CONSTEXPR_VARIANT 0
    #define HAS_DERIVED_VARIANT_VISIT 0

#endif

int main() {}
```

In this example, the two capabilities are checked independently.

Note that simply enabling `-std=c++23` is not sufficient to guarantee support. The compiler version and, particularly, the accompanying standard library implementation must also support these features.

## **Important Differences Between C++23 and C++26 std::variant**

A common mistake when examining standard revisions is attributing features from a later standard to the current one.

There is an important distinction concerning `std::variant` that should be understood.

### **Introduction of std::variant::visit in C++26**

In C++17, we used the following free function to invoke a Visitor on a Variant:

```
std::visit(visitor, value);
```

This remains the standard approach in C++23.

However, C++26 introduces a new capability through Proposal P2637R3, allowing `visit` to be called directly on the Variant object.

For example:

```
#include <iostream>
#include <variant>

int main() {
    std::variant<int, double> value = 42;

    value.visit([](const auto& item) {
        std::cout << item << '\n';
    });
}
```

This feature belongs to C++26 and should not be confused with the support for derived classes introduced in C++23.

The Feature-Test Macro for this capability also has the value `202306L`.

## **Important Design Considerations and Limitations**

### **Inheriting from std::variant vs. Type Conversion**

One important point is that the new C++23 capability does not change the behavior of converting a Derived object to its Base class.

In fact, converting a derived class object to its base class has always been supported by the C++ language.

The new change concerns the contract of `std::visit` itself. In other words, the Standard Library now officially accepts qualifying derived classes.

Therefore, we should not confuse these two concepts:

- **Language Feature:** Converting a Derived object to its Base type.
- **Library Feature:** Accepting a class derived from `std::variant` in `std::visit`.

### **Considerations Regarding the Visitor**

Support for derived classes does not change the requirements imposed on a Visitor.

For example, if a Variant contains the following three types:

```
using Value = std::variant<int, double, std::string>;
```

The Visitor must still be able to handle every possible alternative.

For example:

```
std::visit([](const auto& value) {
    // Handle the active alternative
}, value);
```

Also, if we pass multiple Variants to `std::visit` simultaneously, the Visitor must support every possible combination of their alternatives.

The total number of combinations is equal to the product of the number of alternatives in the individual Variants.

### **Considerations Regarding valueless_by_exception**

The new C++23 capabilities do not eliminate the `valueless_by_exception` state.

Under certain circumstances, a failed operation involving a change of alternative can still leave a Variant without an active value.

Therefore, if the application design depends on handling this state, we must continue using `valueless_by_exception`.

```
if (value.valueless_by_exception()) {
    // Handle the invalid state
}
```

This is not directly related to the new inheritance capability; it is an existing characteristic of `std::variant`.

### **Compiler Compatibility Considerations**

Support for a language standard does not necessarily mean that every feature of its standard library has been implemented.

For example, a compiler may support C++23 language syntax while the version of its accompanying Standard Library has not yet implemented some of the `std::variant` changes.

Therefore, for projects that must build with multiple toolchains, checking Feature-Test Macros is an appropriate way to detect available capabilities.

## **Summary**

The changes related to `std::variant` in C++23 primarily focus on improving usability and completing existing capabilities rather than introducing an entirely new structure.

The most important improvements are:

- **P2162R2:** Enables `std::visit` to work with classes that publicly and unambiguously derive from `std::variant`.
- **P2231R1:** Completes `constexpr` support in `std::variant` and `std::optional`, allowing them to be used more extensively in constant evaluation.

We should also remember that `std::variant::visit` belongs to C++26, not C++23.

From a software design perspective, the most important takeaway is that C++23 makes `std::variant` more flexible when building custom abstractions. However, this does not mean that Inheritance is inherently better than Composition. The choice between these approaches should still depend on the class's responsibilities and the interface it needs to provide.

## **References**

- [P2162R2 — Inheriting from std::variant](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2162r2.html?utm_source=chatgpt.com)
- [P2231R1 — Add further constexpr support for optional and variant](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2021/p2231r1.html?utm_source=chatgpt.com)
- [P2637R3 — Member visit](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2023/p2637r3.html?utm_source=chatgpt.com)
- [cppreference — std::variant](https://en.cppreference.com/w/cpp/utility/variant?utm_source=chatgpt.com)
- [cppreference — std::visit](https://en.cppreference.com/w/cpp/utility/variant/visit2?utm_source=chatgpt.com)

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>