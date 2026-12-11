<div align="center">

[🇺🇸 English](./std_string_contains.md) | [🇮🇷 فارسی](../../fa/cpp23/std_string_contains.md)

</div>

---

# **Introduction to std::string::contains in C++23**

## **Introduction**

One of the most common string operations is checking whether a character or substring exists within a string.

For example, suppose we have a string containing a filename and want to determine whether it contains the `.cpp` extension.

Before C++23, this check was typically performed using the `std::string::find()` function:

```
#include <iostream>
#include <string>

int main() {
    std::string filename = "main.cpp";

    if (filename.find(".cpp") != std::string::npos) {
        std::cout << "C++ source file\n";
    }
}
```

In this approach, `find()` returns the position of the first occurrence of the specified substring. If the substring is not found, it returns `std::string::npos`.

Therefore, checking whether a substring exists requires comparing the function's result against `std::string::npos`.

Although this approach is perfectly valid, it is somewhat indirect when all we need is a Boolean result.

C++23 simplifies this operation by introducing the `std::string::contains()` function.

## **Introducing std::string::contains**

The `contains()` function was added to the `std::basic_string` class in C++23.

Its purpose is to check whether a character, substring, or sequence of characters exists within a string.

The most important characteristic of this function is that, unlike `find()`, it does not return the position of the matching element. Instead, it directly returns a `bool` value.

### **Function Signatures and Overloads**

The `contains()` function provides three overloads:

```
constexpr bool contains(const basic_string& str) const noexcept;

constexpr bool contains(const CharT* s) const;

constexpr bool contains(CharT ch) const noexcept;
```

The parameters are:

| Parameter | Description                                 |
| --------- | ------------------------------------------- |
| `str`     | A string object of type `std::basic_string` |
| `s`       | A pointer to a null-terminated string       |
| `ch`      | A character of type `CharT`                 |

Return value:

- Returns `true` if the specified value exists in the string.
- Returns `false` if the specified value does not exist.

An important point is that this function is not exclusive to `std::string`. It is part of the templated `std::basic_string` class. Consequently, other string types, such as `std::wstring`, `std::u8string`, `std::u16string`, and `std::u32string`, also provide this functionality.

## **How to Use contains**

### **Checking for a Character**

To check whether a specific character exists in a string, simply pass that character to the function:

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello World";

    if (text.contains('W')) {
        std::cout << "Character exists\n";
    } else {
        std::cout << "Character does not exist\n";
    }
}
```

In this example, since the character `W` exists in the string, the result is `true`.

### **Checking for a Substring**

To check whether a substring exists, we can pass another string to the function:

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Modern C++ Programming";

    if (text.contains("C++")) {
        std::cout << "Substring found\n";
    }
}
```

In this example, the function checks whether the sequence `C++` appears contiguously and in the same character order within the original string.

### **Using std::string as an Argument**

The function can also accept another `std::string` object as its argument:

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Modern C++ Programming";
    std::string keyword = "Programming";

    if (text.contains(keyword)) {
        std::cout << "Keyword found\n";
    }
}
```

In this example, the first overload is called.

### **Checking for a C-String**

Another overload allows us to pass a C-string:

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello World";

    const char* keyword = "World";

    if (text.contains(keyword)) {
        std::cout << "Keyword found\n";
    }
}
```

In this case, the input string must be a valid null-terminated string.

## **Examining Behavior in Special Cases**

### **Behavior with Empty Strings**

One important detail when using `contains()` is its behavior when the search string is empty.

If the search string is empty, the result is always `true`, even when the original string is also empty.

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello";

    std::cout << std::boolalpha;

    std::cout << text.contains("") << '\n';

    std::string empty;

    std::cout << empty.contains("") << '\n';
}
```

Output:

```
true
true
```

This behavior is consistent with the definition of substring searching: an empty string can be considered to occur at any position in another string, including its beginning.

However, this concept does not apply to the character overload, which always searches for a specific character.

### **Case Sensitivity**

By default, `contains()` is case-sensitive.

This means uppercase and lowercase letters are treated as different characters:

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello World";

    std::cout << std::boolalpha;

    std::cout << text.contains("Hello") << '\n';
    std::cout << text.contains("hello") << '\n';
}
```

Output:

```
true
false
```

Therefore, if case-insensitive searching is required, an appropriate normalization or case-conversion technique must be applied before searching.

### **Checking for a Null Character**

A `std::string` can contain the null character, represented by `'\0'`.

This character is different from the null terminator used to mark the end of a C-string because `std::string` manages its length independently of null termination.

```
#include <iostream>
#include <string>

int main() {
    std::string text("Hello\0World", 11);

    std::cout << std::boolalpha;

    std::cout << text.contains('\0') << '\n';
    std::cout << text.contains("World") << '\n';
}
```

Output:

```
true
true
```

In this example, the string contains 11 characters, and the null character is treated as part of its content.

An important detail is that if the same data is passed to the function as a C-string without explicitly specifying its length, searching stops at the first null character.

For example:

```
#include <iostream>
#include <string>

int main() {
    const char data[] = "Hello\0World";

    std::string text(data, sizeof(data) - 1);

    std::cout << std::boolalpha;

    std::cout << text.contains("World") << '\n';
    std::cout << text.contains(data) << '\n';
}
```

Output:

```
true
false
```

The reason is that the `const char*` overload determines the input string's length using its null terminator. Consequently, it searches only the `"Hello"` portion.

## **Difference Between contains and find**

Both `contains()` and `find()` are used to search within strings, but they serve different purposes.

The `find()` function provides more information because it returns the position of the first occurrence of the specified value.

In contrast, `contains()` only indicates whether the specified value exists.

| Feature                                 | `contains()` | `find()`    |
| --------------------------------------- | ------------ | ----------- |
| Return type                             | `bool`       | `size_type` |
| Checks whether an element exists        | Yes          | Yes         |
| Returns the position                    | No           | Yes         |
| Supports character searching            | Yes          | Yes         |
| Supports substring searching            | Yes          | Yes         |
| Allows specifying the starting position | No           | Yes         |
| Available since                         | C++23        | C++98       |

### **When to Use contains**

When we only need to know whether a character or substring exists, `contains()` is the more readable choice.

```
if (text.contains("error")) {
    // Handle error
}
```

This code directly expresses the programmer's intention.

### **When to Use find**

When we need the position of the matching element, we should use `find()`.

```
std::size_t position = text.find("error");

if (position != std::string::npos) {
    std::cout << "Found at: " << position << '\n';
}
```

Additionally, if we want to start searching from a specific position, `find()` is an appropriate choice.

```
std::size_t position = text.find("error", 10);
```

The `contains()` function does not provide a parameter for specifying the starting position.

## **Time Complexity and Performance**

The `contains()` function is semantically equivalent to checking whether a search performed by `find()` succeeds.

Conceptually, it can be represented as follows:

```
constexpr bool contains(const std::string& str) const noexcept {
    return find(str) != std::string::npos;
}
```

This code is intended only to illustrate the concept and does not represent the actual standard library implementation.

### **Time Complexity**

The time complexity of substring searching depends on the algorithm used by the standard library implementation.

For an original string of length \\(N\\) and a search string of length \\(M\\), a simple implementation may have the following worst-case time complexity:

\\[ O(N \times M) \\]

However, C++ does not mandate a specific internal algorithm for implementing this operation.

Therefore, we should not assume that all compilers and standard library implementations use exactly the same algorithm.

### **Is contains Faster Than find?**

No, there is no guarantee that `contains()` is faster than `find()`.

Since `contains()` only needs the result of the search, its implementation can directly produce a Boolean value.

However, this does not guarantee a performance improvement.

In practice, the choice between these two functions should depend on the requirements of the program:

- If we only need to know whether a value exists, `contains()` is more readable.
- If we need the position of the matching value, `find()` is more appropriate.

## **Limitations and Important Considerations**

### **No Built-in Case-Insensitive Searching**

The `contains()` function does not directly support case-insensitive searching.

To achieve this, we must use other techniques, such as normalization or custom algorithms.

### **No Regular Expression Support**

This function is designed to search for a specific character or substring.

Therefore, it cannot be used to check complex patterns such as regular expressions.

For example, if we need to determine whether a string matches a particular pattern, we must use other facilities, such as `std::regex`.

### **No Position-Based Searching**

The `contains()` function does not allow us to specify the starting position of a search.

If this functionality is required, we should use `find()` instead.

### **The Difference Between Bytes and Characters in UTF-8**

One important consideration when working with `std::string` is the distinction between bytes and characters.

In UTF-8 strings, a single character may be represented by one to four bytes.

The `contains()` function searches through a sequence of `char` values and has no awareness of Unicode characters or grapheme clusters.

Therefore, this function is suitable for searching for an exact sequence of bytes, but it is not sufficient for advanced text operations such as Unicode-aware searching or case-insensitive Unicode comparison.

## **Compiler and Standard Compatibility**

The `contains()` function was added to `std::basic_string` in C++23.

Therefore, using it requires both the compiler and the standard library implementation to support this feature.

For example, when compiling with GCC, we can use the following option:

```
g++ -std=c++23 main.cpp -o main
```

However, selecting the C++23 language standard does not necessarily guarantee that the installed compiler and standard library versions implement every feature introduced by that standard.

If you encounter an error indicating that `contains()` is not recognized, you should check whether your compiler and standard library versions support this feature.

## **Summary**

The `std::string::contains()` function is a small but useful addition to the C++23 Standard Library.

Its primary purpose is to simplify checking whether a character or substring exists within a string.

The most important points about this feature are:

- It can check for a character using the `CharT` overload.
- It can check for a substring using the `std::basic_string` overload.
- It supports C-strings through the `const CharT*` overload.
- It directly returns a `bool` instead of the position of the matching element.
- Searching for an empty string always returns `true`.
- It does not directly support case-insensitive searching or regular expressions.
- It does not guarantee better performance than `find()`.

Ultimately, if your goal is simply to check whether a value exists in a string, `contains()` is a simpler and more readable choice. However, if you need the position of a matching element or greater control over the search operation, `find()` remains the more appropriate tool.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>