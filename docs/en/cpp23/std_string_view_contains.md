<div align="center">

[🇺🇸 English](./std_string_view_contains.md) | [🇮🇷 فارسی](../../fa/cpp23/{std_string_view_contains.md)

</div>

---

# **Introduction to&#x20;**`std::string_view::contains`**&#x20;in C++23**

## **Introduction**

One of the useful features added to the Standard Library in C++23 is the `contains()` function in the `std::string_view` class.

This function checks whether a Character or Substring exists in a `std::string_view` and returns the result as a `bool`.

Before C++23, checking whether a Character or Substring existed typically involved using `find()` and comparing its result with `std::string_view::npos`.

For example:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const bool found = text.find("World") != std::string_view::npos;

    std::cout << std::boolalpha << found << '\n';
}
```

In C++23, the same operation can be expressed more simply and readably using `contains()`:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const bool found = text.contains("World");

    std::cout << std::boolalpha << found << '\n';
}
```

Output:

```
true
```

The primary purpose of this feature is to provide a simpler interface that expresses the intent of checking for the existence of a value directly, without requiring the programmer to inspect the return value of `find()`.

## **Introduction to the contains Function**

The `contains()` function was added to the `std::string_view` class in C++23.

Its general declarations are:

```
constexpr bool contains(charT ch) const noexcept;

constexpr bool contains(const charT* s) const;

constexpr bool contains(const basic_string_view& sv) const noexcept;
```

Here, `charT` represents the Character type used by `string_view`.

The function has three overloads:

| Overload                                | Purpose                                                        |
| --------------------------------------- | -------------------------------------------------------------- |
| `contains(charT ch)`                    | Checks whether a Character exists                              |
| `contains(const charT* s)`              | Checks whether a string exists using a null-terminated pointer |
| `contains(const basic_string_view& sv)` | Checks whether a Substring of type `string_view` exists        |

An important point is that `contains()` only indicates whether the requested value exists. It does not return its position.

### **Checking for a Character**

To check whether a specific Character exists in a string, we can pass that Character directly to the function.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    std::cout << std::boolalpha;

    std::cout << text.contains('H') << '\n';
    std::cout << text.contains('W') << '\n';
    std::cout << text.contains('X') << '\n';
}
```

Output:

```
true
true
false
```

This example checks whether three different Characters exist in the string.

### **Checking for a Substring**

To check whether a Substring exists, we can also pass a string or a `string_view` to the function.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    std::cout << std::boolalpha;

    std::cout << text.contains("Hello") << '\n';
    std::cout << text.contains("World") << '\n';
    std::cout << text.contains("world") << '\n';
}
```

Output:

```
true
true
false
```

Notice that the search is Case-Sensitive. Therefore, `World` and `world` are considered different values.

### **Using std::string_view as an Argument**

One of the overloads of `contains()` accepts a `std::string_view` argument.

This allows us to use compatible string types for searching without explicitly converting them.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Modern C++ Programming";
    std::string_view keyword = "C++";

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

Output:

```
true
```

## **Examining contains Behavior in Special Cases**

Understanding how this function behaves in certain special cases is important for using it correctly.

### **Searching for an Empty String**

If the Substring being searched for is empty, the result is always `true`.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello";

    std::cout << std::boolalpha;

    std::cout << text.contains("") << '\n';
    std::cout << text.contains(std::string_view{}) << '\n';
}
```

Output:

```
true
true
```

This behavior is consistent with the contract of `find()`.

Logically, an empty string exists at every position in a string, including in a string that is itself empty.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view empty;

    std::cout << std::boolalpha
              << empty.contains("") << '\n';
}
```

Output:

```
true
```

### **Searching for a String Longer Than the Original String**

If the length of the Substring being searched for is greater than the length of the original string, the result is `false`.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hi";

    std::cout << std::boolalpha
              << text.contains("Hello") << '\n';
}
```

Output:

```
false
```

### **Case Sensitivity**

By default, `contains()` performs a Case-Sensitive search.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello World";

    std::cout << std::boolalpha;

    std::cout << text.contains("Hello") << '\n';
    std::cout << text.contains("hello") << '\n';
    std::cout << text.contains("WORLD") << '\n';
}
```

Output:

```
true
false
false
```

If Case-Insensitive searching is required, we must use an appropriate normalization or case-folding technique before searching. This is particularly important when working with Unicode text.

## **Comparing contains and find**

One of the most important aspects of using `contains()` is understanding how it differs from `find()`.

Both functions are used for searching within strings, but they serve different purposes.

### **Difference in Return Values**

The `find()` function returns the position of the first match.

If the requested value is not found, it returns `std::string_view::npos`.

In contrast, `contains()` only indicates whether the requested value exists.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello, World!";

    const auto position = text.find("World");
    const bool found = text.contains("World");

    std::cout << position << '\n';
    std::cout << std::boolalpha << found << '\n';
}
```

Output:

```
7
true
```

### **When Should You Use contains?**

When you only need a Boolean answer, `contains()` is generally the more appropriate choice.

For example:

```
if (text.contains("error")) {
    // Handle the error
}
```

In this situation, there is no need to call `find()` and compare its result with `npos`.

### **When Should You Use find?**

If you need the position of the first match, you should use `find()`.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "C++ is powerful. C++ is efficient.";

    const auto position = text.find("C++");

    if (position != std::string_view::npos) {
        std::cout << "Found at position: " << position << '\n';
    }
}
```

Output:

```
Found at position: 0
```

Similarly, `find()` is more suitable when searching for all matching positions.

Therefore, choosing between these two functions depends on the requirements of the program, rather than one being a complete replacement for the other.

## **Performance and Time Complexity**

Conceptually, `contains()` is a search operation and uses the `find()` search mechanism to determine whether the requested value exists.

The worst-case time complexity of searching for a Substring can be expressed as:

\\[ O(N \times M) \\]

Where:

- \\(N\\): Length of the original string.
- \\(M\\): Length of the Substring being searched for.

For searching for a single Character, the worst-case time complexity is:

\\[ O(N) \\]

However, keep in mind that the C++ Standard does not require all Standard Library implementations to use exactly the same search algorithm. Therefore, implementation details may vary.

### **Is contains Faster Than find?**

No. We should not expect `contains()` to be inherently faster than `find()`.

In fact, both functions are designed to perform similar searches, and `contains()` provides a higher-level interface for situations where only the Boolean result matters.

For example, these two expressions are equivalent in terms of their search intent:

```
const bool a = text.contains("C++");

const bool b = text.find("C++") != std::string_view::npos;
```

Choosing `contains()` is primarily about readability and expressing the intent of the code more directly.

## **Practical Applications of contains**

### **Checking Whether a Word Exists in Text**

One simple application of this function is checking whether a word or phrase exists in a text.

```
#include <iostream>
#include <string_view>

bool containsKeyword(std::string_view text,
                     std::string_view keyword) {
    return text.contains(keyword);
}

int main() {
    constexpr std::string_view message =
        "The server encountered an error.";

    if (containsKeyword(message, "error")) {
        std::cout << "An error was detected.\n";
    }
}
```

### **Checking Whether a Character Is Allowed**

Suppose we want to check whether a Character belongs to a set of allowed Characters.

```
#include <iostream>
#include <string_view>

bool isAllowedCharacter(char ch) {
    constexpr std::string_view allowed = "abcdefghijklmnopqrstuvwxyz";

    return allowed.contains(ch);
}

int main() {
    std::cout << std::boolalpha;

    std::cout << isAllowedCharacter('a') << '\n';
    std::cout << isAllowedCharacter('Z') << '\n';
    std::cout << isAllowedCharacter('m') << '\n';
}
```

Output:

```
true
false
true
```

This approach is simple and readable for small, fixed sets of Characters.

However, if the set of Characters is large or membership checks are performed very frequently, we should also consider more appropriate data structures.

## **Comparing contains in string_view and Other String Types**

The `contains()` function is not exclusive to `std::string_view`.

In C++23, this function was also added to the `std::basic_string` class.

Therefore, we can use it with `std::string` as well.

```
#include <iostream>
#include <string>

int main() {
    std::string text = "Hello, World!";

    std::cout << std::boolalpha
              << text.contains("World") << '\n';
}
```

Output:

```
true
```

Additionally, `contains()` is available in classes such as `std::set` and `std::unordered_set`, but these functions differ from `std::string_view::contains()` in both purpose and implementation.

For example, in a Container such as `std::set`, `contains()` checks whether an Element exists, whereas in `std::string_view`, it checks whether a Character or Substring exists.

Therefore, having the same function name does not mean that the search mechanisms are identical.

## **Important Considerations About Data Lifetime**

One of the most important characteristics of `std::string_view` is that it does not own the memory it references.

Instead, this class simply provides a View over existing memory.

The `contains()` function does not change this behavior and does not need to create a copy of the original string to perform a search.

For example:

```
#include <iostream>
#include <string>
#include <string_view>

int main() {
    std::string original = "Modern C++";

    std::string_view view = original;

    std::cout << std::boolalpha
              << view.contains("C++") << '\n';
}
```

Output:

```
true
```

In this example, `view` simply references the data owned by `original`.

Therefore, using `view` remains valid as long as the original data remains alive and accessible.

### **The Risk of Using Invalid Data**

We must be careful not to let a `string_view` reference memory whose lifetime has ended.

For example, the following code is incorrect:

```
#include <string>
#include <string_view>

std::string_view getText() {
    std::string text = "Hello World";

    return text;
}

int main() {
    auto view = getText();

    const bool found = view.contains("World");
}
```

In this example, after `getText()` returns, the local variable `text` is destroyed.

As a result, `view` refers to memory that is no longer valid.

Using such a View results in Undefined Behavior.

The important point is that adding `contains()` does not change any of the lifetime rules associated with `std::string_view`.

## **Important Considerations About Null-Terminated Strings**

One of the overloads of `contains()` accepts a `const charT*`.

This overload expects a pointer to a valid null-terminated string.

For example:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "Hello World";

    const char* keyword = "World";

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

Output:

```
true
```

However, keep in mind that this overload determines the string's length by looking for its null terminator.

Therefore, if the pointer refers to data that is not null-terminated, using this overload can result in Undefined Behavior.

When the data length is already known and the data is not null-terminated, it is better to use a `std::string_view` with an explicitly specified length.

```
#include <iostream>
#include <string_view>

int main() {
    const char buffer[] = {'H', 'e', 'l', 'l', 'o'};

    std::string_view text(buffer, sizeof(buffer));

    std::string_view keyword(buffer + 1, 3);

    std::cout << std::boolalpha
              << text.contains(keyword) << '\n';
}
```

Output:

```
true
```

In this example, the array does not contain a null terminator. However, because the length of each View is explicitly specified, the search is valid.

## **Important Considerations About Unicode**

From the perspective of the C++ Standard, `std::string_view::contains()` performs a search for a Character or Substring based on Code Units.

This function is not Unicode-Aware.

For example, when using `std::string_view`, the Character type is typically `char`, and searching is performed over the Bytes stored in the string.

In UTF-8, a single Unicode Character may consist of multiple Bytes.

Therefore, we must distinguish between the following concepts:

- Byte: An 8-bit unit.
- Code Unit: The unit used by an Encoding to represent data.
- Unicode Code Point: A value in the Unicode code space.
- Grapheme Cluster: A textual unit that users typically perceive as a single Character.

As a result, searching for a Substring in UTF-8 using `std::string_view::contains()` may succeed at the Byte level, but the function does not guarantee that the match starts and ends at Unicode Character boundaries.

Additionally, this function does not perform normalization or case folding.

If an application works with multilingual text, case-insensitive searching, or Unicode-based text operations, specialized Unicode libraries and algorithms should be used.

## **Limitations and Common Mistakes**

### **Incorrectly Assuming That the String Is Modified**

The `contains()` function is read-only and does not modify the original string.

```
std::string_view text = "Hello World";

const bool found = text.contains("World");
```

In this example, the original string remains unchanged.

### **Confusing contains with starts_with and ends_with**

If the goal is to check the beginning of a string, `starts_with()` is more appropriate.

If the goal is to check the end of a string, `ends_with()` is a better choice.

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view filename = "document.pdf";

    std::cout << std::boolalpha;

    std::cout << filename.contains(".") << '\n';
    std::cout << filename.starts_with("document") << '\n';
    std::cout << filename.ends_with(".pdf") << '\n';
}
```

Output:

```
true
true
true
```

All three functions have been available since C++20.

### **Incorrectly Assuming That contains Checks for a Complete Word**

The `contains()` function only checks whether a Substring exists. It does not consider Word Boundaries.

For example:

```
#include <iostream>
#include <string_view>

int main() {
    std::string_view text = "programming";

    std::cout << std::boolalpha
              << text.contains("gram") << '\n';
}
```

Output:

```
true
```

If the goal is to find an independent word, we must implement Word Boundary detection separately.

### **Confusing Substring Existence with Occurrence Count**

The `contains()` function only determines whether at least one match exists.

It does not indicate how many times a Substring occurs.

To count the number of matches, we must use `find()` or an appropriate search algorithm.

## **Compiler and Standard Compatibility**

The `std::string_view::contains()` function was added to the Standard Library in C++23.

Therefore, both the compiler and the Standard Library implementation must support this feature.

For example, with GCC, we can specify the required standard using the following option:

```
g++ -std=c++23 main.cpp -o main
```

With Clang:

```
clang++ -std=c++23 main.cpp -o main
```

Keep in mind that specifying `-std=c++23` alone does not guarantee that every C++23 feature has been implemented in the installed compiler and Standard Library versions.

Actual support depends on the compiler and Standard Library versions.

For more precise information, consult the compiler documentation and C++23 implementation status tables.

## **Summary**

The `std::string_view::contains()` function is a small but useful addition to the Standard Library in C++23.

Its purpose is to simplify checking whether a Character or Substring exists in a `std::string_view`.

The most important points about this feature are:

- The `contains()` function has been available since C++23.
- It provides three overloads for Characters, null-terminated strings, and `string_view`.
- Its return type is `bool`.
- It always returns `true` when searching for an empty string.
- The search is Case-Sensitive.
- Its search intent is equivalent to checking the result of `find()` against `npos`.
- Unlike `find()`, it does not return the position of a match.
- It does not allocate memory for the string and does not change the Non-Owning nature of `string_view`.
- Specialized solutions are required for Unicode-aware searching, Word Boundary detection, and Case-Insensitive searching.

Ultimately, when we only need to determine whether a Character or Substring exists in a text, using `contains()` makes the intent of the code clearer and improves readability.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>