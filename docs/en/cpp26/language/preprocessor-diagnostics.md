<div align="center">

[🇺🇸 English](./preprocessor-diagnostics.md) | [🇮🇷 فارسی](../../../fa/cpp26/language/preprocessor-diagnostics.md)

</div>

# Preprocessor Diagnostics in C++26

This section focuses on the WG21 proposal **P2843R3**. To understand it, we first need to clarify an important point: the C++ preprocessor operates before the main C++ parsing and compilation stages. It processes directives such as `#include`, `#define`, and `#if`.

Therefore, preprocessing errors are different from ordinary C++ syntax errors.

The goal of this topic is to improve how certain problematic preprocessing constructs are classified and diagnosed. It does not change the meaning of macros or require every compiler to display identical error messages.

##  Important: The Actual Goal of P2843R3

The official title of P2843R3 is:

**Preprocessing is never undefined**

This proposal is not simply about making compiler error messages clearer or providing more accurate line numbers.

Its main purpose is to review cases where the C++ standard previously specified **undefined behavior (UB)** during preprocessing.

The proposal examines these cases and determines whether they should:

- Become **ill-formed** programs.
- Require a diagnostic from the implementation.
- Or, in some cases, become valid through revised rules.

Therefore, diagnostics are an important part of this proposal, but describing it simply as a general improvement to compiler error messages would not accurately represent its scope.

##  Understanding Three Important Terms

| Term                                       | Meaning                                                                            |
| ------------------------------------------ | ---------------------------------------------------------------------------------- |
| Undefined Behavior (UB)                    | The standard imposes no requirements on what happens.                              |
| Ill-formed, no diagnostic required (IFNDR) | The program is invalid, but the compiler is not required to report an error.       |
| Ill-formed, diagnostic required            | The program is invalid, and the implementation must issue at least one diagnostic. |

The key idea behind P2843R3 is to replace certain cases of undefined behavior in preprocessing with more precise and diagnosable classifications.

This does not mean that every preprocessing error must produce the same message in every compiler.

##  What Areas Does the Proposal Cover?

The proposal examines several important preprocessing constructs:

- Incorrect use of the `defined` operator.
- Preprocessing directives inside macro arguments.
- Invalid forms of the `#include` directive.
- Rules for the `#` stringification operator.
- Rules for the `##` token-pasting operator.
- Predefined macros.
- The `#line` directive.

This shows that the proposal focuses on problematic and borderline cases in preprocessing rules, rather than simply correcting typographical mistakes in `#define` directives.

##  Practical Examples

### **Example 1: Incorrect Use of&#x20;**`defined`

The `defined` operator is used in conditional preprocessing directives to check whether a macro has been defined.

Valid example:

```cpp
#define FEATURE 1

#if defined(FEATURE)
    // Valid
#endif
```

However, the following is invalid:

```cpp
#if defined()
    // Error
#endif
```

Another invalid example:

```cpp
#if defined(123)
    // Error
#endif
```

In these examples, the argument supplied to `defined` does not follow the required syntax.

P2843R3 addresses such cases and makes them ill-formed with a required diagnostic.

### **Example 2: Preprocessing Directives Inside Macro Arguments**

Consider the following code:

```cpp
#define DECLARE_TYPE(T) struct T {};

DECLARE_TYPE(
#if defined(USE_SPECIAL_TYPE)
    SpecialType
#else
    NormalType
#endif
)
```

This example places preprocessing directives inside the argument list of a macro invocation.

This is one of the cases examined by P2843R3. Under the proposal, this construction is classified as:

**Ill-formed, no diagnostic required.**

This means that compilers are not required to report this particular problem with a specific diagnostic.

A better approach is to move the conditional preprocessing directives outside the macro invocation.

### **Example 3: The&#x20;**`##`**&#x20;Operator and Invalid Token Creation**

The `##` operator combines two tokens into one.

Valid example:

```cpp
#define JOIN(a, b) a ## b

int JOIN(my, Value) = 10;
```

The macro expansion produces:

```cpp
int myValue = 10;
```

However, consider:

```cpp
#define JOIN(a, b) a ## b

int value = JOIN(x, +);
```

The token-pasting operation attempts to combine `x` and `+`.

The result, `x+`, is not a valid preprocessing token.

Under the proposal, this is classified as:

**Ill-formed, no diagnostic required.**

Therefore, the standard does not require the compiler to issue a specific diagnostic for this case.

### **Example 4: The&#x20;**`#line`**&#x20;Directive**

The `#line` directive changes the line number that the implementation associates with subsequent source lines.

Valid example:

```cpp
#line 100

int main() {
    return 0;
}
```

However:

```cpp
#line 0

int main() {
    return 0;
}
```

Under the proposed rules, a line number of zero or a number outside the permitted range makes the program ill-formed.

The proposal also examines the forms of `#line` involving macro expansion.

##  Practical Implications for C++ Developers

### **A. Preprocessing Errors vs. Parser Errors**

Consider these two examples.

**Example 1: Parsing error**

```cpp
#define VALUE 10

int main() {
    int x = VALUE
    return 0;
}
```

The preprocessor correctly expands the macro.

However, the resulting C++ code has a syntax error because the statement is missing a semicolon.

This is a parsing error, not a preprocessing error.

**Example 2: Preprocessing error**

```cpp
#define JOIN(a, b) a ## b

int x = JOIN(name, +);
```

The problem occurs during the preprocessing operation involving `##`.

This distinction is important when analyzing compiler diagnostics.

An error displayed in the final preprocessed source is not necessarily a parser error.

### **B. Why Does This Matter for Macro-Heavy Code?**

In projects that use many macros, an error can occur at several stages:

1. A macro is invoked.
2. Macro arguments are substituted.
3. The `#` and `##` operators are applied.
4. Other macros are expanded.
5. The resulting code enters the parsing stage.

If the problem occurs during the earlier stages, examining the final C++ code alone may not be sufficient.

You should also inspect the preprocessor output.

For example:

```bash
# GCC
g++ -std=c++2c -E main.cpp -o main.i

# Clang
clang++ -std=c++2c -E main.cpp -o main.i
```

The `-E` option runs only the preprocessing stage.

### **C. Will All Compilers Display the Same Error Message?**

No.

We must distinguish between what the standard requires and what the compiler chooses to display.

| Aspect                                             | Standard expectation                |
| -------------------------------------------------- | ----------------------------------- |
| Whether a construct is valid                       | Defined by the standard.            |
| Whether a diagnostic is required                   | Depends on the classification.      |
| Exact diagnostic message                           | Generally implementation-specific.  |
| File and line-number formatting                    | May differ between compilers.       |
| Exact location reported for macro expansion errors | May differ between implementations. |

Therefore, if GCC and Clang display different diagnostic messages, that does not automatically mean that one of them is non-conforming.

##  Summary of P2843R3

Accepted for C++26

P2843R3 was written by Alisdair Meredith and presented in 2025. It was accepted in June 2025.

The most important points are:

- Undefined behavior in preprocessing is eliminated from the relevant rules.
- Previous preprocessing UB cases are generally converted into IFNDR.
- Individual cases are then examined to determine whether diagnostics should be required or whether the rules should define valid behavior.
- The proposal does not require GCC, Clang, and MSVC to display identical error messages.

**Primary source:** [WG21 — P2843R3: Preprocessing is never undefined](https://wg21.link/P2843R3?utm_source=chatgpt.com).

---
## 🤝 Contributors
<div align="center">

| GitHub | LinkedIn | Email | Site | Telegram |
|--------|----------|-------|------|----------|
| [mbr](https://github.com/mbr1376) | [mbr](https://www.linkedin.com/in/mbr1376/) | [mbr](m.roodsarabi76@gmail.com) | | [mbr](@ad1mi2n) |

</div>