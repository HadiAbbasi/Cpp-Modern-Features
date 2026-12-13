<div align="center">

[🇺🇸 English](./std_source_location_improvements.md) | [🇮🇷 فارسی](../../fa/cpp23/std_source_location_improvements.md)

</div>

---

# `std::source_location` Improvements in C++23

## Introduction

`std::source_location` is a useful feature of the C++ Standard Library, introduced in C++20. Its primary purpose is to provide a standard way to access information about the location of a function call in the source code, including:

- Source file name
- Line number
- Column number
- Function name

This feature allows developers to obtain source location information without relying on traditional preprocessor macros such as `__FILE__`, `__LINE__`, and `__func__`.

**An important note about C++23:** Contrary to what the title might suggest, the C++23 standard did not introduce any new or independent changes to `std::source_location`. The class retains the same functionality standardized in C++20, and its Feature Test Macro has not changed.

However, C++23 introduces related capabilities, such as `std::stacktrace`, which can be used alongside `std::source_location` to build more advanced Logging and Diagnostics systems.

In this document, we will first examine the structure and behavior of `std::source_location`, followed by its professional use cases, limitations, and relationship with C++23 features.

## Introduction to std::source_location

The `std::source_location` class is defined in the following header:

```
#include <source_location>
```

This class provides information about the location of a particular point in the source code.

For example, suppose we have a function that records log messages. When recording a message, we often need more than just the message itself. We also need the name of the file and the line number from which the function was called.

In older approaches, preprocessor macros were commonly used to obtain this information:

```
#include <iostream>

void logMessage(
    const char* message,
    const char* file,
    int line)
{
    std::cout << file << ':' << line
              << " - " << message << '\n';
}

#define LOG(message) \
    logMessage(message, __FILE__, __LINE__)

int main()
{
    LOG("Application started");
}
```

In this approach, the macro is expanded during preprocessing, and information about the call site is passed to the function.

Although this approach works, extensive use of macros has several disadvantages:

- Macros are not actual C++ functions.
- Their behavior depends on preprocessor rules.
- Debugging and maintaining them can be more difficult.
- Macros do not have the usual scope and type-safety guarantees of functions.
- Passing source location information through multiple functions requires additional design.

The `std::source_location` class was designed to address these problems.

## Class Structure and Public Interface

The `std::source_location` class has a relatively small public interface:

```
namespace std {

    class source_location {
    public:

        static consteval source_location current() noexcept;

        constexpr source_location() noexcept;

        constexpr uint_least32_t line() const noexcept;

        constexpr uint_least32_t column() const noexcept;

        constexpr const char* file_name() const noexcept;

        constexpr const char* function_name() const noexcept;
    };

}
```

This code illustrates the public interface of the class. It should not be considered an actual implementation of the class in the standard library.

The four main member functions provide source location information.

### Getting the Line Number with line()

The `line()` function returns the line number containing the specified location.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.line() << '\n';
}
```

The return type is `std::uint_least32_t`, which represents the line number as an unsigned integer.

### Getting the Column Number with column()

The `column()` function returns the column number of the specified location.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.column() << '\n';
}
```

This capability can be useful when developing Diagnostics tools, displaying precise error locations, and building source code processing utilities.

Keep in mind that column numbers depend on how the Compiler calculates source positions. They should not necessarily be interpreted as the number of Unicode characters or bytes in the source file.

### Getting the File Name with file_name()

The `file_name()` function returns the name of the source file.

```
#include <iostream>
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    std::cout << location.file_name() << '\n';
}
```

The output might look like this:

```
main.cpp
```

However, depending on the Compiler, Build settings, and compilation process, the full file path might also be returned.

Therefore, you should not depend on a particular output format or assume that the returned path is always complete.

### Getting the Function Name with function_name()

The `function_name()` function returns the name of the function containing the specified location.

```
#include <iostream>
#include <source_location>

void calculate()
{
    const auto location = std::source_location::current();

    std::cout << location.function_name() << '\n';
}

int main()
{
    calculate();
}
```

The output might look like this:

```
void calculate()
```

An important detail is that the standard does not specify the exact format of the returned string.

For example, the function name might include:

- Return Type
- Function name
- Function parameters
- Template Instantiation information

This depends on the Compiler and its implementation.

As a result, `function_name()` is best suited for displaying Diagnostics information rather than extracting function names or performing operations that depend on a specific string format.

## Understanding current() and How It Works

The most important part of `std::source_location` is the `current()` function.

```
static consteval source_location current() noexcept;
```

This function produces information about its invocation location.

However, there is an important detail that must be understood to use this class correctly:

**The location where `current()` is invoked matters, not merely the location where a function containing it is executed.**

Consider the following example:

```
#include <iostream>
#include <source_location>

void printLocation()
{
    const auto location = std::source_location::current();

    std::cout << location.file_name() << '\n';
    std::cout << location.line() << '\n';
}

int main()
{
    printLocation();
}
```

In this example, the information recorded corresponds to the location of the `current()` invocation. Therefore, the output points to the location where `printLocation()` is defined.

However, what we usually want is the location from which `printLocation()` was called.

To achieve this, we need to use a Default Argument.

## Using Default Arguments to Capture the Call Site

One of the most important features of `std::source_location` is its ability to be used as a Default Argument.

This allows us to obtain the caller's source location without requiring the caller to explicitly pass an additional argument.

```
#include <iostream>
#include <source_location>
#include <string_view>

void logMessage(
    std::string_view message,
    const std::source_location& location =
        std::source_location::current())
{
    std::cout << location.file_name() << ':'
              << location.line() << " - "
              << message << '\n';
}

void processData()
{
    logMessage("Processing data");
}

int main()
{
    logMessage("Application started");

    processData();
}
```

Something interesting happens in this example.

When `logMessage()` is called without explicitly supplying its second argument, the Default Argument is evaluated at the function call site.

Therefore:

- The first call records the location of the call inside `main()`.
- The second call records the location of the call inside `processData()`.

In other words, there is no longer any need to pass source location information through macros or manually supplied arguments.

This is the primary use case of `std::source_location`.

## Comparing current() Behavior at Different Locations

To understand this behavior more precisely, let's examine three different scenarios.

### Scenario 1: Direct Invocation Inside a Function

```
void logMessage()
{
    auto location = std::source_location::current();
}
```

In this case, the information about the location of `current()` is recorded.

### Scenario 2: Using a Default Argument

```
void logMessage(
    std::source_location location =
        std::source_location::current())
{
}
```

In this case, if the second argument is omitted, the location of the `logMessage()` call is recorded.

### Scenario 3: Explicitly Passing source_location

```
void logMessage(std::source_location location)
{
}

int main()
{
    logMessage(std::source_location::current());
}
```

In this case, the location of the explicit `current()` invocation is recorded.

These three scenarios might appear similar, but the locations they capture are different.

## Using std::source_location in Logging Systems

One of the best applications of `std::source_location` is designing Logging systems.

In large projects, recording a message without information about where it originated is often insufficient for effective Debugging.

For example, imagine that several different parts of an application produce the following message:

```
Invalid input
```

Without information about the file, line, and function, identifying the source of the message can be difficult.

Using `std::source_location`, we can implement a simple Logger:

```
#include <iostream>
#include <source_location>
#include <string_view>

class Logger
{
public:

    static void info(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("INFO", message, location);
    }

    static void warning(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("WARNING", message, location);
    }

    static void error(
        std::string_view message,
        const std::source_location& location =
            std::source_location::current())
    {
        write("ERROR", message, location);
    }

private:

    static void write(
        std::string_view level,
        std::string_view message,
        const std::source_location& location)
    {
        std::clog
            << '[' << level << "] "
            << location.file_name() << ':'
            << location.line() << " "
            << location.function_name() << " - "
            << message << '\n';
    }
};

int main()
{
    Logger::info("Application started");

    Logger::warning("Low memory");

    Logger::error("Unable to open file");
}
```

In this design, the `write()` function consumes the information it receives and does not need to invoke `current()` again.

This is particularly important because invoking `current()` inside `write()` would record the location of the `write()` execution rather than the location from which the Logger function was called.

## Using std::source_location in Public Functions and Libraries

Another important application of this class is designing public APIs.

Suppose you are developing a data management library and want to provide information about the call site whenever invalid input is received. This information can then be passed to the Diagnostics system.

```
#include <iostream>
#include <source_location>
#include <stdexcept>
#include <string_view>

void validate(
    int value,
    std::source_location location =
        std::source_location::current())
{
    if (value < 0)
    {
        std::cerr
            << "Invalid value at "
            << location.file_name() << ':'
            << location.line() << '\n';

        throw std::invalid_argument("Negative value");
    }
}

int main()
{
    validate(10);

    validate(-5);
}
```

In this example, `validate()` can automatically record the location from which it was called without requiring the caller to provide an additional argument.

This capability is useful when developing:

- Public Libraries
- Frameworks
- Validation systems
- Assertion systems
- Diagnostics tools
- Error handling systems

However, recording a source location alone is not a replacement for proper Exception handling or Error Handling.

## Using std::source_location in Assertions

In many projects, Assertions are used to check conditions whose violation indicates a programming error.

Using `std::source_location`, we can implement a custom Assertion function.

```
#include <cstdlib>
#include <iostream>
#include <source_location>
#include <string_view>

void assertion(
    bool condition,
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    if (!condition)
    {
        std::cerr
            << "Assertion failed: "
            << message << '\n'
            << "File: " << location.file_name() << '\n'
            << "Line: " << location.line() << '\n'
            << "Function: " << location.function_name()
            << '\n';

        std::abort();
    }
}

int main()
{
    int value = -10;

    assertion(value >= 0, "Value must be non-negative");
}
```

In this design, information about the Assertion call site is recorded automatically.

Keep in mind that the condition is still evaluated according to the normal rules of the language. Unlike macro-based Assertions, an ordinary function cannot use the preprocessor to completely eliminate condition evaluation in Release builds.

## An Important Consideration When Using Wrapper Functions

One common mistake when working with `std::source_location` is forgetting to forward the captured source location through Wrapper functions.

Suppose we wrap our Logger with another function:

```
#include <iostream>
#include <source_location>
#include <string_view>

void log(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << location.file_name() << ':'
        << location.line() << " - "
        << message << '\n';
}

void debug(std::string_view message)
{
    log(message);
}

int main()
{
    debug("Debug message");
}
```

In this example, the recorded location corresponds to the call to `log()` inside `debug()`.

As a result, the location of the internal `log()` call is recorded instead of the location from which `debug()` was called.

To solve this problem, we must also receive `source_location` in the Wrapper function and forward it to the next function:

```
#include <iostream>
#include <source_location>
#include <string_view>

void log(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << location.file_name() << ':'
        << location.line() << " - "
        << message << '\n';
}

void debug(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    log(message, location);
}

int main()
{
    debug("Debug message");
}
```

Now, the location of the `debug()` call is recorded.

**Important rule:** Any intermediate function that needs to preserve the caller's source location must receive the `source_location` argument and forward it to the next function.

This is particularly important when designing chains of Logging, Diagnostics, and Error Handling functions.

## Understanding Behavior in Templates

`std::source_location` can also be used effectively with Templates.

```
#include <iostream>
#include <source_location>
#include <string_view>

template<typename T>
void process(
    const T& value,
    std::source_location location =
        std::source_location::current())
{
    std::cout
        << "Value: " << value << '\n'
        << "File: " << location.file_name() << '\n'
        << "Line: " << location.line() << '\n'
        << "Function: " << location.function_name() << '\n';
}

int main()
{
    process(100);

    process(std::string_view{"Hello"});
}
```

In this example, the Default Argument is evaluated when the Template function is called.

Therefore, even if the Compiler generates different Template instantiations for different types, the call-site information can still be obtained correctly.

An important detail is that `source_location` provides call-site information; it does not independently provide standardized information about the Template type.

## Important Considerations About Lifetime and Storage

The `std::source_location` class is a small object used to store source location information.

However, there are several details worth considering.

### Storing Information in a Variable

The captured information can be stored in a variable:

```
#include <source_location>

int main()
{
    const auto location = std::source_location::current();

    const auto line = location.line();

    const auto file = location.file_name();
}
```

### Storing Information in Data Structures

An instance of `source_location` can also be stored in data structures:

```
#include <source_location>
#include <string>
#include <vector>

struct Diagnostic
{
    std::string message;
    std::source_location location;
};

int main()
{
    std::vector<Diagnostic> diagnostics;

    diagnostics.push_back({
        "Invalid configuration",
        std::source_location::current()
    });
}
```

This approach is useful when building Diagnostics systems and storing error information.

However, keep in mind that `file_name()` and `function_name()` return pointers to strings owned by the implementation. If you need to store this information independently for long periods or outside the application, it is better to copy the required strings into `std::string` objects.

Also, `std::source_location` is not a portable, unique identifier for a file, function, or source code location.

## Comparing std::source_location with Traditional Macros

Comparing this class with traditional macros helps clarify its advantages.

| Feature                          | `std::source_location` | `__FILE__` and `__LINE__`    |
| -------------------------------- | ---------------------- | ---------------------------- |
| Standard                         | C++20                  | Preprocessor                 |
| Get file name                    | Yes                    | Yes                          |
| Get line number                  | Yes                    | Yes                          |
| Get column number                | Yes                    | No                           |
| Get function name                | Yes                    | Requires a separate macro    |
| Requires custom macros           | No                     | Usually                      |
| Usable as a Default Argument     | Yes                    | Not directly in the same way |
| Type Safety                      | Yes                    | No                           |
| Can be passed to other functions | Yes                    | Requires additional design   |

However, traditional macros have not become obsolete and still have their own use cases.

For example, in certain situations, such as developing preprocessor-based tools or Assertions that must be completely removed during Release builds, macros can still be an appropriate choice.

Therefore, `std::source_location` is not a replacement for every use of traditional macros.

## Limitations of std::source_location

Despite its many applications, this class has several limitations that should be considered when designing professional systems.

### Compiler-Dependent Information

The exact format of the returned strings is not specified by the standard.

Therefore, the output of `function_name()` may differ between Compilers.

Similarly, the file path may change depending on Build settings.

### No Guarantee of a Full File Path

The `file_name()` function is not required to return the full file path.

If your system requires an absolute path to identify a file, you must implement a separate path management strategy.

### Does Not Provide a Stack Trace

The `std::source_location` class only provides information about a single source code location.

By itself, it cannot provide the sequence of function calls that led the program to that point.

Other mechanisms are required to obtain a Stack Trace.

### No Guaranteed Function Name Format

You should not use the output of `function_name()` for parsing function names or building systems that depend on a specific function name format.

### Limitations of Source Information After Building

Source location information refers to the files and code from which the program was compiled.

If source files are moved or are no longer available in the runtime environment, the recorded information might not be sufficient for direct Debugging.

## Relationship Between std::source_location and C++23 Features

As mentioned in the introduction, C++23 did not directly change the public interface of `std::source_location`.

However, one of the important new capabilities introduced by this standard is the `std::stacktrace` library.

This library is available through the following header:

```
#include <stacktrace>
```

The `std::stacktrace` class provides the ability to represent Stack Trace information.

The fundamental difference between these two capabilities is:

- `std::source_location` captures a specific location in the source code.
- `std::stacktrace` provides information about the sequence of function calls in the execution stack.

In simple terms, `source_location` can tell you which file and line are associated with a particular error, while `stacktrace` can provide information about the execution path that led to that point.

Combining these two capabilities can be useful when designing advanced Diagnostics systems.

### Introduction to std::stacktrace

Here is a simple example of using this library:

```
#include <iostream>
#include <stacktrace>

void printStackTrace()
{
    std::cout << std::stacktrace::current();
}

void process()
{
    printStackTrace();
}

int main()
{
    process();
}
```

When supported by the Compiler and Standard Library, the output can contain information about the functions present in the call stack.

However, Stack Trace support depends on the compiler toolchain, Linker, and Runtime capabilities. It should not be assumed to be available in every environment.

### Combining std::source_location and std::stacktrace

Both capabilities can be used together in a single Diagnostics system:

```
#include <iostream>
#include <source_location>
#include <stacktrace>
#include <string_view>

void reportError(
    std::string_view message,
    std::source_location location =
        std::source_location::current())
{
    std::cerr
        << "Error: " << message << '\n'
        << "File: " << location.file_name() << '\n'
        << "Line: " << location.line() << '\n'
        << "Function: " << location.function_name() << '\n';

    std::cerr
        << "Stack Trace:\n"
        << std::stacktrace::current();
}

int main()
{
    reportError("Unexpected application state");
}
```

In this design:

- `source_location` captures the location from which `reportError()` was called.
- `stacktrace` provides information about the execution stack at the point where the function runs.

These two sources of information complement each other rather than replacing one another.

Keep in mind that the displayed Stack Trace might not exactly match the apparent structure of the source code because of Optimization, Inlining, and Runtime limitations.

Also, collecting a Stack Trace generally has a higher cost than storing a `source_location`. Therefore, it is better to use Stack Traces only in situations where they are genuinely needed.

## Understanding the Feature Test Macro

To check whether the Standard Library supports `std::source_location`, you can use its associated Feature Test Macro.

The macro is:

```
__cpp_lib_source_location
```

Its standardized value is:

```
201907L
```

You can check it using the following code:

```
#include <version>

#if defined(__cpp_lib_source_location) && \
    __cpp_lib_source_location >= 201907L

#include <source_location>

#endif
```

An important detail is that this macro indicates support for the capability introduced in C++20. Its value was not changed in C++23.

Also, the presence of this macro alone does not necessarily guarantee support for every capability required by your project. You should also check the Compiler and Standard Library versions.

## Design Considerations and Best Practices

Several considerations are important when using `std::source_location` professionally.

- **Use Default Arguments:** This is generally the best approach for obtaining the call site of a public function.
- **Forward Information Through Wrappers:** If you have intermediate functions, receive the `source_location` argument and forward it to the next function.
- **Avoid Calling current() Again:** A function that has already received call-site information should not invoke `current()` again to replace it.
- **Do Not Depend on String Formats:** Avoid parsing `function_name()` and `file_name()` in ways that depend on Compiler-specific output formats.
- **Copy Information When Necessary:** If the information needs to be stored for a long time or outside the application, copy the required strings.
- **Consider Stack Trace Overhead:** For simple error location reporting, `source_location` is usually sufficient, and collecting a Stack Trace is unnecessary.
- **Consider Information Security:** File paths might expose internal Build structures or development environment paths. In distributed applications, sensitive path information should be handled appropriately.

## Summary

`std::source_location` is a useful C++20 Standard Library feature that provides access to source code location information without requiring custom macros.

Its most important applications include using it as a Default Argument in functions such as Loggers, Assertions, Diagnostics systems, and public APIs.

The key to using this class correctly is understanding the behavior of `current()` and the difference between its invocation location and the execution location of the function that contains it.

On the other hand, C++23 introduces `std::stacktrace`, providing a powerful complementary tool for collecting information about the program's execution path.

Therefore, although `std::source_location` itself was not directly extended in C++23, combining it with the new capabilities of this standard can help developers build more advanced and maintainable Diagnostics systems.

## References

- [cppreference – std::source_location](https://en.cppreference.com/w/cpp/utility/source_location)
- [WG21 – P1208R6: Source Location](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1208r6.pdf)
- [cppreference – std::stacktrace](https://en.cppreference.com/w/cpp/utility/stacktrace)
- [cppreference – Library Feature Test Macros](https://en.cppreference.com/w/cpp/utility/feature_test)

Correct the C++23 stacktrace wordingNormalize inconsistent technical capitalization

---

## 🤝 Contributors

<div align="center">

| `GitHub` | `LinkedIn` | `Email` | `Site` | `Telegram` |
| --- | --- | --- | --- | --- |
| [HadiAbbasi](https://github.com/HadiAbbasi) | [Hadi Abbasi](https://www.linkedin.com/in/hadi-abbasi-pro) | [hadi.abbasi.programmer@gmail.com](mailto:hadi.abbasi.programmer@gmail.com) | [hiens.org](https://hiens.org) | [Hadi Abbasi_Pro](https://t.me/HadiAbbasi_Programmer) |

</div>