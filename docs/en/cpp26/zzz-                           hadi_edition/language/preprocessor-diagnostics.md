<div align="center">

[🇺🇸 English](./preprocessor-diagnostics.md) | [🇮🇷 فارسی](../../fa/cpp26/preprocessor-diagnostics.md)

</div>

---

# **Preprocessor Diagnostics in C++26**

## **Introduction**

One of the important stages in the C++ translation process is **Preprocessing**. During this stage, before the code enters the main Parsing and Semantic Analysis stages, Preprocessor directives are processed, Macros are expanded, Header files are incorporated into the translation unit, and inactive sections of code are removed through Conditional Compilation.

Although the Preprocessor may appear to be a relatively independent part of the translation process, errors related to it can directly affect subsequent compilation stages. For example, an incorrectly defined Macro may expand into invalid tokens or generate code that does not conform to the rules of the C++ language.

One historical problem with the Preprocessor was that, under certain circumstances, the Standard used the term Undefined Behavior—a term primarily associated with describing program behavior at runtime. This made the status of some invalid compile-time constructs insufficiently clear and allowed different implementations to behave differently.

The standardization proposal **P2843R3 – Preprocessing is never undefined** was introduced to address this situation and became part of the C++26 changes.

In addition to revising the terminology used by the Standard, this proposal classifies many invalid Preprocessor constructs more explicitly and, in numerous cases, makes diagnosing errors mandatory for Compilers.

An important point is that P2843R3 does not introduce a new system for formatting error messages or require Macro expansion Stack Traces. Its primary focus is to clarify the standard status of invalid constructs, eliminate ambiguities, and establish diagnostic requirements for specific cases.

This document examines the changes related to this topic, their effects on real-world code, differences in Compiler behavior, and practical Debugging techniques.

## **Understanding Preprocessor Diagnostics**

### **The Preprocessor's Place in the Translation Process**

To better understand the importance of Preprocessor diagnostics, it is first necessary to understand where the Preprocessor fits into the Translation Phases.

During C++ translation, source code is processed through several stages. Some of the most important include:

- **Lexical Processing:** Converting input into tokens and processing basic textual structures.
- **Preprocessing:** Processing Directives, expanding Macros, and managing Conditional Inclusion.
- **Parsing:** Checking the syntactic structure of the generated code.
- **Semantic Analysis:** Checking concepts such as Type Compatibility, Name Lookup, and semantic rules.
- **Code Generation:** Producing machine code or an intermediate representation.

At a high level, the process can be represented as follows:

**Source Code**

C++ and Header files

**Lexical Processing & Preprocessing**

Macro Expansion, Directives, and Includes

**Parsing**

Grammar and Syntax checking

**Semantic Analysis**

Semantic and type checking

**Code Generation**

These stages are conceptually distinct, but Compilers may combine some operations in their internal implementations.

For example, an error introduced during Macro Expansion is not necessarily a Syntax Error in the C++ language Grammar.

### **Differences Between Preprocessing Errors and Parsing Errors**

Distinguishing between these two categories of errors is essential for effective Debugging.

**Preprocessing errors** occur when Preprocessor constructs are invalid or Macro processing cannot produce the required valid tokens.

Examples include:

- Incorrect use of `#` in a Macro Replacement List.
- Producing an invalid token with `##`.
- Supplying an incorrect number of Macro arguments.
- Incorrect use of `defined`.
- Producing an invalid structure for `#include`.

By contrast, **Parsing errors** occur when the Preprocessor has successfully produced output, but that output does not conform to the C++ language Grammar.

For example:

```cpp
#define DECLARE_VALUE int value =

DECLARE_VALUE
```

After Preprocessing, the equivalent code is:

```cpp
int value =
```

In this example, the Macro expands successfully, but its output is an incomplete Declaration.

Therefore, the underlying error is related to Parsing, not Macro Expansion.

This distinction helps developers identify the stage at which an error occurs instead of investigating every Macro indiscriminately.

### **Understanding Undefined Behavior in the Preprocessor**

In older versions of the Standard, some invalid Preprocessor constructs were classified as Undefined Behavior.

This design was conceptually problematic.

Undefined Behavior generally refers to a program that is valid according to the language rules but whose runtime behavior is not guaranteed under certain conditions.

For example, accessing memory through an invalid Pointer can result in Undefined Behavior.

However, the Preprocessor operates during translation, before a program exists to be executed.

Consequently, using Undefined Behavior to describe invalid constructs at this stage did not establish a clear distinction between compile-time errors and runtime behavior.

P2843R3 addresses this situation.

Under the proposal's approach, the relevant cases are classified using more appropriate categories:

- **Well-formed:** The construct is valid according to the Standard.
- **Ill-formed, no diagnostic required (IFNDR):** The program is invalid, but the Standard does not require the Compiler to report an error.
- **Ill-formed:** The program is invalid, and, unless a specific exception applies, the Compiler is required to issue a Diagnostic.

This distinction is one of the most important foundations for understanding the changes introduced by P2843R3.

## **Introducing the P2843R3 Standardization Proposal**

### **The Proposal's Main Objective**

The proposal [P2843R3 – Preprocessing is never undefined](https://www.open-std.org/Jtc1/sc22/wg21/docs/papers/2025/p2843r3.pdf?utm_source=chatgpt.com#page=1) was authored by Alisdair Meredith.

Its full title is:

**Preprocessing is never undefined — Replacing compile-time UB with IFNDR, and then diagnosing**

The proposal's primary objective is to review the cases in which Undefined Behavior is used in the specifications for the Preprocessor and Lexer.

The proposal follows two main approaches:

- Replacing Undefined Behavior with more appropriate classifications, particularly Ill-formed, no diagnostic required.
- Reexamining invalid constructs and converting many of them into errors that Compilers are required to diagnose.

In some cases, existing Compiler behavior is also accepted as valid rather than requiring an error diagnostic.

Therefore, this proposal is not merely a terminology change; it also makes parts of the Preprocessor rules more precise.

### **Problems Addressed by the Proposal**

Before these changes, some invalid constructs could be accepted by Compilers without any error being reported.

Another problem was that different Compilers could produce different results for the same construct.

For example, with Token Pasting using `##`, one Compiler might issue an error while another might process the output differently.

These differences are particularly significant for projects that rely on complex Macros.

P2843R3 aims to clarify:

- Which constructs must be valid.
- Which constructs must be considered invalid.
- Which cases require a Diagnostic.
- Which cases permit a particular behavior to be accepted as an Extension.
- Which behaviors must be explicitly defined by the Standard.

### **Scope of the Changes**

The proposal examines several important areas of the Preprocessor and Lexer:

| Topic             | Main change or decision                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `defined`         | Revises usage rules and establishes the status of invalid cases.                            |
| Macro Arguments   | Makes Preprocessor Directives within Macro argument lists invalid.                          |
| `#include`        | Clarifies the status of Directives that do not form valid structures after Macro Expansion. |
| `#`               | Establishes the status of invalid Stringizing operations.                                   |
| `##`              | Requires invalid Token Pasting to be diagnosed.                                             |
| Predefined Macros | Clarifies the status of redefining and undefining predefined Macros.                        |
| `#line`           | Clarifies the range and validity of arguments.                                              |
| Keyword Macros    | Prohibits defining and undefining Macros whose names are Keywords.                          |
| Comments          | Revises the rules for certain Whitespace characters in Comments.                            |

An important point is that not all the cases listed above have the same diagnostic requirements. Some become IFNDR, while others become Ill-formed with a requirement to diagnose the error.

## **Examining Important Preprocessor Changes**

### **Examining the&#x20;**`defined`**&#x20;Operator**

The `defined` operator is used to check whether a Macro has been defined during Conditional Compilation.

It is commonly used in `#if` and `#elif` Directives.

Its two standard forms are:

```cpp
#define FEATURE_ENABLED

#if defined(FEATURE_ENABLED)
    int feature = 1;
#endif
```

And:

```cpp
#define FEATURE_ENABLED

#if defined FEATURE_ENABLED
    int feature = 1;
#endif
```

Both forms are valid.

However, in older versions of the Standard, certain incorrect uses of `defined` were considered Undefined Behavior under specific circumstances.

P2843R3 revisits these cases.

#### **Invalid Uses of&#x20;**`defined`

Consider the following example:

```cpp
#if defined 1
#endif
```

In this example, the `defined` operator must receive the name of a Macro, but it is given a number instead of an Identifier.

Other invalid examples include:

```cpp
#if defined
#endif

#if defined +FEATURE
#endif

#if defined ()
#endif

#if defined (1)
#endif
```

These constructs do not conform to the Grammar of the `defined` operator.

Under the P2843R3 approach, incorrect uses of this operator are classified as Ill-formed, and diagnosing these cases is mandatory.

#### **Producing&#x20;**`defined`**&#x20;Through Macro Expansion**

One interesting topic in this proposal concerns Macros that expand to `defined`.

For example:

```cpp
#define IS_DEFINED defined
#define FEATURE

#if IS_DEFINED(FEATURE)
    int feature = 1;
#endif
```

In older versions of the Standard, producing the `defined` operator as a result of Macro Expansion was associated with Undefined Behavior.

However, major Compilers generally supported this construct.

P2843R3 accepts this existing behavior as valid.

This decision is significant because, rather than forcing Compilers to change common behavior, it aligns the Standard's specifications with their practical implementations.

However, accepting this behavior does not mean that every form of using `defined` is valid.

The important distinction is between:

- Producing `defined` through Macro Expansion, which is accepted under the new approach.
- Incorrectly using the operator's own Syntax, which remains Ill-formed.

### **Examining Directives in Macro Arguments**

One important case addressed by P2843R3 is the use of a Preprocessing Directive inside the argument list of a Function-like Macro.

For example:

```cpp
#define DECLARE_VALUE(type, name) type name;

DECLARE_VALUE(
#if defined(USE_LONG)
    long
#else
    int
#endif
    , value
)
```

At first glance, it might seem that Conditional Compilation could be used to determine the Macro argument's type.

However, this construct is incompatible with the Preprocessor rules.

A Macro argument list is a defined sequence of Preprocessing Tokens, and placing Directives such as `#if` and `#else` inside it conflicts with the rules governing Macro Invocation.

In older versions of the Standard, such constructs were classified as Undefined Behavior.

P2843R3 classifies these constructs as Ill-formed and requires them to be diagnosed.

#### **The Correct Alternative**

The appropriate solution is to place Conditional Compilation outside the Macro Invocation.

```cpp
#define DECLARE_VALUE(type, name) type name;

#if defined(USE_LONG)
DECLARE_VALUE(long, value)
#else
DECLARE_VALUE(int, value)
#endif
```

This construct conforms to the Preprocessor rules.

It also improves code readability and maintainability.

#### **Using Include Directives in Macro Arguments**

Another example of this problem is placing `#include` inside a Macro argument list.

```cpp
#define DECLARE_VALUE(type, name) type name;

DECLARE_VALUE(
#include "arguments.inc"
)
```

This approach should not be considered a portable technique for constructing Macro arguments.

P2843R3 establishes specific restrictions on Directives in Macro argument lists.

Under the proposal, using a Directive in this context is Ill-formed.

The appropriate solution is to move the required content to the Macro Invocation site or use Conditional Compilation at the appropriate level.

### **Examining the Stringizing Operator&#x20;**`#`

The `#` operator converts a Macro argument into a String Literal.

For example:

```cpp
#define STRINGIFY(value) #value

const char* text = STRINGIFY(Hello World);
```

The Preprocessor output will be approximately:

```cpp
const char* text = "Hello World";
```

This feature is useful for generating textual messages, recording Identifier names, and implementing certain generic Macros.

However, incorrect use of `#` can result in an invalid String Literal.

For example:

```cpp
#define STRINGIFY(value) #value

const char* text = STRINGIFY("hello);
```

The argument to this Macro contains an incomplete String Literal.

In such circumstances, Stringizing may produce a token that does not conform to the rules for valid String Literals.

P2843R3 examines the status of these constructs.

In the proposal, producing an invalid String Literal is classified as Ill-formed, no diagnostic required.

Therefore, it should not be assumed that this proposal requires an error to be reported for every invalid Stringizing case.

#### **Notes on Escape Characters**

During Stringizing, the `"` and `\` characters must be processed according to the Standard's rules.

P2843R3 also proposes changes to how Newline characters are processed when Stringizing the contents of a Raw String Literal.

This matters because converting raw text into a String Literal must produce output that conforms to the language's Lexical rules.

### **Examining the Token Pasting Operator&#x20;**`##`

The `##` operator concatenates two Preprocessing Tokens.

This feature is commonly used to generate new Identifiers and create generic Macros.

For example:

```cpp
#define CONCAT(a, b) a##b

int CONCAT(my, Value) = 42;
```

The Preprocessor output is:

```cpp
int myValue = 42;
```

In this example, concatenating `my` and `Value` produces a valid Identifier.

However, problems arise when concatenating two Tokens produces an invalid result.

#### **Producing an Invalid Preprocessing Token**

Consider the following example:

```cpp
#define CONCAT(a, b) a##b

#define MINUS -
#define WORD word

int main() {
    int value = CONCAT(MINUS, WORD);
}
```

The Token Pasting operation produces a result equivalent to `-word`.

However, `-word` is not a valid Preprocessing Token.

In older versions of the Standard, the status of this construct was Undefined Behavior.

P2843R3 classifies this situation as Ill-formed and requires the error to be diagnosed.

This change has significant practical implications.

It is no longer possible to rely on a Compiler's accidental acceptance of such a construct as portable behavior.

#### **Differences Between Token Pasting and Producing Invalid Syntax**

It is important to distinguish between two situations.

In the first situation, `##` produces an invalid Preprocessing Token.

In the second, Token concatenation produces a valid Preprocessing Token, but the resulting output is invalid according to the C++ language Grammar.

For example:

```cpp
#define CONCAT(a, b) a##b

int main() {
    int value = CONCAT(123, 456);
}
```

In this example, the resulting Token is `123456`, which is a valid Preprocessing Number.

However, using it as a variable name in a Declaration is invalid.

Therefore, this problem concerns the language Syntax, not the validity of the Token Pasting operation itself.

#### **Using Two-Stage Macros**

A common pattern for Token Pasting is to use two Macros.

```cpp
#define CONCAT_IMPL(a, b) a##b
#define CONCAT(a, b) CONCAT_IMPL(a, b)

#define PREFIX value
#define NAME field

int CONCAT(PREFIX, NAME) = 42;
```

The outer Macro first expands its arguments, and then the inner Macro performs the Token Pasting operation.

As a result, the final Identifier is generated as `valuefield`.

This technique is useful for controlling Macro Expansion, but it is important to remember that `##` remains subject to the Token Pasting rules.

Using two Macro stages does not, by itself, guarantee that the resulting Token will be valid.

### **Examining Predefined Macros**

Predefined Macros are Macros provided by the Compiler or the Standard to expose information about the translation environment.

Common examples include:

```cpp
__cplusplus
__FILE__
__LINE__
__DATE__
__TIME__
```

For example:

```cpp
#include <iostream>

int main() {
    std::cout << __FILE__ << '\n';
    std::cout << __LINE__ << '\n';
    std::cout << __cplusplus << '\n';
}
```

These Macros are useful for obtaining information about the file, line number, and language version.

However, modifying their definitions can lead to unreliable behavior.

#### **Redefining Predefined Macros**

For example:

```cpp
#define __cplusplus 12345678L

int main() {
    return 0;
}
```

This is not permitted.

Similarly, removing predefined Macros with `#undef` is subject to restrictions imposed by the Standard.

P2843R3 specifies that redefining or undefining standard Predefined Macros must, in the relevant cases, be treated as Ill-formed with a requirement to diagnose the error.

However, it is important to note that the set of Predefined Macros and the specific rules governing them are not uniform.

For example, some translation-time Macros, such as `__DATE__` and `__TIME__`, have different treatment in the proposal from Macros such as `__cplusplus`.

Therefore, not all Predefined Macros should be placed into a single category without considering their individual rules.

### **Examining Keywords Used as Macro Names**

In C++, certain Identifiers have special meanings in the language Grammar.

These Identifiers include Keywords such as:

```cpp
class
struct
if
else
return
template
constexpr
```

Defining a Macro with the name of a Keyword can cause unexpected changes to the Preprocessor output.

For example:

```cpp
#define class struct

class Example {
};
```

In this example, the word `class` is replaced with `struct` before the code reaches the Parser.

This approach does not conform to the Standard's rules.

P2843R3 introduces a prohibition against defining and undefining Macros whose names are Keywords into the Preprocessor specifications.

This restriction also applies to certain Identifiers with special meanings and Attribute Tokens.

There is a specific exception for the names `likely` and `unlikely` when used as Function-like Macros.

An important point is that this prohibition applies to Macros whose names lexically match Keyword names.

Simply using an ordinary Identifier that has a special meaning in a particular Context does not necessarily mean that all Macros with the same name are prohibited. The precise rules for the Identifier in question must be examined.

### **Examining the&#x20;**`#line`**&#x20;Directive**

The `#line` Directive is used to change line-number and file-name information for the remainder of a Translation Unit.

For example:

```cpp
#line 100 "generated.cpp"

int main() {
    return 0;
}
```

For subsequent code, the Compiler uses the Source Location information specified by this Directive.

This feature is commonly used in Code Generators, code-generation tools, and Source Mapping systems.

However, the arguments to `#line` must conform to the Standard's rules.

For example, the numeric value must be within the permitted range.

P2843R3 specifies that zero and values greater than `2147483647` are invalid in the relevant cases for this Directive.

Furthermore, the Macro-expanded form of a `#line` Directive must conform to the permitted structures after Macro replacement.

Therefore, using `#line` to generate arbitrary information without respecting the Standard's restrictions is not reliable.

## **Examining Other Related Changes**

### **Comment Handling**

One topic examined in P2843R3 concerns Comments that begin with `//`.

In some older versions of the Standard's specifications, the presence of Form Feed and Vertical Tab characters in line Comments could, under certain circumstances, result in an IFNDR program.

The new proposal removes this restriction.

Consequently, the presence of these characters alone does not make a Comment invalid.

This change primarily improves the language specifications and generally has no direct effect on everyday code.

### **Reserved Identifier Handling**

C++ reserves certain Identifiers for internal use by the Compiler and the Standard implementation.

For example:

```cpp
__internal_name
_ReservedName
```

Using these naming patterns in user code may conflict with the rules for Reserved Identifiers.

P2843R3 examines whether using these names should be converted into a diagnosable error.

An important conclusion is that Identifiers reserved by the implementation may remain in the Ill-formed, no diagnostic required category.

The reason for this decision is to avoid breaking large amounts of existing code.

Therefore, it should not be assumed that P2843R3 requires diagnostics for every Reserved Identifier.

## **Understanding Diagnostic Categories in C++26**

### **Differences Between Error, Warning, and Note**

To better understand Compiler output, it is important to distinguish between different types of Diagnostics.

**Error** indicates a serious problem during translation that usually prevents compilation from completing.

**Warning** identifies a suspicious construct, nonstandard behavior, or a potential problem.

**Note** generally provides additional information about the location of a Macro definition, invocation, or expansion.

For example, when a Macro error occurs, the Compiler may first report the Macro invocation site and then use several Notes to identify the Macro definition and the location of the problematic Token Pasting operation.

This information is particularly valuable when Debugging complex code.

### **Understanding Ill-formed, no diagnostic required**

One of the most important concepts related to P2843R3 is IFNDR.

This term refers to a program that is invalid according to the Standard, but for which the Compiler is not required to detect and report an error.

As a result, a program accepted by one Compiler may produce an error when compiled by another.

An important point is that a Compiler's acceptance of such a program does not make the program valid.

Developers should not rely on behavior observed in a particular implementation.

### **Differences Between Ill-formed and IFNDR**

The primary difference between these two categories is whether the Compiler is required to issue a Diagnostic.

| Status      | Program validity | Diagnostic requirement                              |
| ----------- | ---------------- | --------------------------------------------------- |
| Well-formed | Valid            | There is no general requirement to report an error. |
| Ill-formed  | Invalid          | Generally required.                                 |
| IFNDR       | Invalid          | Not required.                                       |

When the Standard classifies a construct as Ill-formed, a Compiler may accept it as an Extension, but it must issue an appropriate Diagnostic.

This is an important mechanism for maintaining compatibility with legacy code.

## **Practical Debugging of Macro-heavy Code**

Codebases that use many Macros are generally more difficult to Debug than ordinary code.

The main reason is that the Compiler ultimately processes code that may differ significantly from the original Source Code.

For example, a Macro may invoke several other Macros, generate new Identifiers, and conditionally insert sections of code into the output.

For this reason, inspecting the source line where the Compiler reports an error is not always sufficient.

### **Inspecting Preprocessor Output**

One of the most effective Debugging techniques is to inspect the Preprocessor output.

This makes it possible to determine exactly what the Macros have expanded into.

With GCC and Clang, the following option can be used:

```bash
g++ -std=c++26 -E main.cpp -o main.i
```

Or:

```bash
clang++ -std=c++26 -E main.cpp -o main.i
```

The `-E` option instructs the Compiler to perform Preprocessing and display its output.

This output is useful for examining:

- Expanded Macros.
- Conditional Compilation.
- Header inclusion order.
- Final Macro definitions.
- Code generated by multi-stage Macros.

However, if an error occurs during Preprocessing itself, the Compiler may be unable to produce complete output.

### **Inspecting Macro Definitions**

In large projects, a Macro may sometimes be defined in several Headers or unexpectedly redefined.

The `-dM` option in GCC and Clang can be used to inspect Macro definitions:

```bash
g++ -std=c++26 -E -dM main.cpp
```

This option provides a list of Macros defined after Preprocessing.

To inspect the Macros associated with a particular Header, a small test file can also be created:

```cpp
#include "config.hpp"

#ifdef ENABLE_FEATURE
#define FEATURE_STATUS 1
#else
#define FEATURE_STATUS 0
#endif
```

This approach helps determine whether the expected Macro is actually defined.

### **Using Output with Line Information**

GCC and Clang provide Preprocessor options for examining information about included files and their inclusion locations.

For example:

```bash
g++ -std=c++26 -E -H main.cpp
```

The `-H` option displays the Header Inclusion structure.

This feature is useful when a Macro is defined in another Header and locating its original definition is difficult.

### **Narrowing Down the Scope of an Error**

When working with Macro-heavy code, it is better to create the smallest reproducible example rather than investigate the entire project immediately.

The following steps can be used:

- Remove unnecessary Headers.
- Eliminate unrelated Macros.
- Place the problematic Macro invocation in a separate file.
- Inspect the Preprocessor output.
- Test the same example with different Compiler versions.

This approach helps determine whether the problem originates from the Macro definition, Expansion order, Token Pasting, or Parsing of the generated output.

## **Practical Examples of Error Detection**

### **Example: Detecting an Invalid Number of Macro Arguments**

In a Function-like Macro, the number of arguments must match the Macro definition.

```cpp
#define ADD(a, b) ((a) + (b))

int main() {
    int result = ADD(10);
}
```

In this example, the Macro requires two arguments but receives only one.

The Compiler must diagnose this construct.

A corrected version is:

```cpp
#define ADD(a, b) ((a) + (b))

int main() {
    int result = ADD(10, 20);
}
```

An important point is that the number of arguments is determined by the Commas at the appropriate nesting level.

For example:

```cpp
#define PROCESS(value) value

int result = PROCESS((10, 20));
```

In this example, the Comma inside the inner parentheses does not create a second argument.

### **Example: Detecting an Error in Conditional Inclusion**

Consider the following example:

```cpp
#define FEATURE_NAME 123

#if defined(FEATURE_NAME)
    int feature = 1;
#endif
```

This construct is valid.

However, the following example is invalid:

```cpp
#if defined 123
    int feature = 1;
#endif
```

In this case, the argument to `defined` is not a valid Identifier.

P2843R3 classifies this category of incorrect usage as Ill-formed.

### **Example: Detecting an Error in Macro Expansion**

For example:

```cpp
#define CREATE_NAME(a, b) a##b

#define PREFIX -
#define SUFFIX value

int CREATE_NAME(PREFIX, SUFFIX) = 10;
```

In this example, Token Pasting produces an invalid result.

For Debugging, each Macro's expansion should first be examined to determine the value it produces.

A valid version is:

```cpp
#define CREATE_NAME(a, b) a##b

#define PREFIX my
#define SUFFIX value

int CREATE_NAME(PREFIX, SUFFIX) = 10;
```

In this case, the final Token is `myvalue`.

### **Example: Detecting an Error in Include**

A valid form of Include is:

```cpp
#include <iostream>
#include "config.hpp"
```

Using a Macro to generate a Header name is also permitted, provided that the Directive has a valid structure after Expansion.

```cpp
#define HEADER_NAME "config.hpp"

#include HEADER_NAME
```

However, if a Macro expands in such a way that the resulting Directive does not match one of the valid `#include` forms, the program encounters a restriction imposed by the Standard.

For example:

```cpp
#define HEADER_NAME "config.hpp" "extra.hpp"

#include HEADER_NAME
```

In this example, two separate String Literals are produced after Expansion.

These two String Literals do not become a single Header Name.

Under the P2843R3 approach, if the resulting Directive does not match one of the permitted forms, the program is Ill-formed, no diagnostic required.

Therefore, the diagnostic requirement in this case is not the same as the requirement for invalid Token Pasting.

### **Example: Detecting an Error in Stringizing**

For example:

```cpp
#define TO_STRING(value) #value

int main() {
    const char* text = TO_STRING(hello);
}
```

Valid output:

```cpp
int main() {
    const char* text = "hello";
}
```

However, it is important to remember that not all arguments can necessarily be converted into a valid String Literal.

For example, Tokens that result in an invalid Literal must be evaluated according to the Standard's rules.

P2843R3 retains IFNDR status for some cases in this category.

## **Examining Differences Between Compilers**

### **Why Implementation Differences Matter**

Although the C++ Standard specifies the expected behavior, Compilers may differ in how they implement and report Diagnostics.

These differences are particularly important in the Preprocessor.

This is because some legacy Compiler behaviors existed for which the Standard, before P2843R3, did not provide sufficiently precise specifications.

As a result, a construct might produce an error in GCC and Clang but be accepted by MSVC.

P2843R3 aims to reduce these differences at the level of the Standard's rules.

### **Differences in Error Messages**

For example, when invalid Token Pasting occurs, GCC might produce a message similar to:

```plaintext
error: pasting "-" and "word" does not give a valid preprocessing token
```

Clang might instead produce a message similar to:

```plaintext
error: pasting formed '-word', an invalid preprocessing token
```

Both messages refer to the same problem.

However, the message text, reported error location, and structure of supplementary Notes may differ.

This is entirely normal.

The Standard specifies which conditions must be diagnosed, but it generally does not prescribe the exact wording or output format of Compiler error messages.

### **Differences Between Compiler Versions**

C++26 support is being implemented progressively across Compilers.

Therefore, even if a Compiler provides the `-std=c++26` option or an equivalent option, this does not necessarily mean that every change in the Standard has been fully implemented.

For example, in Clang's implementation status, changes related to P2843R3 have been developed and completed incrementally.

One implementation change recorded in 2026 concerns the implementation of some rules related to defining and undefining Macros with names matching Keywords.

Therefore, when examining actual Compiler behavior, the following points should be considered:

- The exact Compiler version.
- Whether the appropriate Standard Mode is enabled.
- The level of C++26 support.
- Whether relevant Warnings are enabled.
- Whether Compiler-specific Extensions are present.

For implementation status, see [Clang's P2843R3 implementation changes](https://www.mail-archive.com/cfe-commits%40lists.llvm.org/msg732023.html?utm_source=chatgpt.com).

## **Important Considerations for Professional Developers**

### **Portable Expectations for Diagnostics**

In portable code, it is important to distinguish between Standard requirements and Compiler-specific behavior.

For example, the following expectations are reasonable:

- Constructs classified by the Standard as Ill-formed with a diagnostic requirement must receive a Diagnostic.
- The exact wording of an error message should not be assumed to be identical across Compilers.
- The precise location of an error report may differ.
- Notes related to Macro Expansion may have different structures across Compilers.
- IFNDR cases are not necessarily detected by every Compiler.

For this reason, Compiler tests should not be designed around exact matches of error message text.

Instead, tests should be based on whether Compilation succeeds or fails and, where necessary, on the expected type of Diagnostic.

### **Using Warnings in the Build System**

In professional projects, Preprocessor-related Warnings should be specified in the Build Configuration.

For example:

```bash
g++ -std=c++26 -Wall -Wextra -Wpedantic main.cpp
```

Or:

```bash
clang++ -std=c++26 -Wall -Wextra -Wpedantic main.cpp
```

With MSVC, appropriate Warning Level options can also be used.

However, enabling these options does not guarantee that every case discussed in P2843R3 will be diagnosed.

Furthermore, Warning names and categories differ between Compilers.

Therefore, for CI, it is preferable to test different Compilers independently.

### **Managing Compatibility with Legacy Code**

In projects that use complex, legacy Macros, migrating to Compilers with better C++26 support may expose new errors.

This does not necessarily mean that the code has developed a new problem.

The code may have contained an invalid construct from the beginning, but an older Compiler may have accepted it without issuing a Diagnostic.

To manage these situations, it is advisable to:

- Review complex public Macros.
- Avoid defining Macros with Keyword names.
- Use Token Pasting only to produce valid Tokens.
- Place Conditional Compilation outside Macro Argument Lists.
- Avoid modifying Predefined Macros.
- Test code generated by tools with different Compilers.

### **Considering Compiler Extensions**

Compilers may accept certain invalid constructs as Extensions.

However, accepting an Extension does not make the construct standard-conforming.

Under the rules for Ill-formed constructs that require a Diagnostic, a Compiler may accept the program as an Extension, but it must issue an appropriate Diagnostic.

This is particularly important for legacy projects.

Migrating to Strict Conformance Mode may cause constructs that were previously accepted to stop compiling without errors.

## **Limitations and Important Considerations**

### **No Standardization of Diagnostic Wording**

P2843R3 does not require all Compilers to produce identical error messages.

For example, one Compiler might report:

```plaintext
invalid preprocessing token
```

Another Compiler might provide a more detailed message.

Therefore, the exact wording of a Diagnostic is not part of the language's portable contract.

### **Not All Invalid Cases Must Be Diagnosed**

Not all invalid Preprocessor constructs have been converted into Ill-formed constructs that require a Diagnostic.

Some cases remain IFNDR.

For example:

- Producing `defined` through Macro Expansion is valid under the new approach.
- Incorrect Syntax when using the `defined` operator must be diagnosed.
- Some invalid Directives after Macro Expansion in `#include` remain IFNDR.
- Producing an invalid String Literal with `#` is classified as IFNDR.
- Producing an invalid Preprocessing Token with `##` must be diagnosed.

These distinctions must be considered when designing Static Analysis tools and conformance tests.

### **No Guarantee of Identical Source Mapping**

Compilers may use the Macro definition location, Macro invocation location, or the location where an invalid Token is created when reporting an error.

They may also provide several Notes to show the Macro Expansion path.

P2843R3 does not establish a general requirement for this information to be identical across Compilers.

Therefore, it is not reasonable to expect the reported error location to be exactly the same in every Compiler.

### **Debugging Tools Are Still Necessary**

The changes introduced by P2843R3 do not replace tools for inspecting Preprocessor output or analyzing code.

For example, inspecting Preprocessor output remains one of the best ways to locate Macro Expansion problems.

The proposal primarily makes the Standard's rules concerning errors more precise and reliable.

## **Comparing the Situation Before and After P2843R3**

The changes introduced by this proposal can be summarized in the following table.

| Topic                                             | Status before the changes                           | Status under P2843R3                                    |
| ------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------- |
| Incorrect use of `defined`                        | Undefined Behavior in some cases                    | Ill-formed, diagnostic required                         |
| Producing `defined` through a Macro               | Undefined Behavior                                  | Valid behavior                                          |
| Directives in Macro Arguments                     | Undefined Behavior                                  | Ill-formed, diagnostic required                         |
| Producing an invalid Token with `##`              | Undefined Behavior                                  | Ill-formed, diagnostic required                         |
| Producing an invalid String Literal with `#`      | Undefined Behavior                                  | IFNDR                                                   |
| Invalid Include after Expansion                   | Undefined Behavior                                  | IFNDR                                                   |
| Redefining Predefined Macros                      | Undefined Behavior                                  | Ill-formed, diagnostic required in specified cases      |
| Defining a Keyword as a Macro                     | Existing restrictions in the library specifications | Explicit restriction in the Preprocessor specifications |
| Using certain Reserved Identifiers                | IFNDR                                               | Remains IFNDR                                           |
| Comments containing certain Whitespace characters | Specific restrictions                               | Revised and simplified rules                            |

An important point is that "before the changes" in this table refers to the state of the Standard's specifications before the adoption of P2843R3, not necessarily the actual behavior of every Compiler.

Many Compilers already diagnosed some of these constructs before these changes.

## **Practical Recommendations for Writing Reliable Macros**

### **Designing Simple Macros**

The more complex a Macro becomes, the greater the likelihood of introducing Preprocessor errors.

Therefore, Macros should be kept as simple as possible.

For example:

```cpp
#define SQUARE(value) ((value) * (value))
```

This Macro has a simple structure.

However, it is important to remember that a Macro may evaluate its argument more than once.

In modern C++, an ordinary Function or `constexpr` Function is often a better choice for calculations that require Type Safety and better control.

```cpp
constexpr int square(int value) {
    return value * value;
}
```

### **Limiting the Use of Token Pasting**

The `##` operator should be used only when there is a genuine need to construct a new Identifier or Token.

For example, it can be useful when generating internal variable names through a Macro.

However, excessive use makes Debugging more difficult.

It is also necessary to ensure that the Token produced by concatenation is valid.

### **Using constexpr Instead of Conditional Macros**

In many cases, language features can be used instead of complex Macros.

For example, rather than defining multiple Macros to calculate values, `constexpr` can be used.

```cpp
constexpr int calculate(int value) {
    return value * 2;
}
```

This approach offers advantages such as Type Safety, better Debugging support, and greater control over language rules.

However, `constexpr` is not a replacement for Conditional Compilation. Selecting code based on Compiler or Platform capabilities may still require the Preprocessor.

### **Using Independent Headers**

To prevent Directives from appearing inside Macro Arguments, Include structures and Conditional Compilation should be designed as separate, clearly defined constructs.

For example:

```cpp
#if defined(USE_ADVANCED_TYPE)
#include "advanced_type.hpp"
#else
#include "basic_type.hpp"
#endif
```

This structure is more readable and portable than placing a Directive inside a Macro Invocation.

## **Compiler Implementation and Testing Considerations**

### **Checking the Standard Version**

To test changes related to C++26, the appropriate Standard Mode must be enabled.

For GCC and Clang:

```bash
g++ -std=c++26 -Wall -Wextra -Wpedantic main.cpp
```

```bash
clang++ -std=c++26 -Wall -Wextra -Wpedantic main.cpp
```

For MSVC, the following option can be used:

```bash
cl /std:c++latest /W4 /EHsc main.cpp
```

An important point is that `c++26` or `c++latest` merely selects the language mode. Neither option guarantees complete support for every change in the Standard.

### **Designing Negative Compilation Tests**

Tests that expect Compilation to fail are particularly important when examining Preprocessor behavior.

For example:

```cpp
#define CONCAT(a, b) a##b

#define LEFT -
#define RIGHT value

int main() {
    int result = CONCAT(LEFT, RIGHT);
}
```

A Compiler conforming to the relevant rules for invalid Token Pasting should issue a Diagnostic for this example.

For such tests, it is preferable to check only that Compilation fails rather than depending on the exact error message produced by a particular Compiler.

### **Testing with Multiple Compilers**

For Cross-platform projects, Preprocessor tests should be run with multiple Compilers.

For example:

| Compiler | Purpose                                             |
| -------- | --------------------------------------------------- |
| GCC      | Checking compatibility with the GNU Toolchain       |
| Clang    | Checking LLVM Toolchain behavior                    |
| MSVC     | Checking compatibility with the Microsoft Toolchain |
| EDG      | Checking the behavior of an independent Frontend    |

Independent tests make it easier to identify unintended dependencies on a particular Compiler's Extensions.

## **Conclusion**

The P2843R3 proposal is an important change in the revision of the Preprocessor specifications in C++26.

Its primary objective is to eliminate the inappropriate concept of Undefined Behavior from parts of the Preprocessor and replace it with a more precise classification of invalid programs.

In addition to revising the Standard's terminology, the proposal examines many problematic constructs and specifies which cases must be treated as diagnosable errors.

The most important practical results of these changes include:

- More precise diagnosis of invalid uses of `defined`.
- Validating Macro Expansions that produce `defined`.
- Making Preprocessor Directives in Macro Argument Lists invalid.
- Requiring invalid Token Pasting to be diagnosed.
- Clarifying the status of redefining and undefining Predefined Macros.
- Explicitly prohibiting the definition and removal of Macros whose names are Keywords.
- Clarifying the status of certain invalid `#include` and `#line` constructs.
- Revising certain rules concerning Comments and Reserved Identifiers.

From a developer's perspective, the most important result is that accidental acceptance of invalid constructs by a Compiler should no longer be relied upon.

It is also important to understand that P2843R3 is not a standard for making error message text or exact diagnostic locations identical across Compilers.

Instead, the proposal focuses on defining the standard status of programs and establishing diagnostic requirements for specific cases.

Ultimately, writing portable and maintainable code requires keeping Macros simple, avoiding unnecessary Token Pasting, placing Conditional Compilation appropriately, and testing code with multiple Compilers.

## **References**

### **WG21 Papers**

- [**P2843R3 – Preprocessing is never undefined**](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2843r3.pdf?utm_source=chatgpt.com)

  The primary reference for this document. It describes the proposed changes to the Preprocessor and Lexer specifications, examines cases of Undefined Behavior, and explains decisions concerning IFNDR and diagnostic requirements.
- [**P2843R2 – Preprocessing is never undefined**](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p2843r2.pdf?utm_source=chatgpt.com)

  An earlier version of the proposal, useful for examining the evolution of standardization decisions.

### **Documentation and Additional Resources**

- [WG21 – C++ Standardization](https://www.open-std.org/jtc1/sc22/wg21/?utm_source=chatgpt.com)
- [Clang Documentation](https://clang.llvm.org/docs/?utm_source=chatgpt.com)
- [GCC Preprocessor Documentation](https://gcc.gnu.org/onlinedocs/cpp/?utm_source=chatgpt.com)
- [Microsoft C++ Documentation](https://learn.microsoft.com/en-us/cpp/?utm_source=chatgpt.com)

### **Final Note on Standardization Status**

To examine a Compiler's behavior accurately, the P2843R3 paper should be considered alongside the Working Draft and the implementation status of the specific Compiler version. Adoption of a proposal through the standardization process does not necessarily mean that all Compilers support every change completely or simultaneously.

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>