<div align="center">

[🇺🇸 English](./static_operator[].md) | [🇮🇷 فارسی](../../en/cpp23/static_operator[].md)

</div>

---

# Static Subscript Operator (`static operator[]`) in C++23

The C++23 standard introduces a feature that allows developers to define the subscript operator (`operator[]`) as a `static` member function in classes and structs. Added to the C++23 standard via proposal P2589R1, this feature removes a long-standing restriction in C++ that previously limited `operator[]` definitions exclusively to non-static member functions.

In earlier versions of the C++ standard, certain operators—such as `operator()`, `operator[]`, `operator->`, and `operator=`—always required an instance of the class (a `this` pointer) to be invoked. With the introduction of `static operator()` in the same standard (proposal P1169R4) alongside support for multiple arguments in `operator[]` (proposal P2128R6), the standardization committee decided to provide language symmetry and performance optimizations for `operator[]` as well.

## Motivation and Problems Solved by This Feature

In modern C++ design—particularly in generic programming, template metaprogramming, and stateless data structures—there are classes that contain no data members and are used purely for mapping or computing values based on their inputs.

Prior to C++23, if a stateless class needed to implement `operator[]`, it had to be defined as a non-static member function (typically marked `const`). This introduced several fundamental issues:

* **Hidden `this` pointer overhead:** At the ABI and machine-code generation level, calling a non-static member function requires passing the `this` pointer as a hidden first argument. Even if the function body never uses `this`, the compiler is forced to place it in a register or push it onto the stack unless the function is completely inlined.
* **Requirement for instantiation:** To invoke `operator[]` on a stateless type, programmers had to instantiate a temporary object of that type just to call the operator on it, even though the operation's logic is entirely independent of any instance state.
* **Asymmetry with other utility functions:** Static member functions can be invoked without an instance or directly via the type name, whereas prior to C++23, this pattern was not possible for subscript access.

## How It Works and Syntax Rules

In C++23, the `static` keyword can be used in the class-level declaration of `operator[]`. Furthermore, because C++23 allows `operator[]` to accept zero, one, or multiple parameters, `static operator[]` enjoys the exact same flexibility.

A critical point regarding how this operator is invoked in C++23 is that C++ still **does not** allow invoking the operator using the class name alone (such as `MyClass[0]`). In C++ grammar, `MyClass[0]` is parsed as an array of type `MyClass` in declarations, which would create syntactic ambiguity. Consequently, calling `static operator[]` still requires an object expression of that type, though at compile time the compiler invokes the static overload directly without passing a `this` pointer.

```cpp
#include <iostream>
#include <cstddef>

struct BitMaskGenerator {
    // Static subscript operator with a single parameter (C++23)
    static constexpr std::size_t operator[](std::size_t bit_index) noexcept {
        return std::size_t{1} << bit_index;
    }

    // Static multidimensional subscript operator (C++23)
    static constexpr std::size_t operator[](std::size_t low, std::size_t high) noexcept {
        return ((std::size_t{1} << (high - low + 1)) - 1) << low;
    }
};

int main() {
    BitMaskGenerator mask_gen;

    // Invoked through an instance, but no 'this' pointer is passed
    constexpr auto single_bit = mask_gen[4];
    constexpr auto bit_range = mask_gen[2, 5];

    // Can also be invoked on a temporary prvalue
    constexpr auto temp_call = BitMaskGenerator{}[3];

    std::cout << "Single bit: " << single_bit << '\n';
    std::cout << "Bit range: " << bit_range << '\n';
    std::cout << "Temp call: " << temp_call << '\n';
}

```

As shown in the code above, the expression `mask_gen[4]` looks syntactically like a regular member call, but the compiler translates it into the equivalent of `BitMaskGenerator::operator[](4)`.

## Language Rules and Restrictions

To use `static operator[]` properly in C++23, several standard language rules must be observed:

* **Prohibition of qualifiers:** Because a `static` member function lacks a `this` pointer, trailing qualifiers such as `const`, `volatile`, `&` (lvalue ref-qualifier), or `&&` (rvalue ref-qualifier) cannot be applied to its declaration.
* **Prohibition of `virtual`:** `static operator[]` cannot be `virtual`, as virtual dispatch requires a virtual function table (`vtable`) and an object's `this` pointer.
* **Overload resolution rules:** A class may define both static and non-static overloads of `operator[]` simultaneously, provided their parameter lists differ so that no ambiguity arises during overload resolution. Defining both a `static` and a non-static overload with the exact same parameter signature makes the program ill-formed.
* **Evaluation of the object expression:** According to the C++ standard, if the expression on the left-hand side of `[]` has side effects, it is still evaluated according to normal language rules even when `operator[]` is defined as `static`, ensuring consistent and predictable program behavior.

```cpp
#include <iostream>

struct Tracer {
    static int operator[](int x) {
        return x * 2;
    }
};

Tracer getTracer() {
    std::cout << "getTracer() called\n";
    return Tracer{};
}

int main() {
    // getTracer() is still evaluated even though operator[] is static
    int val = getTracer()[10];
    std::cout << "Result: " << val << '\n';
}

```

## Performance Analysis and Assembly-Level (ABI) Optimization

One of the primary motivations behind `static operator[]` is eliminating ABI overhead in non-inlined functions, shared libraries, and precompiled binaries. Under standard calling conventions such as the System V AMD64 ABI or the Microsoft x64 Calling Convention, non-static member functions are required to receive the object's address (`this`) in the first argument register (typically `RDI` on Linux or `RCX` on Windows).

Comparing the following code demonstrates the difference between these two approaches at the machine-code generation level:

```cpp
#include <cstddef>

struct LegacyLookup {
    // Non-static: requires 'this' pointer in the first ABI register
    int operator[](std::size_t index) const noexcept;
};

struct ModernLookup {
    // Static: no 'this' pointer needed, first argument goes directly into the first register
    static int operator[](std::size_t index) noexcept;
};

int callLegacy(const LegacyLookup& obj, std::size_t idx) {
    return obj[idx];
}

int callModern(const ModernLookup& obj, std::size_t idx) {
    return obj[idx];
}

```

In `callLegacy()`, the compiler must move `idx` from the second register into the first register and populate the first register with the address of `obj`. In `callModern()`, however, because `operator[]` is defined as `static`, the address of `obj` does not need to be passed at all, allowing the compiler to emit a direct jump (`jmp`) instruction to `ModernLookup::operator[](unsigned long)` (tail-call optimization with zero register shuffling).

## Practical Use Cases in Modern C++

Using `static operator[]` leads to cleaner code, reduced overhead, and more expressive designs across several scenarios.

### Lookup Tables and Compile-Time Computations

In embedded systems or processing engines that require fast value mapping or precomputed tables stored in `constexpr` memory or ROM, using a stateless struct with `static operator[]` is ideal.

```cpp
#include <array>
#include <cstdint>
#include <iostream>

class Crc8Table {
private:
    static constexpr std::array<std::uint8_t, 256> generateTable() noexcept {
        std::array<std::uint8_t, 256> table{};
        for (std::size_t i = 0; i < 256; ++i) {
            std::uint8_t crc = static_cast<std::uint8_t>(i);
            for (int j = 0; j < 8; ++j) {
                if (crc & 0x80) {
                    crc = static_cast<std::uint8_t>((crc << 1) ^ 0x07);
                } else {
                    crc <<= 1;
                }
            }
            table[i] = crc;
        }
        return table;
    }

    static constexpr auto kTable = generateTable();

public:
    // Stateless access to compile-time generated lookup table
    static constexpr std::uint8_t operator[](std::uint8_t index) noexcept {
        return kTable[index];
    }
};

int main() {
    constexpr Crc8Table crc_lookup;
    constexpr std::uint8_t check = crc_lookup[0x42];
    std::cout << "CRC8 value: " << static_cast<int>(check) << '\n';
}

```

### Multidimensional Mappings in `std::mdspan`

The C++23 standard library introduced `std::mdspan` to represent non-owning multidimensional array views. In the `std::mdspan` architecture, mapping multidimensional indices to a linear memory offset is handled by layout mapping classes.

For standard stateless layouts or custom accessor policies, `static operator[]` can be used to perform multidimensional index calculations without `this` pointer overhead.

```cpp
#include <cstddef>
#include <iostream>

template <std::size_t Width>
struct FixedRowMajorLayout {
    // Multi-parameter static subscript operator for 2D coordinate mapping
    static constexpr std::size_t operator[](std::size_t row, std::size_t col) noexcept {
        return row * Width + col;
    }
};

int main() {
    FixedRowMajorLayout<10> layout;
    constexpr std::size_t linear_index = layout[3, 7];
    std::cout << "Linear index: " << linear_index << '\n';
}

```

### Proxy Objects and Policy Classes

In policy-based design, host classes inherit from or hold small, stateless policy classes as members (often combined with the C++20 `[[no_unique_address]]` attribute). Defining `static operator[]` on these policy classes guarantees that subscripting has no dependency on the subobject's memory address, enabling maximum compiler optimizations.

```cpp
#include <iostream>
#include <vector>

struct BoundsCheckedPolicy {
    template <typename Container>
    static decltype(auto) operator[](Container& c, std::size_t index) {
        return c.at(index);
    }
};

struct UncheckedPolicy {
    template <typename Container>
    static decltype(auto) operator[](Container& c, std::size_t index) noexcept {
        return c[index];
    }
};

template <typename T, typename AccessPolicy = UncheckedPolicy>
class SafeVector {
private:
    std::vector<T> data_;
    [[no_unique_address]] AccessPolicy policy_{};

public:
    SafeVector(std::initializer_list<T> init) : data_(init) {}

    decltype(auto) operator[](std::size_t index) {
        return policy_[data_, index];
    }
};

int main() {
    SafeVector<int, BoundsCheckedPolicy> vec{10, 20, 30};
    std::cout << "Element: " << vec[1] << '\n';
}

```

## Comparing `static operator[]` and `static operator()`

Both `static operator[]` and `static operator()` were introduced in C++23 with a shared goal: eliminating the need for a `this` pointer in stateless operators. Nevertheless, there are important differences in their usage and invocation mechanics:

* **Invocation and function pointers:** Like `static operator()`, `static operator[]` cannot be invoked directly on the type name, yet taking its address (`&MyType::operator[]`) yields a regular function pointer (`(*)(...)`) rather than a pointer-to-member function.
* **Relationship with lambda expressions:** In C++23, captureless lambda expressions declared with the `static` specifier automatically generate a `static operator()`. However, lambdas in C++ do not generate `operator[]`, so `static operator[]` applies exclusively to `class` and `struct` definitions.
* **Multi-parameter support:** Prior to C++23, `operator()` could already accept any number of arguments, whereas `operator[]` was strictly limited to a single argument. C++23 simultaneously lifted the single-argument restriction on `operator[]` and permitted the `static` keyword for it.

```cpp
#include <iostream>

struct Multiplier {
    static int operator[](int a, int b) noexcept {
        return a * b;
    }
};

int main() {
    // Taking the address of a static operator[] yields a regular function pointer
    int (*fn_ptr)(int, int) = &Multiplier::operator[];

    std::cout << "Via function pointer: " << fn_ptr(6, 7) << '\n';
}

```

## Common Pitfalls and Key Design Considerations

When using `static operator[]` in real-world projects, keeping the following points in mind helps prevent compilation errors and flawed designs:

### Attempting Direct Invocation via the Class Name

One of the most common mistakes made by developers new to this feature is attempting to write expressions such as `MyClass[0]`. As noted earlier, this syntax is invalid in C++ and triggers a syntax error.

```cpp
struct InvalidUsage {
    static int operator[](int i) { return i; }
};

void test() {
    // Compile-time error: expected unqualified-id or array declaration error
    // int x = InvalidUsage[0];

    // Correct usage: requires an instance or temporary object
    int y = InvalidUsage{}[0];
}

```

### Unnecessary Use in Stateful Classes

If `operator[]` needs to access any non-static data member of the class to perform its work, it cannot be declared `static`. Attempting to access non-static members inside the body of `static operator[]` results in a compilation error. This feature is designed exclusively for operations whose output depends solely on their input parameters and global or `static` data.

### Overload Resolution Ambiguity with Conversion Operators

If a class defines both `static operator[]` and a conversion operator to a pointer (such as `operator int*()`), calling `obj[0]` may introduce ambiguity. The compiler must choose between the class's `static operator[]` and the built-in subscript operator on the converted pointer; if the argument types match, this leads to an ambiguous overload error.

```cpp
struct AmbiguousExample {
    int data[10]{};

    operator int*() noexcept { return data; }

    // Ambiguous when called with std::ptrdiff_t / int on a non-const object
    static int operator[](int index) noexcept { return index; }
};

void checkAmbiguity() {
    AmbiguousExample obj;
    // Compile-time error: ambiguous overload for 'operator[]'
    // int val = obj[0];
}

```

## When to Use and When Not to Use

Deciding whether to use `static operator[]` should be based on your class architecture and project requirements:

* **When to use:**
* When a class or struct is completely stateless and acts as a mapper, lookup table, or index calculator.
* When designing policy classes and helper utilities in template metaprogramming where minimizing ABI overhead and eliminating the `this` pointer are desired.
* When you want to pass the address of `operator[]` as a regular function pointer to C interfaces or callbacks.


* **When not to use:**
* When the subscript logic needs to read or modify per-instance member data.
* When your codebase must remain compatible with standards earlier than C++23 (such as C++17 or C++20), as this feature has no direct equivalent in prior language versions and would break backward compatibility.
* In inheritance hierarchies where subscript behavior must vary dynamically at runtime based on the object's dynamic type (polymorphism).

---

## 🤝 Contribiutors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>