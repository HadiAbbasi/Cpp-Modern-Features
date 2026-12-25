<div align="center">

[🇺🇸 English](./character-set-improvements.md) | [🇮🇷 فارسی](../../fa/cpp26/character-set-improvements.md)

</div>

---

# **Character Set Improvements in C++26**

## **Introduction**

Character handling, encoding, and text representation in source code are fundamental aspects of C++. Although many developers do not pay much attention to source file encoding or the differences between the Source Character Set and the Execution Character Set when writing code, these concepts can affect portability, literal interpretation, preprocessor behavior, and even program validity.

C++26 introduces several important changes related to character sets and character processing. One of the smaller but useful changes is the addition of three characters—`@`, `$`, and the grave accent (backtick) `` ` ``—to the Basic Character Set.

Alongside this change, another standardization proposal, identified as `P1854R4`, modifies the behavior of character literals and string literals containing non-encodable characters.

At first glance, these changes may appear to be minor adjustments to the set of permitted characters. However, they are part of a broader effort to make the translation model clearer, reduce implementation-dependent behavior, and improve the portability of C++ programs.

This article first examines the character set model in C++, then explores the C++26 changes, their impact on existing code, their interaction with Universal Character Names, and important considerations involving compilers and toolchains.

## **Understanding Character Sets in C++**

To understand the C++26 changes correctly, it is important to distinguish between several related but different concepts.

### **The Basic Character Set**

The Basic Character Set refers to the set of characters required by the language for writing source code.

This set includes specified control characters, whitespace, digits, Latin letters, and symbols used in the language's syntax.

Before the C++26 changes, this set contained 96 characters. With the adoption of proposal `P2558R2`, three additional characters were added:

| Character | Standard Name | Unicode Code Point |
| --------- | ------------- | ------------------ |
| `@`       | COMMERCIAL AT | `U+0040`           |
| `$`       | DOLLAR SIGN   | `U+0024`           |
| `` ` ``   | GRAVE ACCENT  | `U+0060`           |

As a result, the number of characters in the Basic Character Set increased from 96 to 99.

An important distinction is that adding a character to the Basic Character Set does not necessarily mean that it becomes part of the language grammar or is permitted in identifiers.

Primarily, this change establishes that these characters are part of the basic set used to represent source code and must be recognized as such by the language standard.

### **The Translation Character Set**

The Translation Character Set defines the characters used by the C++ translation model.

This set is broader than the Basic Character Set and is not limited to Latin letters and ASCII symbols.

In modern C++, the translation model is based on Unicode and its code points. Consequently, source code can contain characters outside the basic set, including Persian, Arabic, Japanese, and other Unicode characters.

However, the presence of a character in the Translation Character Set does not mean that it can necessarily be represented in every type of literal or that it uses the same encoding in every execution environment.

### **Source Character Set and Source Encoding**

The Source Character Set concerns the characters used in program text, whereas Source Encoding describes how the bytes in a source file are encoded and interpreted as characters or code points.

For example, a source file may be saved using UTF-8:

```
#include <iostream>

int main() {
    std::cout << "Hello, World!\n";
}
```

In this example, the compiler must first interpret the file contents according to its source encoding and then perform the translation phases.

In modern C++, the translation model is defined in terms of character sets and translation phases. Therefore, source encoding must not be confused with the encoding used to produce the program's literals.

### **The Execution Character Set**

The Execution Character Set concerns the characters used to represent text during program execution.

For example, in an ordinary string literal such as the following:

```
const char* message = "Hello";
```

The characters in the literal are converted according to the literal encoding associated with that literal type.

This encoding is not necessarily identical to the source encoding.

For example, a source file may be stored using UTF-8 while the implementation uses another encoding for ordinary string literals.

The following concepts should therefore be distinguished:

| Concept                   | Purpose                                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Basic Character Set       | The basic set of characters required by the language                                                       |
| Translation Character Set | The set of characters used by the translation model                                                        |
| Source Encoding           | The encoding used to represent source file contents                                                        |
| Literal Encoding          | The encoding used to convert literal characters into the representation appropriate for their literal type |
| Execution Character Set   | The set of characters used in the execution environment                                                    |

**Important:** In modern C++, the term *Literal Encoding* is particularly important when explaining the encoding behavior of strings and character literals. These concepts should not all be treated as equivalent to a single term such as *Execution Encoding*.

## **C++26 Changes to the Basic Character Set**

### **Introduction to P2558R2**

Proposal `P2558R2`, titled *Add @, $, and \` to the basic character set*, was submitted by Steve Downey in February 2023.

Its primary objective was to align the C++ Basic Character Set with similar changes in the C23 standard.

The characters `$`, `@`, and the backtick were already representable in many programming environments and commonly used encodings. However, they were not part of the formal definition of the C++ Basic Character Set.

This created a degree of inconsistency between developers' expectations and the language's formal definition.

For example, many programming tools, other programming languages, and even C++ compilers had accepted these characters in source code for a long time. However, accepting them in certain contexts could depend on compiler extensions or implementation-specific features.

Proposal `P2558R2` addresses this situation without changing the grammar for identifiers or introducing new operators.

**Key point:** This proposal adds three characters to the basic set; it does not introduce three new syntax features into the language.

### **The Dollar Sign**

The `$` character, with code point `U+0024`, was added to the Basic Character Set.

This character has various uses in different languages and programming environments, including:

- Variable names in some programming languages.
- Macro systems.
- Template and code generation systems.
- Symbol naming in certain toolchains.
- String and character literals.

However, adding `$` to the Basic Character Set does not make it valid in standard C++ identifiers.

For example, the following code is still not a valid standard C++ identifier:

```
int $value = 42;
```

Some compilers may accept this code as an extension, but such behavior is not guaranteed by the C++ standard.

By contrast, using `$` in string and character literals is valid:

```
#include <iostream>

int main() {
    char symbol = '$';
    const char* text = "Price: $100";

    std::cout << symbol << '\n';
    std::cout << text << '\n';
}
```

### **The Commercial At Sign**

The `@` character, with code point `U+0040`, was added to the Basic Character Set.

This character has several well-known uses in different environments, including:

- Annotations in some programming languages.
- Decorators.
- Syntax in certain template engines.
- Macro processing.
- Automatic source code generation tools.

However, adding `@` to the C++ Basic Character Set does not introduce a new annotation syntax.

For example, the following code does not become valid C++26 merely because `@` has been added:

```
@deprecated
void oldFunction() {
}
```

To use standard C++ attributes, the language's existing syntax must still be used:

```
[[deprecated("Use newFunction instead")]]
void oldFunction() {
}
```

By contrast, using `@` in string and character literals is valid:

```
#include <iostream>

int main() {
    char symbol = '@';
    const char* email = "developer@example.com";

    std::cout << symbol << '\n';
    std::cout << email << '\n';
}
```

### **The Grave Accent or Backtick**

The grave accent character, commonly called the backtick (`` ` ``), has code point `U+0060` and the standard name GRAVE ACCENT. It is the third character added to the Basic Character Set.

This character is used in various environments, including:

- Markdown and code fences.
- Shells and command-line environments.
- Template languages.
- Raw string delimiters.
- Code generation tools.

One interesting consequence of adding this character is that it can be used in raw string literal delimiters in C++26.

Before C++26, using a backtick in a raw string delimiter was not portable under the basic character set requirements.

In C++26, this character can be used as part of a raw string literal delimiter:

```
#include <iostream>

int main() {
    const char* text = R`tag(This is a raw string.)tag`;

    std::cout << text << '\n';
}
```

In this example, `tag` is a custom delimiter, and the backtick is used as part of the raw string literal syntax.

However, using a backtick is not mandatory. Conventional delimiters remain valid:

```
const char* text = R"tag(This is a raw string.)tag";
```

### **Changes and Unchanged Language Rules**

To avoid misunderstandings, it is important to distinguish the actual impact of `P2558R2` from potential changes to the language syntax.

| Feature                                         | Status in C++26   |
| ----------------------------------------------- | ----------------- |
| `$` as a member of the Basic Character Set      | Allowed           |
| `@` as a member of the Basic Character Set      | Allowed           |
| Backtick as a member of the Basic Character Set | Allowed           |
| Using these characters in string literals       | Allowed           |
| Using these characters in character literals    | Allowed           |
| Using backtick in raw string delimiters         | Allowed           |
| Using `$` in standard identifiers               | Still not allowed |
| Using `@` in standard identifiers               | Still not allowed |
| Using backtick in standard identifiers          | Still not allowed |
| New operators introduced                        | No                |
| New attribute syntax introduced                 | No                |
| New macro syntax introduced                     | No                |

## **Impact on Translation and Source Representation**

### **Understanding Universal Character Names**

A Universal Character Name (UCN) is a standard way to represent characters in source code using their Unicode code points.

C++ provides two primary forms for writing UCNs:

- `\uXXXX` represents code points using four hexadecimal digits.
- `\UXXXXXXXX` represents code points using eight hexadecimal digits.

For example:

```
#include <iostream>

int main() {
    const char* first = "\u0041";
    const char* second = "\U00000042";

    std::cout << first << '\n';
    std::cout << second << '\n';
}
```

The program outputs `A` and `B`, respectively.

In C++, using a UCN to represent a character belonging to the Basic Character Set is not permitted outside character literals and string literals.

This rule becomes more relevant in C++26 because the three newly added characters are also subject to it.

For example, before C++26, the backtick was not part of the Basic Character Set, and using its UCN in non-literal contexts could result in different behavior across compilers.

After this character is added to the basic set, using its UCN in non-literal contexts is not permitted.

Consider the following example:

```
#include <cstdio>

#define STRINGIFY(x) #x

int main() {
    std::printf("%s\n", STRINGIFY(\u0060));
}
```

This example uses the UCN for the backtick in a macro argument.

In C++26, this use in a non-literal context is not permitted and should not be considered a portable way to generate the corresponding token.

By contrast, using a UCN inside a string literal remains valid:

```
#include <iostream>

int main() {
    const char* first = "\u0040";
    const char* second = "\u0024";
    const char* third = "\u0060";

    std::cout << first << '\n';
    std::cout << second << '\n';
    std::cout << third << '\n';
}
```

**Important:** Adding a character to the Basic Character Set does not make its UCN usable in every context. Instead, it also extends the restriction on using UCNs outside literals to that character.

### **Impact on Source Encoding**

One objective of `P2558R2` is to ensure that characters available in commonly used encodings are formally part of the language's basic character set.

The proposal specifies that the three new characters must be representable as a single code unit in the literal encoding and must have a positive value when used with the `char` type.

In common POSIX encodings, these characters are part of the Portable Character Set.

On the other hand, the C++ standard does not prescribe a single source encoding for every environment.

Therefore, it should not be assumed that all compilers necessarily process source files using the same encoding.

Nevertheless, because the three new characters are available in commonly used encodings, they do not introduce a particular problem for standard, portable source files.

For new projects, UTF-8 is a good choice for storing source files because modern development tools widely support it.

### **Impact on Identifiers**

Identifier rules in C++ are independent of the definition of the Basic Character Set.

Consequently, adding `$`, `@`, and the backtick to the Basic Character Set does not directly change the naming rules for variables, functions, classes, or other identifiers.

For example, the following code remains invalid in C++26:

```
int $price = 100;
int user@name = 10;
int `value = 20;
```

Instead, standard naming conventions must continue to follow the grammar for identifiers:

```
int price = 100;
int user_name = 10;
int value = 20;
```

If a particular compiler supports `$` in identifiers, that capability must be treated as a compiler extension.

Consequently, projects targeting compatibility across GCC, Clang, MSVC, and other compilers should not depend on such extensions.

### **Impact on the Preprocessor**

The C++ preprocessor performs several operations before the final syntax analysis of a program, including macro expansion, conditional compilation, and file inclusion.

In the language's lexical model, non-whitespace characters that do not match any other preprocessing token category can be treated as individual preprocessing tokens.

Therefore, adding three characters to the Basic Character Set does not automatically make them new operators or preprocessor directives.

However, they can be used in macro replacement lists and in stringification operations.

For example:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) << '\n';
}
```

In this example, the macros convert the input tokens into strings.

This practical example demonstrates how the addition of these characters can be useful in code generation tools and text processing.

However, macro names must still consist of valid C++ identifiers.

### **Impact on Header Names**

In C++, header names used in directives such as `#include` follow their own lexical rules.

For example:

```
#include <iostream>
#include "config.hpp"
```

Proposal `P2558R2` also addresses the fact that the grammar for header names uses the Translation Character Set.

Consequently, adding new characters to the Basic Character Set interacts with the existing header name rules.

If a project previously used UCNs to represent these characters in header names, it should not assume that the previous behavior will remain unchanged across all compilers.

The interpretation of certain escape-like sequences in header names can be implementation-dependent.

For this reason, using the characters directly in header names, when supported by the operating system and toolchain, is a clearer approach.

## **P1854R4 and Non-encodable Characters**

### **Introduction to P1854R4**

Proposal `P1854R4`, titled *Making non-encodable string literals ill-formed*, was submitted by Corentin Jabot.

Its purpose is to modify the behavior of string and character literals containing characters that cannot be represented in their corresponding literal encodings.

Before this change, some of these cases could be processed as implementation-defined or conditionally-supported behavior.

This situation was potentially dangerous because a compiler could replace an unrepresentable character with another character.

For example, suppose a developer places Japanese text in an ordinary string literal, but the compiler uses a code page that cannot represent Japanese characters.

In such circumstances, some implementations might replace unrepresentable characters with `?`.

This behavior could produce a seemingly valid program while silently changing the original meaning of the text.

Proposal `P1854R4` addresses this situation.

The central principle of the proposal can be summarized as follows:

**If a character cannot be represented in the literal encoding associated with a literal, the program must not silently change the meaning of that character.**

### **Understanding Non-encodable Characters**

A non-encodable character is a character that cannot be represented in the encoding associated with the corresponding literal.

Consider the following example. Assume that the source file is stored using UTF-8 and contains Japanese text:

```
#include <iostream>

int main() {
    const char* message = "こんにちは";

    std::cout << message << '\n';
}
```

The Japanese text can be represented in the source file using UTF-8.

However, if the compiler's ordinary literal encoding cannot represent these characters, converting the text into the required code units becomes problematic.

This is precisely where the distinction between source encoding and literal encoding becomes important.

Using UTF-8 for the source file does not, by itself, guarantee that an ordinary string literal will also use UTF-8.

### **Changes to String Literal Behavior**

In previous standard versions, the behavior of certain ordinary and wide string literals containing non-encodable characters was conditionally-supported.

With the adoption of `P1854R4`, these cases become ill-formed.

In other words, if a character cannot be represented in the literal encoding associated with a string literal, the program is invalid.

For example, the following code may fail to compile in an environment whose execution or literal encoding does not support Japanese text:

```
const char* message = "こんにちは";
```

The exact behavior of this example depends on the environment's literal encoding. Therefore, its validity cannot be determined solely from the source file's encoding.

For portable Unicode text representation, using a UTF-8 string literal is a better choice:

```
#include <iostream>

int main() {
    const char8_t* message = u8"こんにちは";

    std::cout << "UTF-8 text is available.\n";
}
```

In this example, the `u8` prefix ensures that the literal uses UTF-8 encoding.

The element type of this literal is `char8_t` in C++20 and later.

Note that `std::cout` does not directly provide a general-purpose interface for printing `char8_t` strings. To send UTF-8 text to a byte-oriented output stream, the data must be handled through an appropriate API while taking the destination environment's encoding into account.

### **Changes to Character Literal Behavior**

Proposal `P1854R4` also modifies the behavior of non-encodable character literals.

For example:

```
char value = 'é';
```

If `é` cannot be represented as a code unit in the ordinary literal encoding, this character literal is invalid.

This is particularly important in environments whose encoding differs from UTF-8.

To represent Unicode characters precisely, the literal type should be selected according to the required encoding.

For example:

```
char8_t utf8Character = u8'é';
char16_t utf16Character = u'é';
char32_t utf32Character = U'é';
```

These examples use different prefixes to specify the encoding.

However, choosing a character type depends on the actual requirements of the application. A character literal should not be assumed to correspond to a single grapheme or a single character as perceived by the user.

### **Understanding Multi-character Literals**

Another important subject addressed by `P1854R4` is the restrictions on multi-character literals.

C++ has historically allowed literals such as the following:

```
int value = 'abcd';
```

These are called multi-character literals.

Their values are implementation-defined, and they should not be used to represent strings or store text.

One important problem is the visual ambiguity between a character literal and a multi-character literal.

For example, a single grapheme may consist of multiple code points. Consequently, something that appears visually as one character may require multiple code units at the encoding level.

Proposal `P1854R4` requires each character in a multi-character literal to be representable as a single code unit in the ordinary literal encoding.

Therefore, multi-character literals containing a character that requires multiple code units are ill-formed.

For example:

```
int first = 'ab';

// This may be ill-formed when é requires multiple code units.
int second = 'é';
```

In this example, the validity of the second literal depends on the encoding used by the environment.

If `é` requires multiple code units, the program is ill-formed.

By contrast, the first literal may still be valid under this particular restriction. However, its value remains implementation-defined, and using it to represent text is not recommended.

**Important:** `P1854R4` does not eliminate all multi-character literals. It introduces a specific requirement that each constituent character must be encodable as a single code unit.

### **Differences Between P1854R4 and P2558R2**

Both proposals concern character sets, but they have different objectives.

| Feature                      | P2558R2                                        | P1854R4                                          |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------------ |
| Primary objective            | Expand the Basic Character Set                 | Correct the behavior of non-encodable characters |
| Main change                  | Add three characters                           | Make non-encodable literals ill-formed           |
| Impact on identifiers        | No direct change                               | No direct change                                 |
| Impact on string literals    | Enables the use of three new characters        | Introduces encoding restrictions                 |
| Impact on character literals | Enables the use of three new characters        | Introduces encoding restrictions                 |
| Impact on the preprocessor   | Recognizes the new characters                  | Addresses issues involving literals              |
| Main goal                    | Improve compatibility with common environments | Prevent silent changes to text meaning           |

Together, these proposals improve the text-processing model in C++.

## **Practical Examples in C++26**

### **Using the New Characters in Literals**

The simplest application of the `P2558R2` changes is using the three new characters directly in string and character literals.

```
#include <iostream>

int main() {
    char dollar = '$';
    char at = '@';
    char backtick = '`';

    const char* message = "Price: $100, email: user@example.com";

    std::cout << dollar << '\n';
    std::cout << at << '\n';
    std::cout << backtick << '\n';
    std::cout << message << '\n';
}
```

In this example, all three characters are used directly in the source code without requiring UCNs or escape sequences.

### **Using Backtick in Raw String Literals**

One interesting application of this change is using a backtick in a custom raw string literal delimiter.

For example:

```
#include <iostream>

int main() {
    const char* text = R"`tag(This is a raw string.)`tag";

    std::cout << text << '\n';
}
```

In this example:

- `R"` begins the raw string literal.
- `` `tag `` is a custom delimiter.
- `(` marks the beginning of the string content.
- `)` followed by `` `tag" `` marks the end of the raw string literal.

This capability can be useful for automatic text generation, template processing, and constructing text containing special characters.

However, custom delimiters must follow the standard's restrictions. For example, their maximum length is 16 characters, and they cannot contain whitespace, parentheses, or backslashes.

### **Defining Macros and Using Stringification**

In the preprocessor, macros can be used to convert tokens into strings.

For example:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) << '\n';
}
```

Program output:

```
@
$
`
```

In this example, `STRINGIFY` uses two stages of macro expansion to convert the input token into a string.

The two macros are necessary because the outer macro first expands its argument, after which the inner macro performs stringification.

This technique is useful in code generation, debugging tools, and automatic text generation.

### **Using the New Characters in Macro Replacement Lists**

The new characters can also appear in macro replacement lists.

```
#include <iostream>

#define SPECIAL_SYMBOLS @ $ `

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    std::cout << STRINGIFY(SPECIAL_SYMBOLS) << '\n';
}
```

In this example, the `SPECIAL_SYMBOLS` macro is expanded first, and the resulting tokens are then converted into a string.

This demonstrates how the new characters can participate in preprocessing operations even though they are not standard identifiers or operators.

### **Using UCNs in String Literals**

Although direct use of the new characters is now possible, using UCNs inside literals remains valid.

```
#include <iostream>

int main() {
    const char* at = "\u0040";
    const char* dollar = "\u0024";
    const char* backtick = "\u0060";

    std::cout << at << '\n';
    std::cout << dollar << '\n';
    std::cout << backtick << '\n';
}
```

This approach can be useful when source code needs to be independent of the direct representation of certain characters or when source code is generated automatically.

However, for the three characters discussed here, direct representation is generally more readable.

### **Using UTF-8 for Unicode Text**

When storing Unicode text that may not be representable in the environment's ordinary encoding, using a UTF-8 string literal is an appropriate choice.

```
#include <string_view>

int main() {
    constexpr std::u8string_view message = u8"سلام، دنیا!";

    static_assert(!message.empty());
}
```

In this example, `std::u8string_view` provides a view of a UTF-8 string.

This type was introduced in C++20 and differs from `std::string_view` because its character type is `char8_t`.

## **Compatibility and Portability**

### **Problems with Existing Code**

Before C++26, the three characters `$`, `@`, and the backtick were not part of the standard Basic Character Set.

Nevertheless, many compilers accepted them in source code.

This was particularly important for projects targeting multiple compilers or toolchains.

For example, a project might compile successfully with one compiler but fail with another because of lexical or source representation restrictions.

Adding these characters to the basic set resolves one source of such incompatibility.

However, two separate issues must be distinguished:

- Accepting a character as a member of the Basic Character Set.
- Accepting a particular syntax that uses that character.

For example, even if a compiler recognizes `$` as a basic character, this does not mean that it supports `$` in identifiers.

### **Compiler Compatibility**

Support for C++26 is being implemented progressively across different compilers and toolchains.

When migrating to C++26, simply enabling the new standard mode is not sufficient.

The following aspects should also be checked:

- Compiler version.
- Level of C++26 feature implementation.
- Support status for `P2558R2`.
- Support status for `P1854R4`.
- Source encoding used by the build system.
- Literal encoding and locale settings.
- Preprocessor behavior.
- Warning and error configuration.

For example, common compiler commands may include:

```
g++ -std=c++2c main.cpp -o app
```

```
clang++ -std=c++2c main.cpp -o app
```

```
cl /std:c++latest main.cpp
```

It is important to understand that enabling C++26 mode does not guarantee that every feature of the standard has been implemented in the compiler version being used.

Also, `-std=c++2c` and `/std:c++latest` are compiler options, not part of the language's standard syntax.

### **Feature-test Macros**

Some C++ standard features provide feature-test macros that allow programs to check compiler support during preprocessing.

However, developers should not expect dedicated feature-test macros for the two proposals discussed here.

Proposal `P1854R4` does not introduce a new feature-test macro because the change does not represent a runtime-detectable capability from the program's perspective.

Similarly, developers should not assume that `P2558R2` provides a dedicated macro for detecting support.

The practical approach is to test compilation using a small example and verify the compiler's actual support.

### **Interaction with Build Systems**

Character set support is not limited to the compiler.

In large projects, tools such as CMake, Ninja, Make, IDEs, and source generators also participate in source code processing.

For example, a compiler may support backticks, but an older code generator may fail to preserve them correctly when generating source files.

Therefore, when upgrading a project to C++26, the following aspects should also be reviewed:

- Encoding of generated files.
- How source files are stored in Git.
- Encoding used by the IDE.
- Macro processing in static analysis tools.
- Syntax highlighter compatibility.
- Code formatting tools.
- Documentation generation tools.

For cross-platform projects, consistently using UTF-8 for source files and development tools can reduce many encoding-related problems.

## **Limitations and Common Mistakes**

### **Confusing the Basic Character Set with the Identifier Character Set**

One of the most common mistakes is assuming that adding a character to the Basic Character Set automatically makes it valid in identifiers.

This assumption is incorrect.

Identifier rules are defined independently in the C++ standard.

Therefore, `$value` and `user@name` do not become standard C++ identifiers merely because of the C++26 changes.

### **Confusing Source Encoding with Literal Encoding**

Another common mistake is assuming that source encoding and literal encoding are identical.

For example, storing a source file using UTF-8 does not necessarily mean that all ordinary string literals are also encoded using UTF-8.

To control the encoding of a string literal, the appropriate prefix should be used.

For example:

| Literal    | Encoding                  |
| ---------- | ------------------------- |
| `"text"`   | Ordinary Literal Encoding |
| `L"text"`  | Wide Literal Encoding     |
| `u8"text"` | UTF-8                     |
| `u"text"`  | UTF-16                    |
| `U"text"`  | UTF-32                    |

Since C++20, the element type of a `u8` string literal is `char8_t`.

### **Using Non-encodable Characters in Ordinary Literals**

If program text contains a character that cannot be represented in the ordinary literal encoding, developers should not rely on automatic replacement by the compiler.

Proposal `P1854R4` makes such literals ill-formed.

For Unicode text, using UTF-8 string literals is generally a safer choice.

### **Depending on Compiler Extensions**

Some compilers support features beyond the C++ standard.

For example, using `$` in an identifier may be accepted by a particular compiler.

However, this should not be considered a standard C++26 feature.

When developing portable libraries or applications, compiler-specific extensions should generally be avoided unless the dependency is intentional and documented.

### **Incorrect Use of Multi-character Literals**

Multi-character literals such as `'abcd'` are not suitable for storing strings.

Their values are implementation-defined, and their behavior may differ across compilers and architectures.

Use string literals or standard library containers to store multiple characters.

### **Assuming Uniform Support Across All Tools**

The primary compiler used by a project may support C++26, while other tools still rely on older parsers.

This can cause errors in IDEs, static analyzers, or code formatters.

Therefore, compatibility should be evaluated across the entire toolchain.

## **Practical Migration Guide for C++26**

For projects planning to adopt the new features, the following recommendations are useful:

- First, check the compiler version and its actual level of C++26 support.
- Prefer saving source files using UTF-8.
- Test the use of `$`, `@`, and backticks in literals with small examples.
- Use UTF-8 literals for Unicode text.
- Avoid using these characters in identifiers unless you explicitly understand the compiler extensions involved.
- Review and fix existing code that relies on non-encodable literals.
- Remove non-encodable multi-character literals from the codebase.
- Check compatibility with the preprocessor, IDE, and supporting tools.
- Run compilation tests across all supported compilers in CI for multi-compiler projects.

### **A Compatibility Test**

A small standalone file can be created to test the compiler's support for the required functionality:

```
#include <iostream>

#define STRINGIFY_IMPL(x) #x
#define STRINGIFY(x) STRINGIFY_IMPL(x)

int main() {
    char dollar = '$';
    char at = '@';
    char backtick = '`';

    const char* raw = R"`tag(Hello from C++26!)`tag";

    std::cout << dollar << '\n';
    std::cout << at << '\n';
    std::cout << backtick << '\n';

    std::cout << STRINGIFY(@) << '\n';
    std::cout << STRINGIFY($) << '\n';
    std::cout << STRINGIFY(`) << '\n';

    std::cout << raw << '\n';
}
```

This example tests several important capabilities in a single standalone program:

- Using the new characters in character literals.
- Using backticks in raw string delimiters.
- Using the new characters in the preprocessor.
- Converting tokens into strings through stringification.

Note that this test does not replace a comprehensive evaluation of `P1854R4` support. Separate tests involving different encodings are necessary for that purpose.

## **References and Standard Documentation**

The official WG21 proposals and documentation concerning character sets and literal encoding are the primary sources for further technical investigation.

### **WG21 Proposals**

- [**P2558R2 – Add @, $, and \` to the basic character set**](https://www.open-std.org/jtc1/sc22/WG21/docs/papers/2023/p2558r2.html?utm_source=chatgpt.com)

  The official proposal for adding `$`, `@`, and the backtick to the C++ Basic Character Set in C++26.
- [**P1854R4 – Making non-encodable string literals ill-formed**](https://wg21.link/p1854r4?utm_source=chatgpt.com)

  The official proposal for changing the behavior of non-encodable character and string literals and introducing restrictions on multi-character literals.

### **Additional Resources**

- [cppreference – Character literals](https://en.cppreference.com/w/cpp/language/character_literal?utm_source=chatgpt.com)
- [cppreference – String literals](https://en.cppreference.com/w/cpp/language/string_literal?utm_source=chatgpt.com)
- [cppreference – Translation phases](https://en.cppreference.com/w/cpp/language/translation_phases?utm_source=chatgpt.com)
- [WG21 – C++ Standardization Papers](https://www.open-std.org/jtc1/sc22/WG21/docs/papers/?utm_source=chatgpt.com)

## **Summary**

The character set changes in C++26 are part of an effort to improve the consistency of the language's lexical model and the portability of programs.

Proposal `P2558R2` adds three characters—`$`, `@`, and the backtick—to the Basic Character Set. This change enables their standard use in source code, literals, and raw string delimiters, but does not modify identifier rules or introduce new operator syntax.

On the other hand, proposal `P1854R4` makes literals containing non-encodable characters ill-formed. This prevents silent changes to text and provides more predictable behavior across compiler implementations.

The most important points C++ developers should remember are:

- The Basic Character Set is not the same as the Identifier Character Set.
- Source Encoding and Literal Encoding are separate concepts.
- Using `$`, `@`, and the backtick in identifiers does not become valid merely because they have been added to the Basic Character Set.
- UTF-8 string literals are a suitable choice for storing Unicode text.
- Non-encodable literals should not rely on compiler-dependent behavior.
- Actual C++26 support must be verified across the entire toolchain.

Overall, although these changes introduce relatively few new characters and no major new syntax, they are significant from the perspectives of standardization, translation clarity, and source code portability.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>