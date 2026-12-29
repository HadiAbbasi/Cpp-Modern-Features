<div align="center">

[🇺🇸 English](./unevaluated-strings.md) | [🇮🇷 فارسی](../../fa/cpp26/unevaluated-strings.md)

</div>

---

# **Unevaluated Strings in C++26**

## **Introduction**

In C++, not all String Literals are necessarily evaluated and processed in the same way as ordinary strings. In certain parts of the language grammar, a String Literal is treated merely as a sequence of characters and is not intended to be used as an ordinary string value in the program.

These strings are known as **Unevaluated Strings**.

This concept was introduced to clarify how String Literals behave in specific language contexts and to prevent ambiguity in the processing of Escape Sequences, Encoding, Concatenation, and other string-related features.

The primary standardization paper behind this feature is **P2361R6 – Unevaluated Strings**. This change was adopted into C++26, so it should not be confused with a feature introduced in earlier C++ standards.

## **What Are Unevaluated Strings?**

### **Difference Between Ordinary String Literals and Unevaluated Strings**

Under normal circumstances, a String Literal in C++ represents a string value that can be used to initialize a Character Array or as part of an Expression.

For example:

```cpp
const char* message = "Hello World";
```

In this example, `"Hello World"` is an ordinary String Literal. The compiler processes it according to the rules governing String Literals and creates an array of characters with the appropriate Encoding.

However, consider the following example:

```cpp
static_assert(sizeof(int) >= 4, "int must be at least 4 bytes");
```

Here, the string `"int must be at least 4 bytes"` is not used to create a Character Array or initialize a variable.

Instead, it is a Diagnostic Message that the compiler can use if the `static_assert` condition is not satisfied.

Therefore, this string is an **Unevaluated String**.

### **Why Is This Concept Necessary?**

The main issue is that String Literals do not serve the same purpose in every language context.

For example, a string used to initialize a `char[]` must be processed according to the language's Encoding rules. However, a string used exclusively as a compiler error message does not necessarily need to be converted to the same Encoding.

This distinction matters for several reasons:

- **Encoding:** Diagnostic messages may contain characters that cannot be represented in the Execution Encoding.
- **Portability:** String processing should not depend unnecessarily on the program's Execution Encoding when the string is not intended for runtime use.
- **Compiler Diagnostics:** The compiler should be able to preserve and use the original message text when producing Diagnostics.
- **Consistency:** Clear rules are needed for Escape Sequences and Encoding across all contexts involving Unevaluated Strings.

Essentially, the goal of P2361R6 is to distinguish strings used for compile-time processing from strings that are actually consumed as program data, at the language specification level.

## **Contexts That Use Unevaluated Strings**

### **Standard Language Contexts**

The C++ standard defines several contexts in which a String Literal is expected but is not evaluated as an ordinary Expression.

These contexts include:

| Context                        | Standard Version |
| ------------------------------ | ---------------- |
| Language Linkage Specification | C++11            |
| `static_assert`                | C++11            |
| Literal Operator Name          | C++11            |
| `[[deprecated]]` Attribute     | C++14            |
| `[[nodiscard]]` Attribute      | C++20            |
| Deleted Function Message       | C++26            |

Let's examine how each of these contexts works.

### **Using Unevaluated Strings in static_assert**

One of the best-known applications of Unevaluated Strings is providing an error message in `static_assert`.

```cpp
static_assert(sizeof(void*) >= 4, "Pointer size is too small");
```

In this example, the string is used exclusively to provide a Diagnostic Message if the condition fails.

Since the string is not consumed at runtime, it does not need to be converted into a character array using the Execution Encoding.

An important distinction is that the unevaluated nature of the message does not mean the condition itself is a Constant Expression. The condition must independently satisfy the requirements for a Constant Expression.

### **Using Unevaluated Strings in deprecated and nodiscard Attributes**

Two standard Attributes, `[[deprecated]]` and `[[nodiscard]]`, can also accept a textual message.

Consider the following example:

```cpp
[[deprecated("Use newFunction instead")]]
void oldFunction();

[[nodiscard("The returned value should not be ignored")]]
int calculate();
```

In these examples, the strings provide messages for compiler Diagnostics.

- The `[[deprecated]]` Attribute indicates that an Entity is deprecated.
- The `[[nodiscard]]` Attribute indicates that the return value of a Function or the result of a Type should not be ignored.

These messages are not part of the program's runtime data. Instead, the compiler uses them when producing Diagnostics.

### **Using Unevaluated Strings in Language Linkage Specifications**

In C++, Language Linkage can be specified for a Declaration using `extern`.

```cpp
extern "C" {
    void cFunction();
}
```

In this example, the string `"C"` specifies the Language Linkage.

This string is not an ordinary String Literal used to initialize an array. Instead, it is textual information that the compiler uses when interpreting the Declaration.

For this reason, this context also belongs to the category of Unevaluated Strings.

### **Using Unevaluated Strings in Literal Operator Names**

C++ supports defining User-defined Literal Operators.

```cpp
long double operator""_km(long double value) {
    return value * 1000.0L;
}
```

In this feature, the Literal Operator Name is part of the language Syntax.

From the perspective of the language rules, Literal Operator Names also belong to the group of contexts in which String Literals are not evaluated.

Note that this context has its own specific syntactic requirements. In particular, a Literal Operator Name must use an Ordinary String Literal.

### **Using Unevaluated Strings in Deleted Function Messages**

One of the newer applications of this feature in C++26 is providing a textual message for a Deleted Function.

```cpp
void process(int) = delete("Use process(double) instead");

void process(double);
```

In this example, calling `process(int)` is not permitted, and the compiler can provide a specific message explaining why this overload has been deleted.

This feature was standardized through P2573R2, titled *Delete Should Know Why*. Its message also belongs to the category of Unevaluated Strings.

This feature is useful when designing APIs, libraries, and public interfaces because it allows developers to provide a specific reason for deleting a Function instead of relying on a generic Diagnostic.

## **Syntax Rules and Restrictions for Unevaluated Strings**

### **Encoding Prefix Restrictions**

One of the most important changes specified by P2361R6 is the prohibition of Encoding Prefixes in Unevaluated Strings.

Ordinary String Literals can use different Prefixes:

```cpp
const char* narrow = "Hello";
const wchar_t* wide = L"Hello";
const char8_t* utf8 = u8"Hello";
const char16_t* utf16 = u"Hello";
const char32_t* utf32 = U"Hello";
```

Each of these Prefixes specifies the type and Encoding associated with the String Literal.

However, such Encoding distinctions are not relevant to Unevaluated Strings because these strings are not intended to be used as character arrays with a specific Encoding.

Therefore, only Ordinary String Literals are permitted.

Consider the following examples:

```cpp
static_assert(true, "Valid message");

[[deprecated("Use the new API")]]
void oldFunction();

// Invalid: Encoding prefixes are not allowed.
static_assert(true, L"Wide string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, u8"UTF-8 string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, u"UTF-16 string");

// Invalid: Encoding prefixes are not allowed.
static_assert(true, U"UTF-32 string");
```

An important point is that an Ordinary String Literal does not necessarily contain only ASCII characters. It can also contain Unicode characters; it simply must not have an Encoding Prefix.

### **Escape Sequence Handling**

Not all Escape Sequences are permitted in Unevaluated Strings.

C++26 distinguishes between three important categories of Escape Sequences:

- Simple Escape Sequences
- Numeric Escape Sequences
- Conditional Escape Sequences

These categories are subject to different processing rules.

#### **Processing Simple Escape Sequences**

In Unevaluated Strings, each Simple Escape Sequence is replaced by its corresponding member of the Translation Character Set.

For example:

```cpp
static_assert(true, "Line 1\nLine 2");

[[deprecated("Use \"newFunction\" instead")]]
void oldFunction();
```

In the first example, `\n` is replaced with the corresponding Newline character.

In the second example, `\"` represents a Double Quote.

Some examples of permitted Simple Escape Sequences include:

| Escape Sequence | Meaning         |
| --------------- | --------------- |
| `\n`            | Newline         |
| `\t`            | Horizontal Tab  |
| `\r`            | Carriage Return |
| `\\`            | Backslash       |
| `\"`            | Double Quote    |
| `\'`            | Single Quote    |
| `\a`            | Alert           |
| `\b`            | Backspace       |
| `\f`            | Form Feed       |
| `\v`            | Vertical Tab    |
| `\?`            | Question Mark   |

Note that this replacement does not mean the string is converted into a runtime Character Array. It simply defines how the contents of an Unevaluated String are interpreted according to the language rules.

#### **Numeric Escape Sequence Restrictions**

Numeric Escape Sequences are not permitted in Unevaluated Strings.

Numeric Escape Sequences are generally used to specify a character using its numeric value.

For example:

```cpp
// Invalid: Octal escape sequence.
static_assert(true, "Message \101");

// Invalid: Hexadecimal escape sequence.
static_assert(true, "Message \x41");

// Invalid: Null character escape.
static_assert(true, "Message \0");
```

The reason for this restriction is related to the nature of Unevaluated Strings.

In an ordinary String Literal, a Numeric Escape Sequence can produce a Code Unit with a specific numeric value. However, Unevaluated Strings are not intended to construct a sequence of Code Units associated with a particular Encoding.

For this reason, the standard prohibits these Escape Sequences.

An important detail is that `\0` also belongs to this category and must not be confused with Simple Escape Sequences.

#### **Conditional Escape Sequence Restrictions**

Another category of Escape Sequences is known as Conditional Escape Sequences.

These Escape Sequences do not necessarily have identical behavior across all Implementations, and their support may depend on the Compiler.

Using a Conditional Escape Sequence in an Unevaluated String also makes the program ill-formed.

```cpp
// Invalid: Conditional escape sequence.
static_assert(true, "Message \q");
```

Therefore, unlike ordinary String Literals, where certain unknown Escape Sequences may be handled under the rules for Conditional Escape Sequences, Unevaluated Strings cannot rely on such behavior.

### **Universal Character Name Processing**

In addition to Escape Sequences, Universal Character Names (UCNs) are permitted in Unevaluated Strings.

A UCN is a mechanism for representing a Unicode Code Point using a dedicated C++ syntax.

Its two common forms are:

- `\uXXXX` for representing a Unicode Code Point using four hexadecimal digits.
- `\UXXXXXXXX` for representing a Unicode Code Point using eight hexadecimal digits.

For example:

```cpp
static_assert(true, "Copyright \u00A9");

[[deprecated("Use \u03BB instead")]]
void oldFunction();
```

In these examples, UCNs are converted to their corresponding members of the Translation Character Set.

This allows developers to specify Unicode characters without depending on how those characters are directly stored in the Source Code file.

Note that a UCN is different from a Numeric Escape Sequence:

```cpp
// Valid: Universal character name.
static_assert(true, "\u0041");

// Invalid: Numeric hexadecimal escape.
static_assert(true, "\x41");
```

Although both examples can ultimately refer to the same visible character, they are not equivalent under the C++ language grammar.

### **Raw String Literal Considerations**

Raw String Literals can also be useful when representing text containing Backslashes and special characters.

For example:

```cpp
static_assert(true, R"(Path: C:\Users\Developer)");
```

In a Raw String Literal, Escape Sequences are not processed in the same way as in ordinary String Literals.

Therefore, `\U` within a Raw String Literal's content is not interpreted as the beginning of a Universal Character Name.

This is useful when writing messages containing file paths, Regular Expressions, or other text with Backslashes.

However, a Raw String Literal must still satisfy all the restrictions applicable to Unevaluated Strings, including the prohibition of Encoding Prefixes.

### **Concatenation Rules**

In C++, adjacent String Literals can be concatenated during Translation Phase 6.

For example:

```cpp
const char* message = "Hello " "World";
```

These two String Literals are ultimately concatenated into a single String Literal.

In Unevaluated String contexts, it is also important to understand that Concatenation is a translation step performed before the final Syntax Analysis.

For example:

```cpp
static_assert(true, "First part "
                    "Second part");
```

This syntax uses adjacent Ordinary String Literals.

However, the fact that a string is unevaluated does not remove the general restrictions governing Concatenation.

For example, combining different Encoding Prefixes in adjacent String Literals remains subject to the standard rules for String Literal Concatenation.

### **Preprocessing and Macro Expansion**

Unevaluated Strings are not always written directly in the Source Code. Sometimes, the Preprocessor can generate the required string.

For example:

```cpp
#define MESSAGE "Generated diagnostic message"

static_assert(true, MESSAGE);
```

In this example, the Macro is expanded before the final Syntax Analysis, and the resulting String Literal appears in the `static_assert` context.

Therefore, the Unevaluated String rules must also be satisfied by the result of Preprocessing.

This is particularly important when using Macros designed to generate Diagnostic messages, Attributes, or other similar constructs.

## **Relationship with Translation Phases**

### **The Role of Unevaluated Strings in Translation Phases**

To better understand this feature, it is useful to distinguish between the Translation Phases involved in string processing.

In the C++ translation model, String Literals are processed during specific stages.

A simplified overview is as follows:

- **Phase 1:** Characters in the Source File are processed according to the rules for the Source Character Set.
- **Phase 2:** Line Splicing is performed.
- **Phase 3:** Tokenization takes place and Comments are removed.
- **Phase 4:** Preprocessing Directives and Macro Expansion are processed.
- **Phase 5:** Operations involving character conversion and Escape Sequence processing in String Literals are performed.
- **Phase 6:** Adjacent String Literals are concatenated.
- **Phase 7:** The Translation Unit is analyzed according to the language's Syntax and Semantic rules.

An important aspect of P2361R6 is that ordinary String Literals and Unevaluated Strings have different purposes, even though they are related during the earlier stages of translation.

### **Encoding Differences Between Ordinary String Literals and Unevaluated Strings**

For an ordinary String Literal, the compiler must process its contents according to the Encoding associated with the Literal and the relevant standard rules.

However, this conversion is not the objective for Unevaluated Strings.

Instead, characters in these contexts must be preserved and interpreted in a way that avoids unnecessary dependence on the Execution Encoding.

This becomes particularly important in environments where the Source Character Set and Execution Character Set are different.

For example, consider the following Diagnostic message in a project:

```cpp
static_assert(true, "خطای پیکربندی");
```

The presence of Persian characters in this string should not mean that the compiler must convert them into Code Units belonging to a Narrow Execution Encoding.

This is one of the main reasons for introducing specific rules for Unevaluated Strings.

### **Translation Character Set vs. Execution Encoding**

To understand this distinction more precisely, two concepts must be considered separately.

The **Translation Character Set** is the set of characters used during the language translation process.

In contrast, the **Execution Encoding** determines how characters in ordinary String Literals are represented in the program's execution environment.

For Unevaluated Strings, the objective is not to convert the text into a sequence of Code Units using the Execution Encoding.

Instead, Universal Character Names and Simple Escape Sequences are mapped to their corresponding members of the Translation Character Set according to the specified rules.

This distinction allows the compiler to manage Diagnostic text independently of the Encoding used for runtime data.

## **Other Related Language Facilities**

### **Inline Assembly**

C++ provides support for Inline Assembly through `asm`.

```cpp
asm("nop");
```

In this example, the string `"nop"` contains the text required for the Assembly operation.

It is not a string used to initialize a Character Array. Instead, the compiler consumes it for Assembly-related processing.

An important detail is that Inline Assembly in C++ is a Conditionally-supported feature, and its exact Syntax and semantics depend on the Implementation.

Therefore, the Syntax of `asm` should not be assumed to be identical across all Compilers and Platforms.

### **Preprocessor Directives**

Some Preprocessing Constructs also accept strings that are used for compile-time processing.

Two important examples are `_Pragma` and `#line`.

For example:

```cpp
_Pragma("GCC diagnostic push")

#line 100 "generated_file.cpp"
```

In the first example, `_Pragma` accepts a string whose contents are processed as a Pragma by the Compiler.

In the second example, `#line` is used to modify the line number and file name information reported in Diagnostics.

These are also among the contexts considered in the motivation and design of P2361R6.

However, it is important to distinguish the grammar rules for Unevaluated Strings from the specific rules governing the Preprocessor. Not every string used during Preprocessing necessarily follows the same grammar.

### **Standard Attributes vs. Compiler-specific Attributes**

In addition to standard Attributes such as `[[deprecated]]` and `[[nodiscard]]`, Compilers may provide their own implementation-specific Attributes.

For example:

```cpp
[[gnu::deprecated("Use the replacement API")]]
void oldFunction();
```

This Attribute is associated with GCC and other Compilers that support GNU Attributes.

P2361R6 also considers Compiler-specific Attributes in its motivation and implementation discussions.

However, standardizing Unevaluated Strings does not mean that all Compiler-specific Attributes become standardized.

Support for these Attributes and their exact behavior remain dependent on the Compiler.

## **Practical Examples and Error Analysis**

### **A Valid Example Using Escape Sequences**

```cpp
[[deprecated("Use \"newFunction\" instead.\n"
             "The old API will be removed.")]]
void oldFunction();
```

In this example:

- An Ordinary String Literal is used.
- The `\"` Escape Sequence is permitted.
- The `\n` Escape Sequence is permitted.
- Concatenation of adjacent String Literals is performed according to the Translation rules.

### **A Valid Example Using Unicode**

```cpp
static_assert(true, "Unicode: \u03BB \u03A9");

[[deprecated("Copyright \u00A9 2026")]]
void oldFunction();
```

In this example, UCNs are used to represent Unicode characters.

This approach can be useful when avoiding dependencies on the Encoding of the Source Code file.

### **Invalid Examples**

The following table shows several examples that are not permitted in C++26.

| Code                                  | Reason                     |
| ------------------------------------- | -------------------------- |
| `static_assert(true, L"Message");`    | Uses a Wide Prefix         |
| `static_assert(true, u8"Message");`   | Uses a UTF-8 Prefix        |
| `static_assert(true, u"Message");`    | Uses a UTF-16 Prefix       |
| `static_assert(true, U"Message");`    | Uses a UTF-32 Prefix       |
| `static_assert(true, "Value: \x41");` | Uses a Hexadecimal Escape  |
| `static_assert(true, "Value: \101");` | Uses an Octal Escape       |
| `static_assert(true, "Value: \0");`   | Uses a Null Numeric Escape |
| `static_assert(true, "Value: \q");`   | Uses a Conditional Escape  |

Note that these restrictions apply to Unevaluated String contexts and must not be generalized to ordinary String Literals.

For example, the following code is perfectly valid:

```cpp
const char* message = "Value: \x41";
```

Here, the string is used to initialize a Character Pointer and is therefore an ordinary String Literal.

## **Migrating from Compiler Extensions**

### **Why Does Migration Matter?**

Before the rules for Unevaluated Strings were clearly established, some Compilers exhibited different behaviors when processing strings used in Diagnostics and Attributes.

For example, one Compiler might accept an Encoding Prefix in a particular context, while another Compiler might reject the same code or behave differently.

P2361R6 addresses these inconsistencies by explicitly defining the grammar and restrictions for these strings.

If you maintain a public library or a large Codebase, it is worth reviewing the following contexts:

- `static_assert` messages
- `[[deprecated]]` messages
- `[[nodiscard]]` messages
- Language Linkage Specifications
- Literal Operator Names
- Inline Assembly
- Related Preprocessor Constructs

### **Practical Migration Recommendations**

**First: Remove unnecessary Encoding Prefixes**

If a Diagnostic Message uses `L`, `u8`, `u`, or `U`, convert it to an Ordinary String Literal.

```cpp
// Before
static_assert(true, u8"Invalid configuration");

// After
static_assert(true, "Invalid configuration");
```

**Second: Replace Numeric Escape Sequences**

If Numeric Escape Sequences are used in Diagnostic messages, replace them with an appropriate UCN or character.

```cpp
// Before
static_assert(true, "Character: \x41");

// After
static_assert(true, "Character: \u0041");
```

**Third: Review Macros That Generate Strings**

If your project contains Macros that generate Diagnostic messages, ensure that their final expansion complies with the restrictions for Unevaluated Strings.

**Fourth: Review Compiler-specific Attributes**

If your project uses Compiler-specific Attributes, verify their behavior with newer Compiler versions.

This is particularly important for libraries that support GCC, Clang, and MSVC.

## **Compiler Support**

### **P2361R6 Implementation Status**

Support for Unevaluated Strings has been introduced gradually across different Compilers.

According to the Compiler Support table on cppreference, the recorded implementation status is as follows:

| Compiler | Version                    |
| -------- | -------------------------- |
| GCC      | 14                         |
| Clang    | 17 (Partial) and 18 (Full) |
| EDG eccp | 16.0.0                     |

No specific MSVC version is listed for this feature in the referenced table.

Source: [cppreference – Compiler Support for C++26](https://cppreference.sh.karlosoft.com/en/cpp/compiler_support/26.html?utm_source=chatgpt.com).

An important point is that simply enabling `-std=c++26` or `/std:c++latest` does not guarantee that every detail of this feature has been implemented in the Compiler being used.

Furthermore, some Compilers may apply changes associated with this Proposal through Defect Reports or even in older language modes.

For example, the Clang 18.1.6 documentation refers to the implementation of P2361R6 and the associated changes to Attributes.

Source: [Clang 18.1.6 Release Notes](https://releases.llvm.org/18.1.6/tools/clang/docs/ReleaseNotes.html?utm_source=chatgpt.com).

### **Important Notes About the Standard Version**

When examining the history of P2361R6, it is important to distinguish between the date a Proposal was selected and the C++ standard version in which its final rules were incorporated.

Revision R6 was adopted in February 2023. However, this date alone does not mean that its final rules were included in C++23.

In the current cppreference documentation, the final restrictions associated with Unevaluated Strings are marked as **Since C++26**.

Therefore, when checking code compatibility, developers should consider the actual standard rules and the Compiler's implementation status rather than relying solely on the Proposal's publication date.

## **Related Proposals and Defect Reports**

### **P2361R6 Overview**

The paper [P2361R6 – Unevaluated Strings](https://wg21.org/mailing/2023-02/p2361r6/?utm_source=chatgpt.com) was authored by Corentin Jabot and Aaron Ballman.

Its primary objective is to specify how Compilers should handle String Literals used in specific contexts for Diagnostics, Preprocessing, and other compile-time operations.

Its most important changes include:

- Introducing the concept of Unevaluated Strings into the language rules.
- Prohibiting Encoding Prefixes.
- Specifying the behavior of Universal Character Names.
- Specifying the behavior of Simple Escape Sequences.
- Prohibiting Numeric Escape Sequences and Conditional Escape Sequences.
- Separating the Encoding of runtime String Literals from strings used in Diagnostic contexts.

### **Relationship with P2573R2**

Another Proposal, titled [P2573R2 – Delete Should Know Why](https://wg21.link/P2573R2?utm_source=chatgpt.com), introduces the ability to provide a message for a Deleted Function.

For example:

```cpp
void process(int) = delete("Use process(double) instead");
```

This feature is part of C++26.

It is important to understand that P2573R2 is the Proposal for Deleted Function Messages, whereas P2361R6 specifies the rules governing Unevaluated Strings.

These two Proposals are related in their practical application, but they are separate standardization efforts.

## **Common Misconceptions and Design Considerations**

### **Confusing Unevaluated Strings with Compile-time Expressions**

An Unevaluated String is not an Expression.

For example:

```cpp
static_assert(true, "Everything is fine");
```

The string `"Everything is fine"` is neither a Constant Expression nor a Runtime Value.

It is simply placed in the grammar of `static_assert` and used for Diagnostics.

Therefore, it should not be confused with features such as `constexpr`, `consteval`, or Compile-time String Processing.

### **Assuming That All String Literals Are Evaluated**

The presence of Double Quotes does not necessarily mean that a string will be converted into a runtime Character Array.

The context in which a String Literal is used plays an essential role in determining how it is interpreted.

For this reason, a string may be used as runtime data in one context, while in another context it may serve only as part of the language Syntax or as information required by the Compiler.

### **Assuming That Unevaluated Strings Are Not Processed at All**

The term *Unevaluated* does not mean that the Compiler completely ignores the string.

The Compiler must still:

- Validate the string's Syntax.
- Enforce Encoding Prefix restrictions.
- Process permitted Escape Sequences.
- Detect prohibited Escape Sequences.
- Manage the text required for Diagnostics or other language contexts.

Therefore, being unevaluated does not mean that a string is not processed. It means that the string is not evaluated as an ordinary String Literal.

### **Using This Feature to Manage Runtime Strings**

Unevaluated Strings are not a replacement for `std::string`, `std::string_view`, or ordinary String Literals.

If the goal is to store, transfer, process, or display a string at runtime, the usual C++ string mechanisms should be used.

This feature is exclusively intended for contexts that the C++ language grammar defines as using Unevaluated Strings.

## **Summary**

Unevaluated Strings are an important change in how C++ handles String Literals in specific language contexts.

Before these rules were clearly established, the distinction between strings used in Diagnostics and ordinary strings was not sufficiently explicit in terms of Encoding and Escape Sequence processing.

P2361R6 makes this distinction explicit in the Language Specification.

The most important points to remember are:

- Unevaluated Strings are not runtime values and are not evaluated as ordinary Expressions.
- They are used in contexts such as `static_assert`, `[[deprecated]]`, `[[nodiscard]]`, and Language Linkage Specifications.
- In C++26, Encoding Prefixes are not permitted in these contexts.
- Simple Escape Sequences and Universal Character Names are processed according to the Translation Character Set.
- Numeric Escape Sequences and Conditional Escape Sequences are not permitted.
- Raw String Literals without Encoding Prefixes can also be used in these contexts.
- This feature is designed to improve Diagnostic handling and reduce unnecessary dependencies on the Execution Encoding.

Ultimately, the most important design principle behind this feature is that **a String Literal does not always represent a runtime string; the context in which it is used determines how C++ interprets it.**

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>