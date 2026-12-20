<div align="center">

[🇺🇸 English](./std_ranges_ostream_view.md) | [🇮🇷 فارسی](../../fa/cpp23/std_ranges_ostream_view.md)

</div>

---

# **Introduction to std::ranges::ostream_view in C++23**

`std::ranges::ostream_view` is a small but useful feature of the C++23 standard library that provides a way to display the elements of a `range` directly in an output stream based on `std::ostream`.

This feature is particularly useful when working with `std::ranges`, range-based algorithms, and pipelines built using `std::views`, because it allows the output of a Range to be printed directly to a Stream without writing manual loops or converting it into a new Container.

The primary goal of this feature is to provide a bridge between the world of Ranges and the traditional Stream Output mechanism in C++.

## **An Important Note About Its Standardization Status**

Before examining the details, it is important to clarify a standardization issue: despite the name used in the title, **there is no type named `std::ranges::ostream_view` in the official C++23 standard.**

Furthermore, this version of the standard does not define a class named `std::ranges::basic_ostream_view` or a corresponding Range Adaptor. The list of standard components in `<ranges>` does not include such a feature either.

Therefore, this name should not be confused with an official standard feature available across C++23-compatible compilers.

Nevertheless, the problem this name refers to is entirely real and important: how can a Range be printed directly using `std::cout` or other Streams?

To answer this question, we first need to understand the limitations of standard Ranges and then examine the available standard and practical solutions.

## **Understanding the Problem of Printing Ranges in C++**

In versions before C++23, the standard library did not provide direct output support for many Containers and Ranges through `std::cout`.

For example, the following code is not valid:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << numbers << '\n';
}
```

The reason is that `operator<<` is not defined for `std::vector` by default.

However, this does not mean that Streams cannot print the elements of a Container. Instead, we need to send the elements to the Stream individually.

### **The Traditional Loop-Based Approach**

One of the simplest solutions is to use a loop:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    for (const auto& number : numbers) {
        std::cout << number << ' ';
    }

    std::cout << '\n';
}
```

Output:

```
10 20 30 40
```

This approach is simple and easy to understand. However, when working with complex Range pipelines, writing separate loops to display their results may not be particularly desirable.

## **Using Standard Facilities to Print Ranges**

C++20 and C++23 provide several standard tools that can help solve this problem. The most important ones include:

- `std::ranges::copy`
- `std::ostream_iterator`
- `std::ostream_joiner`
- `std::format`
- `std::print`

Each of these tools has different characteristics and use cases.

### **Using std::ranges::copy and std::ostream_iterator**

One suitable approach is to combine the `std::ranges::copy` algorithm with the `std::ostream_iterator` output iterator.

This approach has been available since C++20.

```
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::ranges::copy(
        numbers,
        std::ostream_iterator<int>(std::cout, " ")
    );

    std::cout << '\n';
}
```

Output:

```
10 20 30 40
```

In this example:

- `std::ranges::copy` copies the elements of the Range to the destination iterator.
- `std::ostream_iterator` is an Output Iterator that writes each received value to the Stream.
- The second argument of `std::ostream_iterator` specifies the string written after each element.

An important point is that `std::ostream_iterator` is not itself a Range; it is an Output Iterator.

Consequently, it can be used as the destination of standard algorithms.

### **Using std::ostream_joiner**

The `std::ostream_joiner` class has been available since C++17 and is designed to write the elements of a Range using a specified Delimiter.

Compared with `std::ostream_iterator`, this utility has one practical difference: it writes the separator only between elements, not after the last element.

```
#include <algorithm>
#include <iostream>
#include <iterator>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::ranges::copy(
        numbers,
        std::ostream_joiner(std::cout, ", ")
    );

    std::cout << '\n';
}
```

Output:

```
10, 20, 30, 40
```

This approach is particularly suitable for producing more readable output, especially when printing lists and comma-separated values.

Another point is that, unlike `std::ostream_iterator`, `std::ostream_joiner` does not require specifying the element type as a Template Argument. The required type is deduced from the value passed to it.

## **Range Formatting in C++23**

One of the important features of C++23 that is directly related to printing Ranges is the support for Range Formatting in the `<format>` library.

This feature was added to the standard as a result of the standardization proposal P2286R8, titled *Formatting of Ranges*.

The goal of this feature is to convert Ranges into standardized, readable textual representations using `std::format` and other tools based on the Formatting Library.

### **Introducing std::formatter for Ranges**

In C++23, the standard library provides Formatting support for many Range types.

For example:

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{}", numbers) << '\n';
}
```

Output:

```
[10, 20, 30, 40]
```

In this example, unlike the previous approaches, there is no need to write a loop or use an Output Iterator.

The standard library uses the `std::formatter` specialization to convert the Range elements into an appropriate textual representation.

However, Range Formatting support is subject to several requirements:

- The type must be a valid `input_range`.
- Its `std::format_kind` value must not be `std::range_format::disabled`.
- The Range's element type must be formattable using the specified Character Type.

These restrictions are defined in the standard specification of `std::formatter` for Ranges.

### **Introducing std::range_formatter**

Alongside direct `std::formatter` support for Ranges, the `std::range_formatter` class was also introduced in C++23.

This class serves as a helper utility for implementing custom Formatters for Range types.

For example, when defining a custom type whose representation should be controlled as a collection of elements, we can use this class.

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{:n}", numbers) << '\n';
}
```

Output:

```
10, 20, 30, 40
```

In this example, the `n` specifier causes the opening and closing brackets of the Range to be omitted.

### **Formatting Range Elements**

Another useful capability of Range Formatting is the ability to specify how individual elements are formatted.

For example:

```
#include <format>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::cout << std::format("{::X}", numbers) << '\n';
}
```

Output:

```
[A, 14, 1E, 28]
```

In this example, the `X` format specifier is applied to each individual element, displaying the numbers in hexadecimal notation.

This capability is useful when we want to control not only the overall representation of a Range but also the formatting of its individual elements.

### **Formatting Different Range Types**

Range Formatting is not limited to `std::vector`.

Many standard Ranges, including Sequence, Set, and Map types, can also use this capability.

For example:

```
#include <format>
#include <iostream>
#include <map>
#include <set>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};

    std::set<int> values{10, 20, 30};

    std::map<int, int> scores{
        {1, 100},
        {2, 200},
        {3, 300}
    };

    std::cout << std::format("{}", numbers) << '\n';
    std::cout << std::format("{}", values) << '\n';
    std::cout << std::format("{:m}", scores) << '\n';
}
```

Expected output:

```
[1, 2, 3]
[10, 20, 30]
{1: 100, 2: 200, 3: 300}
```

In this example, the `m` format specifier is used to display the Map as a collection of Key-Value pairs.

Support for different Range types and their associated format specifiers is defined in the P2286R8 proposal and the `std::formatter` specification.

## **Using std::print in C++23**

Another feature introduced in C++23 is the `std::print` function, which provides a way to print formatted values directly to an output stream.

This function is defined in the `<print>` header.

By combining `std::print` with Range Formatting, we can display Ranges directly without requiring `std::cout`.

```
#include <print>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::print("{}\n", numbers);
}
```

Output:

```
[10, 20, 30, 40]
```

We can also use different Range Formatting specifiers:

```
#include <print>
#include <vector>

int main() {
    std::vector<int> numbers{10, 20, 30, 40};

    std::print("Default: {}\n", numbers);

    std::print("Without brackets: {:n}\n", numbers);

    std::print("Hexadecimal: {::X}\n", numbers);
}
```

Output:

```
Default: [10, 20, 30, 40]
Without brackets: 10, 20, 30, 40
Hexadecimal: [A, 14, 1E, 28]
```

This approach is a suitable choice for applications that use modern Formatting facilities introduced in C++23.

## **Comparing Different Approaches**

Several approaches are available for displaying Ranges, and the appropriate choice depends on the output requirements and the needs of the application.

| Approach                | Standard Version                      | Use Case                                  |
| ----------------------- | ------------------------------------- | ----------------------------------------- |
| `for` loop              | C++11 and earlier                     | Full control over output formatting       |
| `std::ostream_iterator` | C++98                                 | Writing elements to a Stream              |
| `std::ostream_joiner`   | C++17                                 | Printing elements with a Delimiter        |
| `std::ranges::copy`     | C++20                                 | Combining Ranges with an Output Iterator  |
| `std::format`           | C++20, with Range Formatting in C++23 | Formatting Ranges                         |
| `std::range_formatter`  | C++23                                 | Implementing custom Formatters for Ranges |
| `std::print`            | C++23                                 | Directly printing formatted values        |

## **Important Considerations and Limitations**

### **Range Formatting vs. Stream Insertion**

An important point is that Range Formatting support does not automatically define `operator<<` for all Ranges.

For example, the following code is still not valid according to the C++23 standard:

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> numbers{1, 2, 3};

    std::cout << numbers << '\n';
}
```

The reason is that `std::formatter` and `operator<<` are two different mechanisms.

- `std::formatter` is used to convert values into textual representations through the Formatting Library.
- `operator<<` is used to send values to output Streams.

Therefore, the addition of Range Formatting support in C++23 does not automatically resolve the traditional Stream Insertion limitation.

### **Formatting Limitations for Certain Views**

Although C++23 provides extensive Range Formatting support, we should not assume that all Views can be formatted without any restrictions.

For example, some Views, such as `std::views::filter`, may not be iterable in a `const` context.

On the other hand, the standard Range Formatter must satisfy the requirements related to Formatting and Range traversal.

Consequently, a Range may work correctly in a regular loop but still not be directly usable with `std::format`.

### **Compiler and Standard Library Support**

Another important consideration is the distinction between language support and standard library support.

Even if a Compiler supports C++23 mode, it does not necessarily implement every feature of the standard library in that version.

In particular, Range Formatting support may vary across different implementations.

To check whether this feature is supported, we can use the Feature-Test Macro associated with Range Formatting:

```
#include <format>
#include <iostream>

int main() {
#ifdef __cpp_lib_format_ranges
    std::cout << "Range formatting is supported.\n";
#else
    std::cout << "Range formatting is not supported.\n";
#endif
}
```

The `__cpp_lib_format_ranges` macro is available for checking whether the standard library supports Range Formatting.

## **Summary**

The feature discussed here, `std::ranges::ostream_view`, does not exist in the official C++23 standard and should not be mistaken for a standard API.

Nevertheless, C++23 provides important facilities for solving the problem of displaying Ranges.

The most important ones include:

- Using `std::ranges::copy` together with `std::ostream_iterator` to send elements directly to a Stream.
- Using `std::ostream_joiner` to display elements with a specified separator.
- Using `std::format` and Range Formatting to convert Ranges into standardized textual representations.
- Using `std::range_formatter` to implement custom Formatters.
- Using `std::print` to directly print formattable Ranges.

Ultimately, if the goal is simply to print the elements of a Range to `std::cout`, combining `std::ranges::copy` with `std::ostream_joiner` is a simple and standard solution.

However, if more advanced Formatting, control over element representations, and modern output capabilities are required, the Range Formatting facilities introduced in C++23 are a more suitable choice.

**Technical References**

- [C++ Standard Draft – Ranges Library](https://timsong-cpp.github.io/cppwp/std23/ranges?utm_source=chatgpt.com)
- [P2286R8 – Formatting of Ranges](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2286r8.html?utm_source=chatgpt.com)
- [std::formatter for Ranges – cppreference](https://en.cppreference.com/w/cpp/utility/format/ranges_formatter?utm_source=chatgpt.com)
- [std::range_formatter – cppreference](https://en.cppreference.com/w/cpp/utility/format/range_formatter?utm_source=chatgpt.com)
- [Formatting Library – cppreference](https://en.cppreference.com/w/cpp/utility/format?utm_source=chatgpt.com)

Replace the misleading title and openingRemove unsupported source placeholders

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>