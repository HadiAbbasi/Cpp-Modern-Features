<div align="center">

[🇺🇸 English](./unevaluated-strings.md) | [🇮🇷 فارسی](../../../fa/cpp26/language/unevaluated-strings.md)

</div>

# Unevaluated Strings in C++26

**Unevaluated Strings** are an important C++26 language feature introduced through the WG21 proposal **P2361R6 – Unevaluated Strings**.

This proposal clarifies how string literals are handled in certain language contexts where their contents are not evaluated as ordinary string-literal expressions.

The main idea is that some strings in C++ are used to provide information to the compiler rather than to create string objects or produce runtime string values.

Let's study this feature step by step.

##  What Is an Unevaluated String?

An unevaluated string is a string literal that appears in a language context where its contents are not interpreted as an ordinary evaluated string-literal expression.

Compare these two examples.

**Ordinary evaluated string literal:**

```cpp
#include <iostream>

int main()
{
    const char* message = "Hello C++26";

    std::cout << message;
}
```

Here, `"Hello C++26"` is an ordinary string literal. It has a type, represents a string of characters, and can be used to initialize an object.

**Unevaluated string:**

```cpp
[[deprecated("Use the new_function instead")]]
void old_function()
{
}
```

Here, the string literal is used as an attribute argument. It provides a diagnostic message rather than creating a runtime string object.

The compiler uses this information when issuing a deprecation diagnostic.

**Important:** Unevaluated does not mean that the compiler completely ignores the string. It still has to parse and validate it according to the relevant language rules.

##  Why Were Unevaluated Strings Introduced?

Before P2361R6, different language contexts had different rules for string literals.

Some contexts accepted string literals with encoding prefixes or concatenation, while others had restrictions that were not always clearly specified.

This created inconsistencies between language features and compiler implementations.

P2361R6 introduces a clearer and more consistent model for unevaluated strings.

The proposal is particularly concerned with:

- Character encoding.
- Escape sequences.
- String literal concatenation.
- Preprocessing behavior.
- Substitution of universal character names.
- Grammar and diagnostic requirements.

## `Unevaluated Strings in C++26

**Unevaluated Strings** are an important language feature introduced in C++26 through the WG21 proposal:

**P2361R6 – Unevaluated Strings**

The proposal clarifies how string literals are handled in contexts where they are not evaluated as ordinary string-literal expressions.

The central idea is that some strings in C++ are used by the compiler at compile time rather than being used to create runtime string objects.

Official proposal: [P2361R6 – Unevaluated Strings](https://wg21.org/mailing/2023-02/p2361r6/?utm_source=chatgpt.com).

##  Meaning and Contexts

###  What Makes a String Unevaluated?

An unevaluated string is a string literal that appears in a language context where it is not interpreted as an ordinary evaluated string-literal expression.

Compare the following examples.

**Ordinary evaluated string literal:**

```cpp
#include <iostream>

int main()
{
    const char* message = "Hello C++26";

    std::cout << message;
}
```

Here, `"Hello C++26"` is an ordinary string literal.

It has a type, represents a sequence of characters, and can be used to initialize an object.

**Unevaluated string:**

```cpp
[[deprecated("Use the new_function instead")]]
void old_function()
{
}
```

Here, the string literal is used as an attribute argument.

It provides a diagnostic message to the compiler rather than creating a runtime string object.

The compiler can use this message when reporting that `old_function()` is deprecated.

**Important:** Unevaluated does not mean that the compiler completely ignores the string. The string must still satisfy the syntax and restrictions specified by the language.

###  Why Were Unevaluated Strings Introduced?

Before P2361R6, different language contexts had different rules for string literals.

Some contexts accepted encoding prefixes or concatenated strings, while others imposed restrictions that were not always clearly specified.

This created inconsistencies between language features and compiler implementations.

P2361R6 introduces a clearer and more consistent model.

The proposal addresses:

- Character encoding.
- Escape sequences.
- String literal concatenation.
- Preprocessing behavior.
- Universal Character Names (UCNs).
- Grammar and diagnostic requirements.

##  Contexts That Use Unevaluated Strings

P2361R6 identifies several contexts where string literals are not evaluated as ordinary string expressions.

These include:

| Context                | Example                          |
| ---------------------- | -------------------------------- |
| `static_assert`        | `static_assert(false, "Error");` |
| `[[deprecated]]`       | `[[deprecated("Old API")]]`      |
| `[[nodiscard]]`        | `[[nodiscard("Check result")]]`  |
| `extern` linkage       | `extern "C" { }`                 |
| `_Pragma`              | `_Pragma("GCC diagnostic push")` |
| `#line` directive      | `#line 100 "generated.cpp"`      |
| Assembly statements    | `asm("nop");`                    |
| Literal operator names | `operator "" _km`                |

These strings are used for compile-time information, compiler instructions, or implementation-specific purposes.

They are not ordinary runtime string expressions.

###  static_assert

```cpp
static_assert(sizeof(int) >= 4,
              "int must be at least 4 bytes");
```

If the condition is false, the compiler issues a diagnostic using the supplied message.

The message is an unevaluated string.

###  deprecated Attribute

```cpp
[[deprecated("Use new_function instead")]]
void old_function()
{
}

int main()
{
    old_function();
}
```

The compiler may display the deprecation message when `old_function()` is used.

###  nodiscard Attribute

```cpp
[[nodiscard("The return value must be checked")]]
int calculate()
{
    return 42;
}

int main()
{
    calculate();
}
```

The compiler can issue a warning if the return value is ignored.

###  extern Linkage Specification

```cpp
extern "C"
{
    void my_function();
}
```

The string `"C"` specifies the language linkage.

This is another context identified by the proposal.

###  Preprocessor Directives

Consider:

```cpp
#line 100 "generated.cpp"
```

The filename string is used by the preprocessor to control source-location information.

It is not used to initialize an ordinary character array.

##  Allowed Syntax and Restrictions

P2361R6 introduces specific rules for unevaluated strings.

The important rules are:

1. An unevaluated string must not have an encoding prefix.
2. Universal Character Names are permitted.
3. Simple escape sequences are permitted.
4. Numeric escape sequences are ill-formed.
5. Conditional escape sequences are ill-formed.
6. The string is not converted into an execution encoding.
7. Its interpretation depends on the context in which it appears.

### Encoding Prefix Restrictions

Ordinary string literals can use encoding prefixes:

```cpp
const char* a = "Hello";
const char8_t* b = u8"Hello";
const char16_t* c = u"Hello";
const char32_t* d = U"Hello";
const wchar_t* e = L"Hello";
```

However, encoding prefixes are not allowed in unevaluated strings.

For example:

```cpp
static_assert(false, "Error message");  // Valid syntax

static_assert(false, L"Error message"); // Ill-formed
static_assert(false, u"Error message"); // Ill-formed
static_assert(false, U"Error message"); // Ill-formed
static_assert(false, u8"Error message"); // Ill-formed
```

The reason is that unevaluated strings are not converted using the encoding associated with these prefixes.

### Escape Sequences

Unevaluated strings support Universal Character Names and simple escape sequences.

**Valid examples:**

```cpp
[[deprecated("Use \n instead")]]
void old_function();

[[deprecated("Unicode: \u03A9")]]
void another_function();
```

Here:

- `\n` is a simple escape sequence.
- `\u03A9` is a Universal Character Name representing `Ω`.

These are permitted.

**Invalid examples:**

```cpp
[[deprecated("Value: \x41")]]
void function1();

[[deprecated("Value: \101")]]
void function2();

[[deprecated("Value: \q")]]
void function3();
```

Why are these invalid?

| Escape sequence | Category                 | Unevaluated string |
| --------------- | ------------------------ | ------------------ |
| `\n`            | Simple escape            | Valid              |
| `\t`            | Simple escape            | Valid              |
| `\\`            | Simple escape            | Valid              |
| `\u03A9`        | Universal Character Name | Valid              |
| `\x41`          | Numeric escape           | Ill-formed         |
| `\101`          | Numeric escape           | Ill-formed         |
| `\q`            | Conditional escape       | Ill-formed         |

The distinction is important because numeric escapes represent code-unit values, whereas unevaluated strings do not undergo ordinary literal encoding.

### Why Are Numeric Escape Sequences Restricted?

Consider:

```cpp
const char* text = "\x41";
```

In an ordinary string literal, `\x41` represents a character value through a numeric escape sequence.

But an unevaluated string is not converted into an execution encoding.

Therefore, numeric escapes that specify encoded code-unit values are not permitted.

Instead, use a Universal Character Name when you need to represent a Unicode character:

```cpp
[[deprecated("Character: \u0041")]]
void old_function();
```

Here, `\u0041` represents `A`.

### String Concatenation

Ordinary string literals can be concatenated:

```cpp
const char* text = "Hello "
                   "World";
```

This is valid ordinary C++ code.

However, unevaluated strings have their own grammar and context-specific requirements.

You should not assume that all concatenation and encoding-prefix combinations accepted for ordinary string literals are automatically valid for unevaluated strings.

For example, mixing prefixed and unprefixed literals in an attribute argument does not bypass the no-prefix requirement.

##  Translation Phases and Unevaluated Strings

To understand P2361R6, it is important to understand C++ translation phases.

Normally, string literals are processed during translation before the program executes.

The relevant distinction is that an unevaluated string is not processed as an ordinary evaluated string literal.

The compiler retains the necessary character information for its compile-time purpose.

A simplified view:

**Ordinary string literal**

Source code

Character and escape processing

Literal encoding and string formation

Runtime string object or array

**Unevaluated string**

Source code

Unevaluated-string rules

Context-specific compile-time interpretation

Conceptual comparison, not a complete specification of translation-phase ordering.

### Important Difference

An ordinary string literal is an expression that can initialize an array.

An unevaluated string is not a C++ expression and does not have a value category.

This distinction is explicitly discussed in P2361R6.&#x20;

## Diagnostic and Grammar Requirements

An important aspect of this proposal is that the compiler must recognize unevaluated strings according to their specific grammar.

The proposal introduces the grammar concept:

```cpp
unevaluated-string:
    string-literal
```

An unevaluated string:

- Has no encoding prefix.
- Cannot contain numeric escape sequences.
- Cannot contain conditional escape sequences.
- Allows Universal Character Names and simple escape sequences.
- Is never evaluated.
- Is interpreted according to its specific language context.

One subtle point: the standard does not require a particular visual presentation of these strings in compiler diagnostics.

For example, a compiler may display a Unicode character differently depending on its diagnostic facilities.

##  Affected Language Facilities

The following language facilities are covered by the proposal:

| Language facility | Purpose                          |
| ----------------- | -------------------------------- |
| `static_assert`   | Compile-time assertions          |
| `[[deprecated]]`  | Deprecation messages             |
| `[[nodiscard]]`   | Ignored-result diagnostics       |
| `extern`          | Language linkage                 |
| `_Pragma`         | Preprocessor pragma handling     |
| `#line`           | Source location control          |
| `asm`             | Implementation-specific assembly |
| Literal operators | User-defined literal syntax      |

**Important note about&#x20;**`asm`**:** Its syntax and support remain implementation-dependent. P2361R6 does not require every compiler to support a particular assembly grammar.

## Valid and Invalid Examples

Let's examine several examples together.

### **Example 1: Valid static_assert**

```cpp
static_assert(sizeof(int) >= 4,
              "int must be at least 4 bytes");
```

Valid

The diagnostic message is an unevaluated string.

### **Example 2: Invalid Encoding Prefix**

```cpp
static_assert(sizeof(int) >= 4,
              u8"int must be at least 4 bytes");
```

Ill-formed

The `u8` prefix is not permitted.

### **Example 3: Valid Unicode Escape**

```cpp
[[deprecated("Use \u03A9 instead")]]
void old_function();
```

Valid

The UCN `\u03A9` represents the Greek character Omega.

### **Example 4: Invalid Numeric Escape**

```cpp
[[deprecated("Use \x41 instead")]]
void old_function();
```

Ill-formed

The `\x41` sequence is a numeric escape sequence.

### **Example 5: Valid Simple Escape**

```cpp
[[deprecated("Use the new function\ninstead")]]
void old_function();
```

Valid

The `\n` escape sequence is permitted.

## Portability and Migration

P2361R6 introduces some source compatibility changes.

Code that previously relied on compiler-specific extensions or permissive handling of string literals may need modification.

###  Migration Example

Suppose an older codebase contains:

```cpp
[[deprecated(u8"Old API")]]
void old_api();
```

For C++26, change it to:

```cpp
[[deprecated("Old API")]]
void old_api();
```

Another example:

**Before:**

```cpp
static_assert(false, "Error: \x41");
```

**After:**

```cpp
static_assert(false, "Error: \u0041");
```

The second example uses a Universal Character Name instead of a numeric escape.

###  Compiler Support

Compiler support has evolved over time.

For example, Clang's implementation history documents partial support in Clang 17, with attribute arguments not yet fully parsed as unevaluated string literals at that stage.&#x20;



Do not assume that every compiler version supporting `-std=c++26` implements every detail of P2361R6.

## **9. Summary: Important Points to Remember**

| Topic                        | Key concept                                      |
| ---------------------------- | ------------------------------------------------ |
| Unevaluated strings          | Strings used in compile-time language contexts   |
| P2361R6                      | Introduces standardized unevaluated-string rules |
| Encoding prefixes            | Not allowed                                      |
| UCNs                         | Allowed                                          |
| Simple escape sequences      | Allowed                                          |
| Numeric escape sequences     | Ill-formed                                       |
| Conditional escape sequences | Ill-formed                                       |
| Runtime evaluation           | Never evaluated                                  |
| Character encoding           | No ordinary execution-encoding conversion        |
| Interpretation               | Depends on the language context                  |

**The most important distinction:**

An ordinary string literal represents a sequence of characters that can initialize an array.

An unevaluated string provides information to the compiler and is not an ordinary C++ expression.

---
## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>