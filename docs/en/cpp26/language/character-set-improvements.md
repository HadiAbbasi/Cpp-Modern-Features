<div align="center">

[🇺🇸 English](./character-set-improvements.md) | [🇮🇷 فارسی](../../../fa/cpp26/language/character-set-improvements.md)

</div>


# Character Set Improvements in C++26

Yes, that's correct! Both **P2558R2** and **P1854R4** are related to changes introduced in the **C++26 standard**, not C++23. The previous response incorrectly attributed these changes to C++23.

Let's examine this topic from the perspective of C++26, with detailed explanations and practical examples.

##  P2558R2 – Add @, $, and \` to the Basic Character Set

In C++26, these three characters are added to the **Basic Source Character Set**.

- `@` – Commercial At
- `$` – Dollar Sign
- `` ` `` – Grave Accent (Backtick)

**Important:** This change does not mean that `$` and `@` become valid characters in variable names.

For example:

```cpp
int value = 10;     // OK

int $value = 10;    // Not standard C++
int @value = 10;    // Invalid
```

However, using these characters in string literals is allowed:

```cpp
const char* text = "Price: $100";
const char* email = "user@example.com";
const char* code = "Use `backticks`";
```

###  An Important Application: Raw String Literals

One important consequence of this change is that these characters can be used in delimiters of Raw String Literals.

```cpp
#include <iostream>

int main()
{
    auto text = R"@$`(Hello C++26)@$`";

    std::cout << text;
}
```

This code is valid in C++26.

In previous standards, these three characters were not included in the permitted character set for raw string literal delimiters.

###  Relationship with Universal Character Names

There is another subtle point:

```cpp
int \u0024value = 10;
```

This code is invalid because `\u0024` represents `$`, and `$` is a basic character rather than an additional Unicode character that can be introduced into an identifier using a UCN.

##  P1854R4 – Making Non-encodable String Literals Ill-formed

This paper introduces one of the important improvements related to character encoding in C++26.

### **What is the problem?**

Suppose the compiler uses an execution encoding that cannot represent a particular character.

For example:

```cpp
const char* text = "Hello Ω";
```

If `Ω` cannot be represented in the literal encoding applicable to this string literal, the program is ill-formed.

In other words, the compiler must diagnose the program as invalid.

### **Before and After C++26**

| Situation                                             | C++23                   | C++26      |
| ----------------------------------------------------- | ----------------------- | ---------- |
| Encodable character                                   | Valid                   | Valid      |
| Non-encodable character in an ordinary string literal | Conditionally-supported | Ill-formed |
| Non-encodable character in a wide string literal      | Conditionally-supported | Ill-formed |

This change makes compiler behavior more predictable.

##  Practical Example: Understanding Different Encodings**

Consider the following code:

```cpp
#include <iostream>

int main()
{
    const char* a = "Hello";
    const char8_t* b = u8"Hello";
    const char16_t* c = u"Hello";
    const char32_t* d = U"Hello";

    std::cout << a << '\n';
}
```

We have four different types of string literals:

| String Literal | Data Type          |
| -------------- | ------------------ |
| `"Hello"`      | `const char[]`     |
| `u8"Hello"`    | `const char8_t[]`  |
| `u"Hello"`     | `const char16_t[]` |
| `U"Hello"`     | `const char32_t[]` |

**Note:** The prefixes `u8`, `u`, and `U` specify the encoding associated with the literal. Therefore, we should not assume that all string literals use the same encoding.

### **Using Unicode**

```cpp
#include <iostream>

int main()
{
    const char8_t* text = u8"Hello Ω";

    return 0;
}
```

In this example, `Ω` can be represented in UTF-8.

However, remember that `char8_t*` cannot be directly used with `std::cout` in the same way as an ordinary `char*`.

## Impact on Character Literals and Multicharacter Literals

P1854R4 is not limited to string literals. Character literals and multicharacter literals are also affected.

For example:

```cpp
char c = 'A';       // OK
char d = 'é';       // Depends on Literal Encoding
```

In the second example, if the character cannot be represented as the required code unit in the literal encoding, the literal is ill-formed.

Another example:

```cpp
wchar_t a = L'🤦';
wchar_t b = L'ab';
```

In C++26, the restrictions related to wide character literals and multicharacter literals must also be considered.

A multicharacter literal should not be confused with a single visual character that consists of multiple Unicode code points.

##  Differences Between Three Important Concepts

To fully understand this topic, we must distinguish between three concepts.

### **Source Encoding**

The encoding used to represent characters in the source code file.

### **Literal Encoding**

The encoding used to convert characters in string and character literals into code units of the corresponding literal type.

### **Execution Encoding**

The encoding used for ordinary execution characters in the program's execution environment.

These three concepts are not necessarily identical.

##  Compiler Support

According to the C++26 compiler support information on cppreference:

| Compiler | P2558R2           | P1854R4           |
| -------- | ----------------- | ----------------- |
| GCC      | 15                | 14                |
| Clang    | Supported         | 14                |
| MSVC     | Version-dependent | Version-dependent |



## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>